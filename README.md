# MedConnect - Como rodar

## Requisitos

- Node.js 18 ou mais novo (confira com `node -v`)
- MySQL ligado (no Windows, o mais fácil é o XAMPP)
- Navegador (Chrome, Edge ou Firefox)

## Passo a passo

### 1. Ligar o MySQL

No XAMPP, clique em **Start** ao lado de **MySQL**.

### 2. Abrir o PowerShell na pasta do backend

```powershell
cd caminho\ate\MedConnect-enviar\backend
```

### 3. Instalar as dependências (só na primeira vez)

```powershell
npm install
```

### 4. Criar o arquivo `.env` (só na primeira vez)

Dentro da pasta `backend`, crie um arquivo chamado `.env` com este conteúdo:

```
PORT=3000
DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASSWORD=sua_senha_do_mysql
DB_NAME=medconnect
JWT_SECRET=troque_por_uma_frase_longa_e_secreta
```

Troque `sua_senha_do_mysql` pela senha do seu MySQL. No XAMPP, o `root` costuma ficar sem senha: nesse caso, deixe `DB_PASSWORD=` vazio.

### 5. Criar o banco de dados (só na primeira vez)

```powershell
npm run setup-db
```

Esse comando cria o banco `medconnect`, as tabelas, os dados de exemplo e a conta do administrador.

### 6. Ligar o servidor

```powershell
npm start
```

Quando aparecer `Servidor rodando em http://localhost:3000`, está funcionando.

### 7. Abrir no navegador

```
http://localhost:3000
```

## Login do administrador

| Campo | Valor |
| --- | --- |
| E-mail | `admin@medconnect.com` |
| Senha | `admin123` |

## Para desligar

Aperte `Ctrl + C` no PowerShell.

## Nas próximas vezes

Só é preciso repetir os passos 1, 2, 6 e 7.

## Comandos

Execute dentro da pasta `backend`:

| Comando | O que faz |
| --- | --- |
| `npm install` | Instala as dependências |
| `npm run setup-db` | Cria o banco, as tabelas e o administrador |
| `npm start` | Liga o servidor |

## Problemas comuns

**Não foi possível conectar ao MySQL**
Confira se o MySQL está ligado, se o `.env` está preenchido e se você já rodou `npm run setup-db`.

**Não foi possível preparar o banco**
Confira `DB_HOST`, `DB_USER` e `DB_PASSWORD` no `.env`.

**`npm` não é reconhecido**
O Node.js não está instalado, ou o PowerShell foi aberto antes da instalação. Instale o Node.js e abra um PowerShell novo.

**Porta 3000 já está em uso**
Feche o programa que está usando a porta, ou mude o `PORT` no `.env` e o `API_URL` em `frontend/js/app.js`.

**A página abre, mas nada carrega**
Abra o site por `http://localhost:3000`, e não clicando direto nos arquivos `.html`. Confira também se o servidor continua rodando no PowerShell.
```
