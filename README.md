# 🎓 CorrEnem — Corretor Inteligente de Redação ENEM

**CorrEnem** é uma plataforma web que ajuda estudantes a se prepararem para a redação do ENEM. A aplicação usa Inteligência Artificial (via [Groq](https://groq.com)) para corrigir textos segundo as **5 competências oficiais**, gerar temas inéditos e ler redações manuscritas a partir de fotos.

---

## ✨ Funcionalidades

- **Correção por competências (C1 a C5):** nota de 0 a 200 em cada competência, com identificação de desvios gramaticais e de coesão, comentário geral e explicação do cálculo da nota final.
- **Geração de temas com IA:** temas inéditos no estilo ENEM, com eixos temáticos variados, textos motivadores e imagens do Unsplash baseadas em palavras-chave.
- **Envio de manuscrito (OCR com visão):** upload de foto da redação escrita à mão. O modelo de visão verifica se a imagem é mesmo uma folha de redação e rejeita fotos de pessoas, objetos etc.
- **Modos de prática:**
  - **Dissertativo padrão:** escrita livre em folha pautada simulada, com contagem de linhas e palavras em tempo real.
  - **Roteiro orientado:** pergunta-guia por parágrafo para estruturar o texto.
  - **Exemplar nota 1000:** redação modelo gerada por IA, com justificativas técnicas por competência.
- **Contas e histórico:** cadastro com verificação por e-mail, login com Google, recuperação de senha, histórico de redações e rascunhos salvos.

---

## 🛠️ Tecnologias

| Camada | Stack |
| --- | --- |
| **Front-end** | React 19, Vite, Tailwind CSS 4, Axios, Lucide React |
| **Back-end** | Python 3.12+, FastAPI, Uvicorn, SQLAlchemy, Pydantic, Pillow |
| **Banco de dados** | PostgreSQL |
| **IA** | Groq: `llama-3.3-70b-versatile` (correção) e `llama-4-scout-17b-16e-instruct` (visão/OCR) |
| **E-mail** | Brevo (API HTTP) |
| **Autenticação** | Hash PBKDF2-HMAC-SHA256 com salt, Google OAuth |
| **Deploy** | Railway |

---

## 📁 Estrutura do projeto

```
CorrEnem/
├── backend/
│   ├── main.py              # Aplicação FastAPI
│   ├── auth.py              # Utilitários de autenticação
│   ├── database.py          # Conexão e modelos (SQLAlchemy)
│   ├── routers/             # auth, correcao, historico, manuscrito, temas
│   ├── services/            # Cliente Groq, fallbacks, imagens
│   ├── requirements.txt
│   ├── Procfile
│   └── .env.example
├── frontend/
│   ├── src/
│   │   ├── components/      # AuthModal, RedacaoForm, ResultadoCard, Header...
│   │   ├── config/api.js    # URL base da API
│   │   └── data/temasEnem.js
│   ├── package.json
│   └── .env.example
└── planejamento/            # Documentação de arquitetura, banco e deploy
```

---

## 🚀 Como rodar localmente

### Pré-requisitos

- Python 3.12 ou superior
- Node.js 18 ou superior
- Um banco PostgreSQL (local ou no Railway)
- Chave de API da Groq: [console.groq.com/keys](https://console.groq.com/keys)

### 1. Clonar o repositório

```bash
git clone https://github.com/iarleymarques55-design/CorrEnem.git
cd CorrEnem
```

### 2. Back-end

```bash
cd backend
python -m venv venv

# Windows (PowerShell)
.\venv\Scripts\Activate.ps1
# Linux/macOS
source venv/bin/activate

pip install -r requirements.txt
cp .env.example .env   # preencha os valores (veja a tabela abaixo)
python main.py
```

A API sobe em `http://127.0.0.1:8000`. A documentação interativa fica em `http://127.0.0.1:8000/docs`.

### 3. Front-end

```bash
cd frontend
npm install
cp .env.example .env.local
npm run dev
```

O front-end abre em `http://localhost:5173`.

---

## 🔑 Variáveis de ambiente

### Back-end (`backend/.env`)

| Variável | Descrição |
| --- | --- |
| `DATABASE_URL` | String de conexão do PostgreSQL |
| `GROQ_API_KEY` | Chave da API da Groq |
| `BREVO_API_KEY` | Chave da API do Brevo (envio de e-mails) |
| `BREVO_REMETENTE_EMAIL` | E-mail remetente validado no Brevo |
| `BREVO_REMETENTE_NOME` | Nome exibido como remetente |
| `GOOGLE_CLIENT_ID` | Client ID do Google OAuth |
| `GOOGLE_CLIENT_SECRET` | Client Secret do Google OAuth |
| `ALLOWED_ORIGINS` | Origens permitidas no CORS (URL do front, sem barra final) |
| `ENVIRONMENT` | `development` ou `production` |
| `SHOW_CONSOLE_CODES` | Opcional: mostra códigos de verificação no console (só em dev) |

### Front-end (`frontend/.env.local`)

| Variável | Descrição |
| --- | --- |
| `VITE_API_URL` | URL do back-end (`http://localhost:8000` em desenvolvimento) |

> ⚠️ Nunca envie arquivos `.env` para o GitHub.

---

## 📡 Principais endpoints da API

| Grupo | Método e rota | Descrição |
| --- | --- | --- |
| **Autenticação** | `POST /auth/cadastrar` | Cria conta |
| | `POST /auth/verificar-email` | Confirma o e-mail com código |
| | `POST /auth/login` | Login com e-mail e senha |
| | `POST /auth/google` | Login com Google |
| | `POST /auth/solicitar-reset` | Inicia recuperação de senha |
| | `PUT /auth/perfil` | Atualiza o perfil |
| **Correção** | `POST /corrigir` | Corrige a redação por competências |
| **Manuscrito** | `POST /transcrever-manuscrito` | Lê redação a partir de foto |
| **Temas** | `POST /gerar-tema` | Gera tema inédito |
| | `POST /gerar-roteiro` | Gera roteiro orientado |
| | `POST /exemplar-referencia` | Gera exemplar nota 1000 |
| **Histórico** | `GET /redacoes/usuario` | Lista redações do usuário |
| | `POST /rascunhos` | Salva rascunho |
| | `GET /rascunhos/usuario` | Lista rascunhos |
| | `DELETE /rascunhos/{draft_id}` | Remove rascunho |

A lista completa e testável está em `/docs` (Swagger).

---

## ☁️ Deploy

O back-end usa um `Procfile` pronto para o Railway:

```
web: uvicorn main:app --host 0.0.0.0 --port $PORT
```

O passo a passo de deploy, banco PostgreSQL e integração com o GitHub está em [`planejamento/DEPLOY_RAILWAY_GITHUB.md`](planejamento/DEPLOY_RAILWAY_GITHUB.md).

---

## 📚 Documentação adicional

Na pasta [`planejamento/`](planejamento):

- [`arquitetura.md`](planejamento/arquitetura.md): visão geral, tecnologias e análise de segurança
- [`BACKEND.md`](planejamento/BACKEND.md) e [`FRONTEND.md`](planejamento/FRONTEND.md)
- [`POSTGRESQL.md`](planejamento/POSTGRESQL.md)
- [`apresentação.md`](planejamento/apresentação.md)

---

## 👤 Autor

Desenvolvido por **Iarley Marques** — [@iarleymarques55-design](https://github.com/iarleymarques55-design)
