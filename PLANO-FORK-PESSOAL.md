# Plano: Fork Pessoal Apura com Sincronização Automática

**Data:** 2026-12-03  
**Repositório pessoal:** leonardomcouto/apura-calc  
**Repositório original:** plsleite/apura  
**Domínio:** Cloudflare Pages (atribuído automaticamente)  
**Cor personalizada:** #E2F2D8 (verde-claro)  
**Sincronização:** Webhook automático (GitHub Actions)

---

## 1. Fase 1: Criar e Configurar o Fork

### 1.1 Criar repositório pessoal (você faz no GitHub)

1. Acesse: https://github.com/new
2. **Repository name:** `apura-calc`
3. **Owner:** seu usuário (leonardomcouto)
4. **Visibility:** Public ou Private (a escolher)
5. **Initialize this repository with:** desmarque tudo
6. Clique "Create repository"

### 1.2 Clonar o repositório original

```bash
git clone https://github.com/plsleite/apura.git apura-calc-work
cd apura-calc-work
```

### 1.3 Adicionar seu repositório como origin e push inicial

```bash
git remote remove origin
git remote add origin https://github.com/leonardomcouto/apura-calc.git
git remote add upstream https://github.com/plsleite/apura.git
git branch -M main
git push -u origin main
```

**Verificação:** seu repositório agora tem todos os commits de plsleite/apura

---

## 2. Fase 2: Customizar Identidade Visual

### 2.1 Alterar cor primária para #E2F2D8

**Arquivo:** `src/ui/estilos.css`

Encontre a seção de cores (`:root`) e adicione/mude:

```css
:root {
  --cor-primaria: #E2F2D8;      /* novo verde-claro */
  --cor-primaria-escuro: #B8D5A0; /* versão escura */
  --destaque-do-lote: #E2F2D8;  /* mesmo verde */
  
  /* resto das cores mantém */
}

@media (prefers-color-scheme: dark) {
  :root:not([data-theme="light"]) {
    --cor-primaria: #7BA857;      /* mais saturado no tema escuro */
    --cor-primaria-escuro: #5A8738;
    --destaque-do-lote: #4A6B28;
  }
}
```

**Verificação:** `npm run dev` e confirma cor na tela

### 2.2 Atualizar cores no relatório/PDF

**Arquivo:** `src/relatorio/relatorio.css`

```css
.demonstrativo {
  --cor-fundo-titulo: #E2F2D8;      /* novo verde */
  --cor-linha-tabela: #F7FBF4;      /* branco + toque do verde */
  --cor-bordas: #D4E5C8;            /* versão ligeiramente mais escura */
}

@media print {
  .demonstrativo {
    --cor-fundo-titulo: #E2F2D8;    /* mantém no impresso */
    --cor-linha-tabela: white;
    --cor-bordas: #E2F2D8;
  }
}
```

**Verificação:** `npm run dev`, abre relatório, imprime como PDF

### 2.3 Logo DPE-MS (mantém como está)

Logo já está em `public/logos/` — sem mudança necessária.

---

## 3. Fase 3: Configurar Cloudflare Pages

### 3.1 Conectar repositório ao Cloudflare Pages

1. Acesse: https://dash.cloudflare.com/
2. Vá para "Pages"
3. Clique "Create a project" → "Connect to Git"
4. Autorize GitHub e selecione `leonardomcouto/apura-calc`
5. **Build settings:**
   - Framework preset: None
   - Build command: `npm run build`
   - Build output directory: `dist`
6. **Environment variables:** (deixe em branco por enquanto)
7. Clique "Save and Deploy"

**Resultado:** Cloudflare atribui domínio tipo `apura-calc-123abc.pages.dev`

### 3.2 Configurar cabeçalhos de segurança

**Arquivo:** `public/_headers` (já existe)

Verifique que tem:
```
/*
  X-Content-Type-Options: nosniff
  X-Frame-Options: SAMEORIGIN
  Content-Security-Policy: default-src 'self'; style-src 'self' 'unsafe-inline'; script-src 'self'
  Permissions-Policy: geolocation=(), microphone=(), camera=()
```

