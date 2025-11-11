# Chatbot de Marketing com IA

Um assistente de inteligência artificial especializado em marketing digital, construído com React, Express, tRPC e integração com modelos de linguagem avançados.

## 🎯 Características

- **IA Especializada em Marketing**: Expertise em SEO, SEM, social media, email marketing, content marketing, análise de dados e ROI
- **Design Responsivo**: Interface adaptada para desktop, tablet e mobile com sidebar colapsável
- **Paleta Preto e Dourado**: Design elegante e profissional
- **Balões de Pergunta**: 6 perguntas sugeridas para facilitar o uso
- **Histórico de Conversas**: Armazena todas as conversas do usuário
- **Autenticação OAuth**: Integração com Manus para segurança
- **Markdown Support**: Respostas formatadas com suporte a markdown

## 🛠️ Stack Tecnológico

- **Frontend**: React 19, TypeScript, Tailwind CSS 4
- **Backend**: Express 4, tRPC 11, Node.js
- **Database**: MySQL com Drizzle ORM
- **IA**: Integração com LLM via Manus Forge API
- **Autenticação**: OAuth com Manus
- **Build Tool**: Vite

## 📋 Pré-requisitos

- Node.js 18+
- npm ou pnpm
- Conta Manus com credenciais OAuth
- Banco de dados MySQL

## 🚀 Instalação Local

### 1. Clone o repositório

```bash
git clone https://github.com/seu-usuario/chatbot-marketing.git
cd chatbot-marketing
```

### 2. Instale as dependências

```bash
pnpm install
# ou
npm install
```

### 3. Configure as variáveis de ambiente

Crie um arquivo `.env.local` na raiz do projeto:

```env
DATABASE_URL=mysql://usuario:senha@localhost:3306/chatbot_ml
JWT_SECRET=sua-chave-secreta-aqui
VITE_APP_ID=seu-app-id-manus
OAUTH_SERVER_URL=https://api.manus.im
VITE_OAUTH_PORTAL_URL=https://oauth.manus.im
OWNER_OPEN_ID=seu-open-id
OWNER_NAME=Seu Nome
BUILT_IN_FORGE_API_URL=https://api.manus.im
BUILT_IN_FORGE_API_KEY=sua-chave-api
VITE_FRONTEND_FORGE_API_KEY=sua-chave-frontend
VITE_FRONTEND_FORGE_API_URL=https://api.manus.im
VITE_APP_TITLE=Chatbot de Marketing
VITE_APP_LOGO=/logo-chave.png
```

### 4. Configure o banco de dados

```bash
pnpm db:push
```

### 5. Inicie o servidor de desenvolvimento

```bash
pnpm dev
```

O aplicativo estará disponível em `http://localhost:3000`

## 📁 Estrutura do Projeto

```
chatbot_ml/
├── client/                 # Frontend React
│   ├── public/            # Arquivos estáticos
│   │   └── logo-chave.png # Logo do chatbot
│   └── src/
│       ├── pages/         # Páginas (Home, Chat)
│       ├── components/    # Componentes reutilizáveis
│       ├── lib/           # Utilitários (tRPC client)
│       └── App.tsx        # Componente raiz
├── server/                # Backend Express
│   ├── db.ts             # Funções de banco de dados
│   ├── routers.ts        # Procedimentos tRPC
│   └── _core/            # Configuração interna
├── drizzle/              # Schema do banco de dados
│   └── schema.ts         # Definição das tabelas
└── README.md             # Este arquivo
```

## 🔧 Configuração do Banco de Dados

O projeto usa MySQL com Drizzle ORM. As tabelas principais são:

- **users**: Usuários autenticados
- **conversations**: Sessões de chat
- **messages**: Mensagens individuais

## 🚀 Deployment

### Opção 1: Manus Platform (Recomendado)

1. Acesse o painel de gerenciamento do seu projeto
2. Clique em "Publish" no canto superior direito
3. Seu chatbot estará disponível em um domínio `*.manus.space`

### Opção 2: Deploy em Servidor Próprio

