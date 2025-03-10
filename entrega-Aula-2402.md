
from fastapi import FastAPI, HTTPException, Depends, UploadFile, File
from sqlalchemy.ext.asyncio import AsyncSession, create_async_engine, async_sessionmaker
from sqlalchemy.orm import declarative_base
from sqlalchemy import Column, Integer, String, BLOB, select, update, delete
from pydantic import BaseModel, constr
import aiofiles

# Configuração do banco de dados
DATABASE_URL = "sqlite+aiosqlite:///./test.db"
engine = create_async_engine(DATABASE_URL, echo=True)
AsyncSessionLocal = async_sessionmaker(bind=engine, expire_on_commit=False)
Base = declarative_base()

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

# Rotas CRUD para Funcionário
@app.post("/funcionario/")
async def create_funcionario(func: FuncionarioBase, db: AsyncSession = Depends(get_db)):
    async with db.begin():
        existe = await db.execute(select(Funcionario).filter_by(cpf=func.cpf))
        if existe.scalar():
            raise HTTPException(status_code=400, detail="CPF já cadastrado")
        novo_func = Funcionario(**func.dict())  # Usando .dict() ao invés de .model_dump()
        db.add(novo_func)
        await db.commit()
        return novo_func

@app.get("/funcionario/{id}")
async def get_funcionario(id: int, db: AsyncSession = Depends(get_db)):
    resultado = await db.execute(select(Funcionario).filter_by(id=id))
    funcionario = resultado.scalar()
    if not funcionario:
        raise HTTPException(status_code=404, detail="Funcionário não encontrado")
    return funcionario

@app.put("/funcionario/{id}")
async def update_funcionario(id: int, func: FuncionarioBase, db: AsyncSession = Depends(get_db)):
    async with db.begin():
        funcionario = await db.execute(select(Funcionario).filter_by(id=id))
        funcionario = funcionario.scalar()
        if not funcionario:
            raise HTTPException(status_code=404, detail="Funcionário não encontrado")
        
        # Atualiza os dados
        funcionario.nome = func.nome
        funcionario.cpf = func.cpf
        funcionario.senha = func.senha
        await db.commit()
        return funcionario

@app.delete("/funcionario/{id}")
async def delete_funcionario(id: int, db: AsyncSession = Depends(get_db)):
    async with db.begin():
        funcionario = await db.execute(select(Funcionario).filter_by(id=id))
        funcionario = funcionario.scalar()
        if not funcionario:
            raise HTTPException(status_code=404, detail="Funcionário não encontrado")
        
        # Deleta o registro
        await db.execute(delete(Funcionario).filter_by(id=id))
        await db.commit()
        return {"detail": "Funcionário deletado com sucesso"}

@app.post("/funcionario/login/")
async def login(cpf: str, senha: str, db: AsyncSession = Depends(get_db)):
    resultado = await db.execute(select(Funcionario).filter_by(cpf=cpf, senha=senha))
    funcionario = resultado.scalar()
    if not funcionario:
        raise HTTPException(status_code=401, detail="Credenciais inválidas")
    return {"message": "Login bem-sucedido"}

# Rotas CRUD para Cliente
@app.post("/cliente/")
async def create_cliente(cliente: ClienteBase, db: AsyncSession = Depends(get_db)):
    async with db.begin():
        existe = await db.execute(select(Cliente).filter_by(cpf=cliente.cpf))
        if existe.scalar():
            raise HTTPException(status_code=400, detail="CPF já cadastrado")
        novo_cliente = Cliente(**cliente.dict())  # Usando .dict() ao invés de .model_dump()
        db.add(novo_cliente)
        await db.commit()
        return novo_cliente

@app.get("/cliente/{id}")
async def get_cliente(id: int, db: AsyncSession = Depends(get_db)):
    resultado = await db.execute(select(Cliente).filter_by(id=id))
    cliente = resultado.scalar()
    if not cliente:
        raise HTTPException(status_code=404, detail="Cliente não encontrado")
    return cliente

@app.put("/cliente/{id}")
async def update_cliente(id: int, cliente: ClienteBase, db: AsyncSession = Depends(get_db)):
    async with db.begin():
        cliente_db = await db.execute(select(Cliente).filter_by(id=id))
        cliente_db = cliente_db.scalar()
        if not cliente_db:
            raise HTTPException(status_code=404, detail="Cliente não encontrado")
        
        # Atualiza os dados
        cliente_db.nome = cliente.nome
        cliente_db.cpf = cliente.cpf
        await db.commit()
        return cliente_db

@app.delete("/cliente/{id}")
async def delete_cliente(id: int, db: AsyncSession = Depends(get_db)):
    async with db.begin():
        cliente = await db.execute(select(Cliente).filter_by(id=id))
        cliente = cliente.scalar()
        if not cliente:
            raise HTTPException(status_code=404, detail="Cliente não encontrado")
        
        # Deleta o registro
        await db.execute(delete(Cliente).filter_by(id=id))
        await db.commit()
        return {"detail": "Cliente deletado com sucesso"}

# Rotas CRUD para Produto
@app.post("/produto/")
async def create_produto(nome: str, foto: UploadFile = File(...), db: AsyncSession = Depends(get_db)):
    async with db.begin():
        async with aiofiles.open(f"images/{foto.filename}", "wb") as out_file:
            content = await foto.read()
            await out_file.write(content)
        novo_produto = Produto(nome=nome, foto=content)
        db.add(novo_produto)
        await db.commit()
        return novo_produto

@app.get("/produto/{id}")
async def get_produto(id: int, db: AsyncSession = Depends(get_db)):
    resultado = await db.execute(select(Produto).filter_by(id=id))
    produto = resultado.scalar()
    if not produto:
        raise HTTPException(status_code=404, detail="Produto não encontrado")
    return produto

@app.put("/produto/{id}")
async def update_produto(id: int, nome: str, foto: UploadFile = File(None), db: AsyncSession = Depends(get_db)):
    async with db.begin():
        produto_db = await db.execute(select(Produto).filter_by(id=id))
        produto_db = produto_db.scalar()
        if not produto_db:
            raise HTTPException(status_code=404, detail="Produto não encontrado")
        
        # Atualiza nome
        produto_db.nome = nome
        
        # Atualiza foto se fornecida
        if foto:
            async with aiofiles.open(f"images/{foto.filename}", "wb") as out_file:
                content = await foto.read()
                await out_file.write(content)
            produto_db.foto = content
        
        await db.commit()
        return produto_db

@app.delete("/produto/{id}")
async def delete_produto(id: int, db: AsyncSession = Depends(get_db)):
    async with db.begin():
        produto = await db.execute(select(Produto).filter_by(id=id))
        produto = produto.scalar()
        if not produto:
            raise HTTPException(status_code=404, detail="Produto não encontrado")
        
        # Deleta o registro
        await db.execute(delete(Produto).filter_by(id=id))
        await db.commit()
        return {"detail": "Produto deletado com sucesso"}