---

## 4. Fase 4: Configurar Sincronização Automática

### 4.1 Criar GitHub Action para sincronizar com upstream

**Arquivo:** `.github/workflows/sincronizar-upstream.yml` (novo)

```yaml
name: Sincronizar com upstream (plsleite/apura)

on:
  schedule:
    # Toda segunda-feira às 10h (Brasília)
    - cron: '0 13 * * 1'
  workflow_dispatch:  # permitir trigger manual

jobs:
  sync:
    runs-on: ubuntu-latest
    permissions:
      contents: write
    steps:
      - name: Checkout
        uses: actions/checkout@v4
        with:
          fetch-depth: 0
          token: ${{ secrets.GITHUB_TOKEN }}

      - name: Configure Git
        run: |
          git config --global user.name "GitHub Actions"
          git config --global user.email "noreply@github.com"

      - name: Add upstream
        run: git remote add upstream https://github.com/plsleite/apura.git

      - name: Fetch upstream
        run: git fetch upstream main

      - name: Merge upstream
        run: |
          git merge upstream/main --no-edit || (
            echo "Conflito ao sincronizar. Revisar manualmente."
            exit 1
          )

      - name: Push
        run: git push origin main
        if: success()

      - name: Notify on conflict
        if: failure()
        uses: actions/github-script@v7
        with:
          script: |
            github.rest.issues.createComment({
              issue_number: context.issue.number,
              owner: context.repo.owner,
              repo: context.repo.repo,
              body: '⚠️ Conflito ao sincronizar com upstream. Favor revisar manualmente.'
            })
```

### 4.2 Executar sincronização manual

Primeira sincronização (manual):

```bash
git remote add upstream https://github.com/plsleite/apura.git
git fetch upstream main
git merge upstream/main --no-edit
git push origin main
```

**Verificação:** seu repositório recebe commits novos de plsleite/apura

---

## 5. Fase 5: Manutenção do Fork

### 5.1 Fluxo de trabalho

**Para fazer mudanças pessoais:**
1. Cria branch: `git checkout -b feature/sua-mudanca`
2. Implementa (pode fazer commit e push)
3. Cloudflare Pages publica automaticamente de branches também

**Para receber atualizações do original:**
1. GitHub Action roda toda segunda (cron schedule)
2. Se tiver conflito, você recebe aviso e resolve manualmente
3. Novo merge é feito em main
4. Cloudflare Pages republica automaticamente

### 5.2 Resolver conflitos

Se houver conflito:

```bash
git fetch upstream main
git merge upstream/main
# Edita os arquivos com conflito
git add .
git commit -m "Merge: sincronizar com plsleite/apura"
git push origin main
```

---

## 6. Checklist de Implementação

- [ ] **Repositório:** Criar `leonardomcouto/apura-calc` no GitHub
- [ ] **Clone:** `git clone` plsleite/apura e push para seu repositório
- [ ] **Remotes:** Configurar `origin` (seu) e `upstream` (original)
- [ ] **Cores:** Mudar #E2F2D8 em `estilos.css` e `relatorio.css`
- [ ] **Build local:** `npm install && npm run verificar` passa
- [ ] **Cloudflare:** Conectar repositório e receber domínio
- [ ] **GitHub Action:** Criar `sincronizar-upstream.yml`
- [ ] **Teste sincronização:** Executar manual ou aguardar próxima segunda
- [ ] **Verificar deploy:** Abrir seu domínio no navegador

---

## 7. Próximas Etapas

**Depois que o fork estiver rodando:**
1. Continuar com Fase 8b (relatório para cálculo livre) **neste fork**
2. Ou integrar com o repositório original quando pronto
3. Manter sincronizado automaticamente toda segunda-feira

**Se tiver mudanças que quer compartilhar com o original:**
- Faça PR de seu fork para plsleite/apura
- O responsável revisa e integra se apropriado

---

## 8. Referências

- Cloudflare Pages: https://developers.cloudflare.com/pages/
- GitHub Actions: https://docs.github.com/en/actions
- Sincronização de forks: https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/syncing-a-fork
