# AeroCode | Sistema de Gestão e Relatórios Aeronáuticos

## LEIA ATENTAMENTE A ESSAS DEPENDENCIAS, EXISTEM FUNÇÕES QUE SÓ RODAM COM ELAS:

![Node.js](https://img.shields.io/badge/Node.js-v24.15.0-339933?style=flat&logo=nodedotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![MySQL](https://img.shields.io/badge/MySQL-00758F?style=flat&logo=mysql&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat&logo=prisma&logoColor=white)

Este documento centraliza as instruções necessárias para configurar o ambiente, preparar o banco de dados e inicializar a aplicação do zero.

# 🛠️ Pré-requisitos
Certifique-se de ter instalado em sua máquina:

Node.js (Versão LTS recomendada)

NPM (Gerenciador de pacotes nativo do Node)

MySQL Server ativo e em execução

⚙️ Configuração Inicial
# 1. Instalação de Dependências
Abra o terminal e execute a instalação dos pacotes para ambas as partes do projeto:

# Instalando pacotes do Backend
cd backend
npm install
cd ..

# Instalando pacotes do Frontend
cd frontend-app
npm install

# 2. Variáveis de Ambiente (.env)
Dentro do diretório backend/, crie um arquivo chamado .env baseando-se estritamente no modelo do arquivo .envexample.txt presente na mesma pasta.

Exemplo de preenchimento obrigatório:

DATABASE_URL="mysql://root:SUA_SENHA_AQUI@localhost:3306/aerocode"
DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASS=SUA_SENHA_AQUI
DB_NAME=aerocode
PORT=3001

# ⚠️ ATENÇÃO: Mantenha a porta do backend fixada em PORT=3001 e certifique-se de substituir SUA_SENHA_AQUI pela credencial do seu MySQL local. O nome do banco aerocode no final da URL não deve ser alterado.

# 3. Preparação do Banco de Dados
Acesse o seu cliente MySQL e execute o comando abaixo para criar a base de dados utilizada pelo Prisma:

CREATE DATABASE aerocode;

Com o banco criado, retorne ao terminal na pasta backend/ para gerar a estrutura das tabelas e alimentar os dados iniciais:

# Executar as migrations do Prisma
npx prisma migrate dev

# Popular o banco de dados (Seed)
npm run seed

🔐 Credenciais de Acesso (Seed)
O comando de seed gera automaticamente a seguinte conta administrativa para acesso ao sistema:

Usuário / Login: admin

Senha: admin123

Função: Administrador

Fluxo de Autenticação
O usuário insere as credenciais informadas acima na interface do Frontend.

O Frontend direciona a requisição de login para o servidor Backend.

O Backend valida os dados realizando a consulta via Prisma no banco MySQL.

Sendo válidos, a sessão é liberada e o acesso ao sistema é concedido.

# ▶️ Executando a Aplicação
Para rodar o projeto completo, você precisará de dois terminais simultâneos:

Terminal 1: Backend

cd backend
npm run dev

O servidor backend estará ativo em: http://localhost:3001

Terminal 2: Frontend

cd frontend-app
npm run dev

A interface web estará ativa em: http://localhost:3000

💡 Dica: Se desejar ocultar o botão flutuante de ferramentas de desenvolvimento do Next.js na tela, basta clicar nele e seguir o caminho: Preferences -> Hide Dev Tools.

📅 Controle de Etapas
⚠️ Nota de Preenchimento: Na aba correspondente às etapas do projeto, lembre-se de preencher obrigatoriamente os campos de Data e Horário de execução.

📋 Guia Rápido de Comandos

# 1. Frontend Setup
cd frontend-app && npm install

# 2. Backend Setup
cd ../backend && npm install

# 3. Banco de Dados (No console MySQL)
# CREATE DATABASE aerocode;

# 4. Migrations & Seed (Dentro da pasta backend)
npx prisma migrate dev
npm run seed

# 5. Iniciar Backend (Pasta backend)
npm run dev

# 6. Iniciar Frontend (Pasta frontend-app)
npm run dev
