## 🚀 TAREFAS-DOCKER

Alunos:  
        Vítor Vinícius dos Santos Leal - 2412818   
        Jorge Aurelio Pereira Lobo - 2411169

Aplicação cliente–servidor containerizada com Docker e Docker Compose:

🧠 Backend: Node.js + Express

⚛️ Frontend: React + Vite

🐘 Banco: PostgreSQL

Ambiente isolado, reprodutível e pronto para desenvolvimento/apresentação.

## 📁 Estrutura do Projeto

TAREFAS-DOCKER/

├─ backend/  
│  ├─ node_modules/  
│  ├─ src/   
│  │  └─ server.js   
│  ├─ .env   
│  ├─ .gitignore   
│  ├─ Dockerfile   
│  ├─ package-lock.json   
│  ├─ package.json   
│  └─ README.md      
│

├─ frontend/    
│  ├─ node_modules/    
│  ├─ public/   
│  ├─ src/    
│  ├─ .gitignore    
│  ├─ Dockerfile    
│  ├─ eslint.config.js    
│  ├─ index.html     
│  ├─ package-lock.json    
│  ├─ package.json     
│  ├─ README.md     
│  └─ vite.config.js     
│ 

├─ docker-compose.yml     
└─ README.md   ← (este arquivo)     


## 🧾 Pré-requisitos e Tecnologias

Antes de rodar o projeto, instale:    

| Ferramenta                                         | Versão recomendada | Descrição                            |
| -------------------------------------------------- | ------------------ | ------------------------------------ |
| [Docker](https://www.docker.com/)                  | ≥ 20.10            | Executa containers                   |
| [Docker Compose](https://docs.docker.com/compose/) | ≥ 1.29             | Orquestra múltiplos containers       |
| [Node.js](https://nodejs.org/)                     | ≥ 18.x             | (Somente se quiser rodar localmente) |
| [Git](https://git-scm.com/)                        | ≥ 2.x              | Clonar o repositório                 |
| [DBeaver](https://dbeaver.io/)                     | —                  | Cliente gráfico para PostgreSQL      |

<br>

![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-43853D?style=for-the-badge&logo=node.js&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=FFD62E)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![DBeaver](https://img.shields.io/badge/DBeaver-372923?style=for-the-badge&logo=dbeaver&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-404D59?style=for-the-badge)
![JavaScript](https://img.shields.io/badge/JavaScript-F7E017?style=for-the-badge&logo=javascript&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![Visual Studio Code](https://img.shields.io/badge/VSCode-007ACC?style=for-the-badge&logo=visualstudiocode&logoColor=white)


 
## ⚙️ Variáveis de Ambiente
DBeaver (cliente SQL)

Backend (backend/.env)   
PORT=3001     
DB_HOST=postgres_db    
DB_PORT=5432     
DB_USER=postgres    
DB_PASSWORD=pgAdmin123    
DB_NAME=tarefasdb   


DB_HOST=postgres_db é o nome do serviço do banco definido no Compose (rede interna do Docker).


## ▶️ Como executar

🧩 Como clonar e executar o projeto

1️⃣ Clone este repositório:

git clone https://github.com/vitu15/tarefas-docker.git


2️⃣ Acesse a pasta do projeto:

cd tarefas-docker


3️⃣ Suba todos os containers:

```docker compose up --build```  

Aguarde os três containers subirem.

Acessos
    
Serviço	  | Endereço     
Frontend  |	http://localhost:5173    

Backend	  | http://localhost:3001    

PostgreSQL (Docker) |	Host: localhost • Porta: 5433    

## 🐘 Conectar ao banco no DBeaver

Database → New Connection → PostgreSQL

Preencha:

Host: localhost

Port: 5433

Database: tarefasdb

User: postgres

Password: pgAdmin123

Test Connection → Finish

Abra Schemas → public → Tables → tarefas → View Data (All Rows) para ver os registros.


## 🔍 Testes rápidos
Backend “up” e conectado   
GET http://localhost:3001/   


Resposta esperada:   

{"message":"API de Tarefas está funcionando!",      "database_status":"Conectado"}   

Listar tarefas    
GET http://localhost:3001/tarefas    

Inserir tarefa    
curl -X POST http://localhost:3001/tarefas \    
  -H "Content-Type: application/json" \  
  -d "{\"descricao\":\"Nova tarefa via API\"}"  


Depois confira no DBeaver:   

SELECT * FROM tarefas ORDER BY id;        

## 🧰 Comandos úteis      
Ação |	```Comando```    
Subir em background	```docker compose up -d```    
Ver logs do backend	```docker logs -f backend```    
Parar/remover stack	```docker compose down```    
Entrar no Postgres (container)	```docker exec -it postgres_db psql -U postgres -d tarefasdb```      
Listar containers ativos ```docker ps ```   


## 🧠 Observações

Se o DBeaver mostrar dados “antigos”, verifique se está conectado em localhost:5433 (container) e não no Postgres local (5432).

A tabela tarefas é criada automaticamente pelo backend na primeira conexão bem-sucedida.

O volume pgdata mantém os dados do banco mesmo após docker compose down.