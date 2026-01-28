"""
todo_app
├── alembic
│   ├── versions
│   ├── env.py
│   └── script.py.mako
├── alembic.ini
├── requirements.txt
├── main.py
├── database.py
├── models
│   ├── __init__.py
│   └── tasks.py
├── schemas
│   ├── __init__.py
│   └── tasks.py
├── repositories/
│   ├── __init__.py
│   └── tasks.py
├── routes
│   ├── __init__.py
│   └── tasks.py
├── .env.example
├── README.md
└── setup.py
"""

print("=== requirements.txt ===")
print("""fastapi==0.104.1
uvicorn[standard]==0.24.0
sqlalchemy==2.0.23
alembic==1.12.1
asyncpg==0.29.0
psycopg2-binary==2.9.9
pydantic==2.5.0
python-dotenv==1.0.0""")

print("\n" + "="*50 + "\n")

print("=== main.py ===")
print("""from fastapi import FastAPI
from routes import tasks as tasks_router

app = FastAPI(title="To-Do API", version="1.0.0")

app.include_router(tasks_router.router, prefix="/api")

@app.get("/")
async def root():
    return {"message": "To-Do API is running"}""")

print("\n" + "="*50 + "\n")

print("=== database.py ===")
print("""from sqlalchemy.ext.asyncio import AsyncSession, create_async_engine, async_sessionmaker
from sqlalchemy.orm import declarative_base
import os
from dotenv import load_dotenv

load_dotenv()

DATABASE_URL = os.getenv(
    "DATABASE_URL", 
    "postgresql+asyncpg:
)

engine = create_async_engine(DATABASE_URL, echo=True)
AsyncSessionLocal = async_sessionmaker(
    engine, 
    class_=AsyncSession, 
    expire_on_commit=False
)
Base = declarative_base()

async def get_session() -> AsyncSession:
    async with AsyncSessionLocal() as session:
        try:
            yield session
        finally:
            await session.close()""")

print("\n" + "="*50 + "\n")

print("=== models/__init__.py ===")
print("\"\"\"Models package\"\"\"")

print("\n" + "="*50 + "\n")

print("=== models/tasks.py ===")
print("""from sqlalchemy import Column, Integer, String, Boolean
from database import Base

class Task(Base):
    __tablename__ = "tasks"
    
    id = Column(Integer, primary_key=True, index=True)
    title = Column(String(100), nullable=False)
    description = Column(String, default="")
    is_completed = Column(Boolean, default=False)""")

print("\n" + "="*50 + "\n")

print("=== schemas/__init__.py ===")
print("\"\"\"Schemas package\"\"\"")

print("\n" + "="*50 + "\n")

print("=== schemas/tasks.py ===")
print("""from pydantic import BaseModel, Field
from typing import Optional

class TaskBase(BaseModel):
    title: str = Field(..., min_length=1, max_length=100)
    description: Optional[str] = None
    is_completed: bool = False

class TaskCreate(TaskBase):
    pass

class TaskOut(TaskBase):
    id: int
    
    class Config:
        from_attributes = True""")

print("\n" + "="*50 + "\n")

print("=== repositories/__init__.py ===")
print("\"\"\"Repositories package\"\"\"")

print("\n" + "="*50 + "\n")

print("=== repositories/tasks.py ===")
print("""from sqlalchemy.ext.asyncio import AsyncSession
from sqlalchemy import select
from models.tasks import Task
from typing import Optional

async def create_task(db: AsyncSession, task_data: dict) -> Task:
    task = Task(**task_data)
    db.add(task)
    await db.commit()
    await db.refresh(task)
    return task

async def get_task_by_id(db: AsyncSession, task_id: int) -> Optional[Task]:
    result = await db.execute(select(Task).where(Task.id == task_id))
    return result.scalar_one_or_none()

async def delete_task(db: AsyncSession, task: Task) -> None:
    await db.delete(task)
    await db.commit()""")

print("\n" + "="*50 + "\n")

print("=== routes/__init__.py ===")
print("\"\"\"Routes package\"\"\"")

print("\n" + "="*50 + "\n")

print("=== routes/tasks.py ===")
print("""from fastapi import APIRouter, Depends, HTTPException, status
from sqlalchemy.ext.asyncio import AsyncSession

from database import get_session
from models.tasks import Task
from schemas.tasks import TaskCreate, TaskOut
from repositories import tasks as task_repo

router = APIRouter(prefix="/tasks", tags=["tasks"])

@router.post("/", response_model=TaskOut, status_code=status.HTTP_201_CREATED)
async def create_task(
    task: TaskCreate,
    db: AsyncSession = Depends(get_session)
):
    task_data = task.model_dump()
    created_task = await task_repo.create_task(db, task_data)
    return created_task

@router.get("/{task_id}", response_model=TaskOut)
async def get_task(
    task_id: int,
    db: AsyncSession = Depends(get_session)
):
    task = await task_repo.get_task_by_id(db, task_id)
    if not task:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail="Task not found"
        )
    return task

@router.delete("/{task_id}")
async def delete_task(
    task_id: int,
    db: AsyncSession = Depends(get_session)
):
    task = await task_repo.get_task_by_id(db, task_id)
    if not task:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail="Task not found"
        )
    
    await task_repo.delete_task(db, task)
    return {"status": "deleted"}""")

