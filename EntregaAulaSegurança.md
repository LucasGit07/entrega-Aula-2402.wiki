# EntregaAulaSegurança
from fastapi import FastAPI, HTTPException, Depends, UploadFile, File, Security
from sqlalchemy.ext.asyncio import AsyncSession, create_async_engine, async_sessionmaker
from sqlalchemy.orm import declarative_base
from sqlalchemy import Column, Integer, String, BLOB, select, delete
from pydantic import BaseModel, constr
import aiofiles
from datetime import datetime, timedelta
from typing import Optional
from jose import JWTError, jwt
from fastapi.security import OAuth2PasswordBearer, OAuth2PasswordRequestForm

# Configuração do banco de dados
DATABASE_URL = "sqlite+aiosqlite:///./test.db"
engine = create_async_engine(DATABASE_URL, echo=True)
AsyncSessionLocal = async_sessionmaker(bind=engine, expire_on_commit=False)
Base = declarative_base()

# Configuração do JWT
SECRET_KEY = "secreto_super_secreto"  # Trocar por uma chave forte
ALGORITHM = "HS256"
ACCESS_TOKEN_EXPIRE_MINUTES = 30

oauth2_scheme = OAuth2PasswordBearer(tokenUrl="login")

# Modelos do banco de dados
class Funcionario(Base):
    __tablename__ = "funcionarios"
    id = Column(Integer, primary_key=True, index=True, autoincrement=True)
    nome = Column(String, index=True)
    cpf = Column(String, unique=True, index=True)
    senha = Column(String)

class Cliente(Base):
    __tablename__ = "clientes"
    id = Column(Integer, primary_key=True, index=True, autoincrement=True)
    nome = Column(String, index=True)
    cpf = Column(String, unique=True, index=True)

class Produto(Base):
    __tablename__ = "produtos"
    id = Column(Integer, primary_key=True, index=True, autoincrement=True)
    nome = Column(String, index=True)
    foto = Column(BLOB)

# Modelos Pydantic
class FuncionarioBase(BaseModel):
    nome: str
    cpf: constr(min_length=11, max_length=11)
    senha: str

class ClienteBase(BaseModel):
    nome: str
    cpf: constr(min_length=11, max_length=11)

class ProdutoBase(BaseModel):
    nome: str

class Token(BaseModel):
    access_token: str
    token_type: str

# Dependência do banco de dados
async def get_db():
    async with AsyncSessionLocal() as session:
        yield session

# Inicializando a API
app = FastAPI()

# Criar tabelas no banco
@app.on_event("startup")
async def startup():
    async with engine.begin() as conn:
        await conn.run_sync(Base.metadata.create_all)

# Função para criar token JWT
def create_access_token(data: dict, expires_delta: Optional[timedelta] = None):
    to_encode = data.copy()
    expire = datetime.utcnow() + (expires_delta or timedelta(minutes=ACCESS_TOKEN_EXPIRE_MINUTES))
    to_encode.update({"exp": expire})
    return jwt.encode(to_encode, SECRET_KEY, algorithm=ALGORITHM)

# Dependência para verificar o token JWT
async def get_current_user(token: str = Security(oauth2_scheme), db: AsyncSession = Depends(get_db)):
    try:
        payload = jwt.decode(token, SECRET_KEY, algorithms=[ALGORITHM])
        cpf: str = payload.get("sub")
        if cpf is None:
            raise HTTPException(status_code=401, detail="Token inválido")
        
        resultado = await db.execute(select(Funcionario).filter_by(cpf=cpf))
        funcionario = resultado.scalar()
        if not funcionario:
            raise HTTPException(status_code=401, detail="Usuário não encontrado")

        return funcionario
    except JWTError:
        raise HTTPException(status_code=401, detail="Token inválido")

# Rota de login para gerar o token JWT
@app.post("/login", response_model=Token)
async def login(form_data: OAuth2PasswordRequestForm = Depends(), db: AsyncSession = Depends(get_db)):
    resultado = await db.execute(select(Funcionario).filter_by(cpf=form_data.username, senha=form_data.password))
    funcionario = resultado.scalar()

    if not funcionario:
        raise HTTPException(status_code=401, detail="Credenciais inválidas")

    access_token = create_access_token(data={"sub": funcionario.cpf})
    return {"access_token": access_token, "token_type": "bearer"}

# Rotas protegidas para Funcionário
@app.post("/funcionario/", dependencies=[Depends(get_current_user)])
async def create_funcionario(func: FuncionarioBase, db: AsyncSession = Depends(get_db)):
    async with db.begin():
        existe = await db.execute(select(Funcionario).filter_by(cpf=func.cpf))
        if existe.scalar():
            raise HTTPException(status_code=400, detail="CPF já cadastrado")
        novo_func = Funcionario(**func.dict())
        db.add(novo_func)
        await db.commit()
        return novo_func

@app.get("/funcionario/{id}", dependencies=[Depends(get_current_user)])
async def get_funcionario(id: int, db: AsyncSession = Depends(get_db)):
    resultado = await db.execute(select(Funcionario).filter_by(id=id))
    funcionario = resultado.scalar()
    if not funcionario:
        raise HTTPException(status_code=404, detail="Funcionário não encontrado")
    return funcionario

# Rotas protegidas para Cliente
@app.post("/cliente/", dependencies=[Depends(get_current_user)])
async def create_cliente(cliente: ClienteBase, db: AsyncSession = Depends(get_db)):
    async with db.begin():
        existe = await db.execute(select(Cliente).filter_by(cpf=cliente.cpf))
        if existe.scalar():
            raise HTTPException(status_code=400, detail="CPF já cadastrado")
        novo_cliente = Cliente(**cliente.dict())
        db.add(novo_cliente)
        await db.commit()
        return novo_cliente

@app.get("/cliente/{id}", dependencies=[Depends(get_current_user)])
async def get_cliente(id: int, db: AsyncSession = Depends(get_db)):
    resultado = await db.execute(select(Cliente).filter_by(id=id))
    cliente = resultado.scalar()
    if not cliente:
        raise HTTPException(status_code=404, detail="Cliente não encontrado")
    return cliente

# Rotas protegidas para Produto
@app.post("/produto/", dependencies=[Depends(get_current_user)])
async def create_produto(nome: str, foto: UploadFile = File(...), db: AsyncSession = Depends(get_db)):
    async with db.begin():
        async with aiofiles.open(f"images/{foto.filename}", "wb") as out_file:
            content = await foto.read()
            await out_file.write(content)
        novo_produto = Produto(nome=nome, foto=content)
        db.add(novo_produto)
        await db.commit()
        return novo_produto

@app.get("/produto/{id}", dependencies=[Depends(get_current_user)])
async def get_produto(id: int, db: AsyncSession = Depends(get_db)):
    resultado = await db.execute(select(Produto).filter_by(id=id))
    produto = resultado.scalar()
    if not produto:
        raise HTTPException(status_code=404, detail="Produto não encontrado")
    return produto
