# Como rodar o interpret

> Bem-vindo(a)!
> Este guia passo a passo ajudará você a configurar o ambiente na sua máquina para rodar o projeto Interpret localmente. Nossa arquitetura é dividida em várias partes, e aqui você aprenderá a subir cada uma delas de forma independente.

## Pré-requisitos Gerais
Antes de começar, certifique-se de ter as seguintes ferramentas instaladas no seu sistema operacional principal:
- Java 21 e Maven 3.9.9 (para o Backend e BFF)
- Node.js e npm (para o Frontend)
- Git (para clonar os repositórios)
- Docker Desktop (para usuários de Windows) 

---

## 0. Configuração Extra para Usuários de Windows (WSL 2)

> [!note] Usuários de Linux
> Se você utiliza Linux nativo, pode pular toda esta seção e ir direto para o Passo 1.

O Windows Subsystem for Linux (WSL) permite que você rode uma distribuição Linux no seu sistema Windows de forma contínua. Este guia orienta você na instalação, configuração e gerenciamento de distribuições Linux em uma máquina Windows para rodar o Docker adequadamente.

### Passos para Instalar e Usar uma Distribuição Linux
1. Execute o Windows PowerShell como Administrador.
2. Instale o wsl
```powershell
 wsl --install
```
3. Verifique as distribuições Linux disponíveis para instalação executando:
   ```powershell
   wsl --list --online
   ```
4. Para este tutorial, instalaremos o Debian. Execute:
   ```powershell
   wsl --install -d Debian
   ```
5. Após a instalação, você será solicitado a configurar um nome de usuário e senha.
6. Verifique a versão instalada:
   ```bash
   cat /etc/os-release
   ```
   *(No momento da escrita, a versão padrão é Debian 12 Bookworm).*

### Adicionando Sudo e Configurando Acesso de Usuário
Verifique se o seu usuário pode rodar o sudo:
```bash
sudo --version
```
Se o sudo não estiver instalado ou seu usuário não estiver no grupo sudoers, siga os passos abaixo:
1. Instale o sudo (talvez seja necessário acessar como root antes com `su -`):
   ```bash
   apt install sudo -y
   ```
2. Adicione seu usuário ao grupo sudoers:
   ```bash
   sudo usermod -aG sudo <seu-nome-de-usuario>
   ```

### Atualizando o Sistema e Pacotes Instalados
Atualize a lista de pacotes e faça o upgrade de todos eles:
```bash
sudo apt update
sudo apt upgrade -y
```

### Instalando Pacotes Básicos
```bash
sudo apt install curl wget zip unzip net-tools vim tldr apt-transport-https gnupg2 -y
```
Para sair da sua sessão Linux, digite `exit`.

### Verificando e Gerenciando Instâncias Linux
- **Listar distribuições instaladas e seus status (no PowerShell):**
  ```powershell
  wsl --list --verbose
  ```
- **Parar uma instância Linux em execução:**
  ```powershell
  wsl --terminate Debian
  ```
- **Iniciar uma instância específica:**
  ```powershell
  wsl -d Debian -u <seu-nome-de-usuario>
  ```
 
 **Importante:**
- Rodar o projeto dentro da pasta /home.
- Para entrar na pasta home use `cd ..` até retornar à raiz
### Integração com o Docker Desktop
Primeiro instale o docker desktop: https://desktop.docker.com/win/main/amd64/Docker%20Desktop%20Installer.exe
Com o Docker Desktop aberto no Windows:
1. Vá nas Configurações (engrenagem).
2. Em "General", marque "Use the WSL 2 based engine".
3. Em "Resources" > "WSL Integration", ative a chave para o **Debian**.
4. Clique em "Apply & restart".

---

## 1. Banco de Dados (PostgreSQL)

O banco de dados armazena todas as informações da nossa aplicação. 

**Para Windows e Linux:**
1. Abra o seu terminal (PowerShell/CMD no Windows, ou Terminal no Linux) e clone o repositório:
   ```bash
   git clone [http://mackcloud.mackenzie.br/gitlab/mackleaps/active-projects/interpret/interpret-db.git]
   cd /sua-pasta/interpret-db
   ```
2. Crie um arquivo `.env` na raiz (junto ao `docker-compose.yaml`) baseado no `.env.example`:
   ```env
   # Banco de Dados PostgreSQL
   POSTGRES_USER=
   POSTGRES_PASSWORD=
   POSTGRES_DB=
     
   # pgAdmin
   PGADMIN_DEFAULT_EMAIL=
   PGADMIN_DEFAULT_PASSWORD=
   ```