print("\n" + "="*50 + "\n")

print("=== alembic.ini ===")
print("""[alembic]
script_location = alembic
prepend_sys_path = .
version_path_separator = os
sqlalchemy.url = postgresql:

[post_write_hooks]
hooks = black
black.type = console_scripts
black.entrypoint = black
black.options = -l 88

[loggers]
keys = root,sqlalchemy,alembic

[handlers]
keys = console

[formatters]
keys = generic

[logger_root]
level = WARN
handlers = console
qualname =

[logger_sqlalchemy]
level = WARN
handlers =
qualname = sqlalchemy.engine

[logger_alembic]
level = INFO
handlers =
qualname = alembic

[handler_console]
class = StreamHandler
args = (sys.stderr,)
level = NOTSET
formatter = generic

[formatter_generic]
format = %(levelname)-5.5s [%(name)s] %(message)s
datefmt = %H:%M:%S""")

print("\n" + "="*50 + "\n")

print("=== alembic/env.py ===")
print("""import asyncio
from logging.config import fileConfig
from sqlalchemy import pool
from sqlalchemy.engine import Connection
from sqlalchemy.ext.asyncio import async_engine_from_config
from alembic import context

import sys
import os
sys.path.append(os.path.dirname(os.path.dirname(__file__)))

from database import Base
from models.tasks import Task

config = context.config
if config.config_file_name is not None:
    fileConfig(config.config_file_name)

target_metadata = Base.metadata

def run_migrations_offline() -> None:
    url = config.get_main_option("sqlalchemy.url")
    context.configure(
        url=url,
        target_metadata=target_metadata,
        literal_binds=True,
        dialect_opts={"paramstyle": "named"},
    )

    with context.begin_transaction():
        context.run_migrations()

def do_run_migrations(connection: Connection) -> None:
    context.configure(connection=connection, target_metadata=target_metadata)
    with context.begin_transaction():
        context.run_migrations()

async def run_async_migrations() -> None:
    connectable = async_engine_from_config(
        config.get_section(config.config_ini_section, {}),
        prefix="sqlalchemy.",
        poolclass=pool.NullPool,
    )

    async with connectable.connect() as connection:
        await connection.run_sync(do_run_migrations)

    await connectable.dispose()

def run_migrations_online() -> None:
    asyncio.run(run_async_migrations())

if context.is_offline_mode():
    run_migrations_offline()
else:
    run_migrations_online()""")

print("\n" + "="*50 + "\n")

print("=== alembic/script.py.mako ===")
print("""\"\"\"${message}

Revision ID: ${up_revision}
Revises: ${down_revision | comma,n}
Create Date: ${create_date}

from alembic import op
import sqlalchemy as sa
${imports if imports else ""}

revision = ${repr(up_revision)}
down_revision = ${repr(down_revision)}
branch_labels = ${repr(branch_labels)}
depends_on = ${repr(depends_on)}


def upgrade() -> None:
    ${upgrades if upgrades else "pass"}


def downgrade() -> None:
    ${downgrades if downgrades else "pass"}""")

print("\n" + "="*50 + "\n")

print("=== .env.example ===")
print("""DATABASE_URL=postgresql+asyncpg://username:password@localhost/todo_db""")

print("\n" + "="*50 + "\n")

print("=== README.md ===")
print("""# To-Do API


```bash
git clone <repository-url>
cd todo_app

bash
pip install -r requirements.txt

sql
CREATE DATABASE todo_db;
CREATE USER username WITH PASSWORD 'password';
GRANT ALL PRIVILEGES ON DATABASE todo_db TO username;

bash
DATABASE_URL=postgresql+asyncpg:

bash
alembic init alembic

alembic revision --autogenerate -m "create tasks table"

alembic upgrade head
Запустите приложение:

bash
uvicorn main:app --reload
API Endpoints
Создать задачу
http
POST /api/tasks/
Content-Type: application/json

{
    "title": "Купить продукты",
    "description": "Молоко, хлеб, яйца",
    "is_completed": false
}
Получить задачу
http
GET /api/tasks/{id}
Удалить задачу
http
DELETE /api/tasks/{id}
Структура проекта
text
todo_app/
├── alembic/          
├── models/            
├── schemas/           
├── repositories/      
├── routes/           
├── database.py       
├── main.py          
└── requirements.txt 
bash
curl -X POST "http:
  -H "Content-Type: application/json" 
  -d '{"title": "Тестовая задача", "description": "Описание"}'

curl "http://localhost:8000/api/tasks/1"

curl -X DELETE "http://localhost:8000/api/tasks/1"
```""")

print("\n" + "="*50 + "\n")