#### Requisitos:
- Node.js 18+
- MySQL 5.7+
- Nginx ou Apache (opcional, para proxy reverso)

#### Passos:

1. Clone o repositório no servidor
2. Configure as variáveis de ambiente
3. Instale dependências: `pnpm install`
4. Faça build: `pnpm build`
5. Inicie o servidor: `pnpm start`

#### Com PM2 (recomendado para produção):

```bash
npm install -g pm2
pm2 start "pnpm start" --name "chatbot-marketing"
pm2 save
pm2 startup
```

### Opção 3: Docker

Crie um `Dockerfile`:

```dockerfile
FROM node:18-alpine

WORKDIR /app

COPY package*.json ./
RUN npm install

COPY . .

RUN npm run build

EXPOSE 3000

CMD ["npm", "start"]
```

Build e execute:

```bash
docker build -t chatbot-marketing .
docker run -p 3000:3000 --env-file .env.local chatbot-marketing
```

## 📝 Variáveis de Ambiente Explicadas

| Variável | Descrição |
|----------|-----------|
| `DATABASE_URL` | String de conexão MySQL |
| `JWT_SECRET` | Chave para assinar sessões |
| `VITE_APP_ID` | ID da aplicação no Manus |
| `OAUTH_SERVER_URL` | URL do servidor OAuth |
| `BUILT_IN_FORGE_API_KEY` | Chave para API de IA |
| `VITE_APP_TITLE` | Título do aplicativo |
| `VITE_APP_LOGO` | Caminho do logo |

## 🎨 Personalização

### Alterar Cores

Edite `client/src/index.css`:

```css
:root {
  --primary: #d4a574;        /* Cor dourada */
  --primary-foreground: #1a1a1a; /* Cor preta */
  /* ... outras cores */
}
```

### Alterar Logo

Substitua `client/public/logo-chave.png` por sua imagem e atualize referências em:
- `client/src/pages/Home.tsx`
- `client/src/pages/Chat.tsx`

### Modificar Perguntas Sugeridas

Edite o array `SUGGESTED_QUESTIONS` em `client/src/pages/Chat.tsx`

## 🔐 Segurança

- Todas as chaves de API são armazenadas em variáveis de ambiente
- Autenticação OAuth obrigatória
- Senhas não são armazenadas (OAuth)
- Dados criptografados em trânsito (HTTPS)

## 📊 Monitoramento

Para monitorar o uso do seu chatbot:

1. Acesse o Dashboard no painel de gerenciamento
2. Visualize métricas de uso (UV/PV)
3. Consulte o banco de dados via interface de gerenciamento

## 🐛 Troubleshooting

### Erro: "Port 3000 is busy"

```bash
# Encontre o processo usando a porta
lsof -i :3000

# Mate o processo
kill -9 <PID>
```

### Erro: "Database connection failed"

Verifique:
- MySQL está rodando
- `DATABASE_URL` está correto
- Credenciais do banco estão corretas

### Chat não responde

Verifique:
- `BUILT_IN_FORGE_API_KEY` está configurada
- Conexão com internet está ativa
- Logs do servidor para erros

## 📚 Documentação Adicional

- [Documentação Manus](https://docs.manus.im)
- [Documentação tRPC](https://trpc.io)
- [Documentação React](https://react.dev)
- [Documentação Tailwind CSS](https://tailwindcss.com)

## 📄 Licença

Este projeto está sob a licença MIT. Veja `LICENSE` para detalhes.

## 🤝 Contribuindo

Contribuições são bem-vindas! Por favor:

1. Faça um fork do projeto
2. Crie uma branch para sua feature (`git checkout -b feature/AmazingFeature`)
3. Commit suas mudanças (`git commit -m 'Add some AmazingFeature'`)
4. Push para a branch (`git push origin feature/AmazingFeature`)
5. Abra um Pull Request

## 📞 Suporte

Para suporte, abra uma issue no GitHub ou entre em contato através do Manus.

## 🙏 Agradecimentos

- Manus AI por fornecer a infraestrutura
- Comunidade React e Node.js
- Todos os contribuidores