3. Complemente as informações usando o que está presente no arquivo docker-compose.yaml(repita isso em todos os .env) 
4. **Inicie o contêiner:**
   - **Para Windows (via WSL no PowerShell):**
     ```powershell
     wsl docker compose up -d
     ```
   - **Para Linux (no Terminal padrão):**
     ```bash
     docker compose up -d
     ```

---

## 2. Keycloak (Autenticação e Identidade)

O Keycloak é o nosso gerenciador de identidades.

**Para Windows e Linux:**
1. Clone o repositório do Keycloak:
   ```bash
   git clone [http://mackcloud.mackenzie.br/gitlab/mackleaps/active-projects/interpret/interpret-keycloak.git]
   cd /sua-pasta/interpret-keycloak
   ```
2. Crie um arquivo `.env` na raiz (junto ao `pom.xml`) a partir do `.env.example`:
   ```env
   POSTGRES_USER=
   POSTGRES_PASSWORD=
   ```

3. **Inicie o contêiner:**
   - **Para Windows (via WSL no PowerShell):**
     ```powershell
     wsl docker compose up -d
     ```
   - **Para Linux (no Terminal padrão):**
     ```bash
     docker compose up -d
     ```

---

## 3. Backend (API Core)

Este é o coração da aplicação, onde ficam as regras de negócio.

**Para Windows e Linux (Execução Nativa):**
1. Clone o repositório:
   ```bash
   git clone [http://mackcloud.mackenzie.br/gitlab/mackleaps/active-projects/interpret/interpret-backend.git]
   cd /sua-pasta/interpret-backend
   ```
2. Crie um arquivo `.env` na raiz (junto ao `pom.xml`) e copie o conteúdo de `.env.example`:
   ```env
   PROFILE_ACTIVE=dev

 database usado
DATABASE=interpret
DATABASE_HOST=
DATABASE_PORT=
SPRING_DATASOURCE_URL=

 user e password do DB
DB_USERNAME=interpret
DB_PASSWORD=admin

# propriedades do email service
MAIL_HOST=smtp.gmail.com
MAIL_PORT=587
MAIL_USERNAME=interpretmackenzie@gmail.com
MAIL_PASSWORD=syxwhapdlrvpxean

BFF_URL=http://localhost:8080/apps/interpret-bff
FRONTEND_URL=http://localhost:5173/interpret/
   ```
3. Rode a aplicação (no PowerShell/CMD ou Terminal do Linux):
   ```bash
   mvn clean install
   mvn spring-boot:run
   ```

---

## 4. BFF (Backend for Frontend)

O BFF serve como uma "ponte" entre o Frontend e o Backend Core.

**Para Windows e Linux (Execução Nativa):**
1. Clone o repositório:
   ```bash
   git clone [http://mackcloud.mackenzie.br/gitlab/mackleaps/active-projects/interpret/interpret-bff.git]
   cd /sua-pasta/interpret-bff
   ```
2. Crie o arquivo `.env` na raiz do projeto BFF:
   ```env
   JAVA_OPTS=
   PROFILE_ACTIVE=dev
   BACKEND_URL=
   FRONTEND_URL=

   # BFF URL DEVE CONTER /apps/interpret-bff
   BFF_URL=

   # keycloak
   KEYCLOAK_URL=
   KEYCLOAK_CLIENT_ID=
   KEYCLOAK_CLIENT_SECRET=
   KEYCLOAK_AUTHORIZATION_GRANT_TYPE=
   KEYCLOAK_USERNAME=
   KEYCLOAK_PASSWORD=
   KEYCLOAK_USERNAME_ATTRIBUTE=
   KEYCLOAK_ISSUER_URI=
   KEYCLOAK_REDIRECT_URI=
   KEYCLOAK_REALM=
   KEYCLOAK_GRANT_TYPE=
   KEYCLOAK_MANAGE_USERS_CLIENT_ID=

   REDIS_HOST=
   REDIS_PORT=
   ```
3. Rode a aplicação:
   ```bash
   mvn clean install
   mvn spring-boot:run
   ```

---

## 5. Frontend (Vue.js / SPA)

Interface com a qual o usuário interage.

**Para Windows e Linux (Execução Nativa):**
1. Clone o repositório:
   ```bash
   git clone [http://mackcloud.mackenzie.br/gitlab/mackleaps/active-projects/interpret/interpret-spa.git]
   cd /sua-pasta/interpret-spa
   ```
2. Crie um arquivo `.env` a partir do `.env.example`:
   ```env
   VITE_BFF_URL=
   VITE_BACKEND_URL=
   VITE_FRONT_URL=
   HTTP_PROXY=
   HTTPS_PROXY=
   ```
3. Instale as dependências:
   ```bash
   npm install
   ```
4. Rode o servidor de desenvolvimento:
   ```bash
   npm run dev
   ```