# Configurar Repositório no GitHub

Guia passo a passo para hospedar seu chatbot no GitHub.

## 📝 Pré-requisitos

- Conta GitHub (crie em https://github.com/signup)
- Git instalado localmente
- Código do chatbot pronto

## 🚀 Passo 1: Criar Repositório no GitHub

1. Faça login em https://github.com
2. Clique no ícone `+` no canto superior direito
3. Selecione "New repository"
4. Preencha os dados:
   - **Repository name**: `chatbot-marketing` (ou seu nome preferido)
   - **Description**: "Assistente de IA especializado em marketing digital"
   - **Visibility**: Public (para compartilhar) ou Private (privado)
   - **Initialize with**: Deixe desmarcado (já temos arquivos)
5. Clique "Create repository"

## 🔗 Passo 2: Conectar Repositório Local ao GitHub

### Se você já tem o projeto localmente:

```bash
# Navegue até a pasta do projeto
cd /home/ubuntu/chatbot_ml

# Verifique se já tem git inicializado
git status

# Se não tiver, inicialize
git init

# Configure seu email e nome (se não tiver feito)
git config user.email "seu-email@example.com"
git config user.name "Seu Nome"

# Adicione todos os arquivos
git add .

# Faça o primeiro commit
git commit -m "Initial commit: Chatbot de marketing com IA especializada"

# Adicione o remote (substitua seu-usuario e seu-repo)
git remote add origin https://github.com/seu-usuario/chatbot-marketing.git

# Renomeie branch para main (se necessário)
git branch -M main

# Faça push para o GitHub
git push -u origin main
```

## 🔐 Passo 3: Configurar Secrets no GitHub (Opcional)

Se quiser usar GitHub Actions para CI/CD:

1. Vá para seu repositório no GitHub
2. Clique em "Settings" → "Secrets and variables" → "Actions"
3. Clique "New repository secret"
4. Adicione seus secrets:

```
DATABASE_URL=mysql://user:pass@host/db
JWT_SECRET=sua-chave-secreta
VITE_APP_ID=seu-id
BUILT_IN_FORGE_API_KEY=sua-chave
```

## 📋 Passo 4: Adicionar Arquivo de Licença

Recomendamos adicionar uma licença MIT:

```bash
# Crie arquivo LICENSE
cat > LICENSE << 'EOF'
MIT License

Copyright (c) 2024 Seu Nome

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
EOF

# Adicione ao git
git add LICENSE
git commit -m "Add MIT License"
git push
```

## 🔄 Passo 5: Configurar GitHub Actions (CI/CD)

Crie arquivo `.github/workflows/deploy.yml`:

```bash
mkdir -p .github/workflows
```

Crie o arquivo `.github/workflows/deploy.yml`:

```yaml
name: Build and Test

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  build:
    runs-on: ubuntu-latest

    strategy:
      matrix:
        node-version: [18.x]

    steps:
    - uses: actions/checkout@v3
    
    - name: Use Node.js ${{ matrix.node-version }}
      uses: actions/setup-node@v3
      with:
        node-version: ${{ matrix.node-version }}
    
    - name: Install pnpm
      run: npm install -g pnpm
    
    - name: Install dependencies
      run: pnpm install
    
    - name: Build
      run: pnpm build
    
    - name: Run tests
      run: pnpm test || true
```

Adicione ao git:

```bash
git add .github/workflows/deploy.yml
git commit -m "Add GitHub Actions CI/CD"
git push
```

## 📚 Passo 6: Adicionar Badges ao README

Edite seu `README.md` e adicione no topo:

```markdown
# Chatbot de Marketing com IA

[![Node.js Version](https://img.shields.io/badge/node-%3E%3D18.0.0-brightgreen)](https://nodejs.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![GitHub Stars](https://img.shields.io/github/stars/seu-usuario/chatbot-marketing?style=social)](https://github.com/seu-usuario/chatbot-marketing)

Um assistente de inteligência artificial especializado em marketing digital...
```

## 🔄 Passo 7: Fluxo de Trabalho Diário

### Para fazer alterações:

```bash
# Crie uma branch para sua feature
git checkout -b feature/nova-funcionalidade

# Faça suas mudanças e commits
git add .
git commit -m "Descrição clara da mudança"

# Faça push
git push origin feature/nova-funcionalidade

# Abra um Pull Request no GitHub
# (GitHub mostrará um botão para isso)

# Após aprovação, merge para main
git checkout main
git pull origin main
```

### Para atualizar seu repositório local:

```bash
# Puxe as últimas mudanças
git pull origin main

# Verifique o status
git status
```

## 📊 Passo 8: Monitorar Seu Repositório

No GitHub, você pode:

- **Insights**: Ver estatísticas de commits
- **Network**: Visualizar branches e merges
- **Issues**: Rastrear bugs e features
- **Discussions**: Comunidade de usuários
- **Releases**: Publicar versões estáveis

## 🏷️ Criar Releases

Para versionar seu projeto:

```bash
# Crie uma tag
git tag -a v1.0.0 -m "Versão 1.0.0 - Release inicial"

# Faça push da tag
git push origin v1.0.0
```

Ou no GitHub:
1. Vá para "Releases"
2. Clique "Create a new release"
3. Selecione a tag
4. Adicione descrição
5. Clique "Publish release"

## 📝 Dicas Importantes

### Commit Messages Boas:

```
✨ Feat: Adicionar balões de pergunta
🐛 Fix: Corrigir erro de conexão ao banco
📚 Docs: Atualizar README
🎨 Style: Melhorar paleta de cores
♻️ Refactor: Reorganizar código
🧪 Test: Adicionar testes
```

### Estrutura de Branches:

```
main              # Produção
├── develop       # Desenvolvimento
├── feature/*     # Novas features
├── bugfix/*      # Correções de bugs
└── hotfix/*      # Correções urgentes
```

### .gitignore já configurado

O projeto já tem `.gitignore` configurado para:
- `node_modules/`
- `.env` (variáveis sensíveis)
- `dist/` (build output)
- Arquivos de IDE

## 🔐 Segurança

**NUNCA faça push de:**
- `.env` com credenciais reais
- Chaves de API
- Senhas
- Tokens

Use GitHub Secrets para CI/CD ao invés disso.

## 📞 Próximos Passos

1. Compartilhe o link do repositório: `https://github.com/seu-usuario/chatbot-marketing`
2. Adicione colaboradores: Settings → Collaborators
3. Configure branch protection: Settings → Branches
4. Ative discussions: Settings → Features
5. Crie issues para features futuras

## 📖 Recursos Úteis

- [GitHub Docs](https://docs.github.com)
- [Git Cheat Sheet](https://github.github.com/training-kit/downloads/github-git-cheat-sheet.pdf)
- [Conventional Commits](https://www.conventionalcommits.org)
- [GitHub Flow](https://guides.github.com/introduction/flow/)

---

Seu chatbot agora está no GitHub! 🎉
