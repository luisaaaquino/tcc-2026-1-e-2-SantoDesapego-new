# Santo Desapego - Plataforma de Comércio Local

> **Trabalho de Conclusão de Curso** | Bacharelado em Sistemas de Informação - SENAC

## 📌 Sobre o Projeto
O **Santo Desapego** é um Sistema de Intermediação voltado para a economia compartilhada e o comércio local. O projeto visa facilitar a compra e venda de itens entre usuários da mesma comunidade ou região, promovendo o consumo consciente e a circulação de bens parados.

🌐 **Site no ar:** [santosdesapego.com.br](https://santosdesapego.com.br)

## 🎨 Design e Wireframes (Figma)
O protótipo e os fluxos de usuário podem ser visualizados diretamente no Figma através do link abaixo:
👉 [Projeto Santo Desapego no Figma](https://www.figma.com/design/dCPBASNwCdMsIpBvmW22EU/TCC---Grupo-11?node-id=13-1633&p=f&t=rXVQKNNMwDPULb80-0)

## 🎯 Objetivos
- Facilitar a conexão entre compradores e vendedores locais.
- Incentivar a economia circular e sustentável.
- Oferecer uma plataforma segura e intuitiva para intermediação de produtos.

## 💻 Tecnologias Utilizadas
- **Frontend:** React 19 + Vite, React Router, Leaflet (mapas), Google OAuth
- **Backend:** Node.js + Express 5
- **Banco de Dados:** PostgreSQL
- **Autenticação:** JWT, bcrypt, Google Auth Library
- **Pagamentos:** Mercado Pago
- **Inteligência Artificial:** Gemini (API compatível com OpenAI) no assistente de anúncio e na Central de Ajuda
- **Acessibilidade:** VLibras
- **Testes:** Jest (API), Vitest + Testing Library (frontend), Playwright + axe-core (ponta a ponta)
- **Versionamento:** Git & GitHub

## 👥 Integrantes do Grupo
- **Luisa Vitoria Aquino Nascimento**
- **Maria Erica Joana da Conceição Cruz**
- **Paulo Henrique Alves Santana**

**Orientador:** Prof. Jose Martinele Alves Silva

## 📁 Estrutura do Repositório
- `/santo-desapego`: Frontend da aplicação (React + Vite).
- `/santo-desapego-api`: Backend/API da aplicação (Node.js + Express + PostgreSQL).
- `/e2e`: Testes ponta a ponta (Playwright), que usam o sistema no navegador como uma pessoa usaria.
- `/docs`: Diagramas, arquitetura, casos de uso, modelagem de banco, cronogramas, entregas acadêmicas e gráficos gerais dos testes.

## 🚀 Como executar o projeto

### Pré-requisitos
- Node.js
- PostgreSQL

### Backend (`santo-desapego-api`)
```bash
cd santo-desapego-api
npm install
```
Crie um arquivo `.env` na raiz de `santo-desapego-api` com as variáveis abaixo. Nenhuma chave, senha ou ID fica fixo no código (RNF16): tudo vem deste arquivo, que não vai para o Git.
```
# ── Banco de dados (PostgreSQL) ──
DB_USER=
DB_HOST=localhost
DB_NAME=
DB_PASSWORD=
DB_PORT=5432

# ── Servidor ──
PORT=8080                       # padrão: 8080
NODE_ENV=                       # "production" na VPS
JWT_SECRET=                     # texto longo e aleatório (assina o login)
FRONTEND_URL=http://localhost:5173   # endereço do site (links de e-mail e retorno do pagamento)
API_URL=                        # endereço público HTTPS da API (aviso automático do Mercado Pago)
                                # se vazio, usa o domínio do MP_REDIRECT_URI

# ── Login com Google ──
GOOGLE_CLIENT_ID=               # mesmo valor do VITE_GOOGLE_CLIENT_ID do front

# ── Mercado Pago ──
MP_ACCESS_TOKEN=                # token da conta da plataforma
MP_CLIENT_ID=                   # app do Mercado Pago (conexão da conta do vendedor)
MP_CLIENT_SECRET=
MP_REDIRECT_URI=                # ex.: https://api.seudominio.com.br/api/mp/callback
MP_MARKETPLACE_FEE_PERCENT=5    # taxa da plataforma em %

# ── E-mail (código de verificação, recuperação de senha, notificações) ──
EMAIL_HOST=                     # servidor SMTP
EMAIL_PORT=465                  # padrão: 465
EMAIL_USER=                     # sem ele, em desenvolvimento o código aparece no terminal
EMAIL_APP_PASSWORD=

# ── IA (assistente de anúncio e Central de Ajuda) ──
LLM_API_KEY=                    # chave da API do modelo (aceita também OPENAI_API_KEY)
LLM_BASE_URL=                   # padrão: API do Gemini compatível com OpenAI
LLM_MODELO=                     # padrão: gemini-3.5-flash-lite
LLM_MODELO_AVALIADOR=           # padrão: o mesmo do LLM_MODELO
LLM_MODELO_EMBEDDING=           # padrão: gemini-embedding-001
LLM_TIMEOUT_MS=30000            # tempo máximo de cada chamada
LLM_MIN_INTERVALO_S=4           # intervalo mínimo entre chamadas

# ── Limites do agente de anúncio ──
AGENTE_MAX_PASSOS=12
AGENTE_MAX_TOKENS=60000
AGENTE_MAX_CUSTO_USD=0.02
AGENTE_MAX_TEMPO_MS=120000
SANTO_SUSPENSO=                 # 1 desliga as rotas de IA sem mexer no código
```
Crie o banco de dados usando o script `schema.sql` (ou, num banco que já existe, rode os arquivos de `migrations/` em ordem) e inicie o servidor:
```bash
npm run dev
```

### Painel administrativo
Não existe cadastro de administrador pela interface (por segurança). Para promover uma conta já existente:
```sql
UPDATE usuarios SET papel = 'administrador' WHERE email = 'seu-email@exemplo.com';
```
Após o login, um link "Painel administrativo" aparece na sidebar do Perfil, ou acesse `/admin` diretamente.

### Frontend (`santo-desapego`)
Crie um arquivo `.env.local` na raiz de `santo-desapego` (também fica fora do Git). As variáveis do Vite entram no momento do `npm run build`, então na VPS elas precisam existir antes do build:
```
VITE_API_URL=                   # endereço da API; se vazio, usa http://<mesmo host>:8080
VITE_GOOGLE_CLIENT_ID=          # Client ID do Google; se vazio, o botão "Entrar com Google" não aparece
```
```bash
cd santo-desapego
npm install
npm run dev
```

## 🧪 Testes
O projeto tem testes automatizados em três camadas. Cada caso de teste é ligado ao requisito ou à regra de negócio que verifica (RF, RNF e RN), formando a matriz de rastreabilidade.

### API (`santo-desapego-api`) — Jest
Não acessam o banco real nem o Mercado Pago (são substituídos por mocks).
```bash
cd santo-desapego-api
npm test                  # roda os testes
npm run test:relatorio    # roda com cobertura e gera o relatório em tests/relatorio
npm run graficos          # gera os gráficos a partir do relatório (requer Python)
```

### Frontend (`santo-desapego`) — Vitest + Testing Library
```bash
cd santo-desapego
npm test
npm run test:relatorio
npm run graficos
```

### Ponta a ponta (`e2e`) — Playwright
Sobem a API e o site sozinhos, num banco próprio (`santo_desapego_e2e`) recriado do zero a cada execução. Usam o usuário e a senha do PostgreSQL do `.env` da API, mas nunca o banco de desenvolvimento. E-mail, Mercado Pago e IA ficam desligados durante os testes.
```bash
cd e2e
npm install
npx playwright install chromium   # só na primeira vez
npm test
npm run relatorio-html            # abre o relatório no navegador
npm run graficos
```

### Gráficos gerais
Depois de gerar os gráficos das três camadas, na raiz do repositório:
```bash
python santo-desapego-api/tests/graficos_geral.py
```
Os gráficos que juntam as três camadas (resumo, requisitos por tipo de teste, matriz de rastreabilidade e cobertura) são salvos em `docs/graficos-testes-geral`.

---
© 2026 - Bacharelado em Sistemas de Informação - Centro Universitário Senac