# 🚀 Portfólio Online — Bruno Martins
## Como publicar gratuitamente no GitHub Pages

### Passo 1 — Crie um repositório no GitHub
1. Acesse **github.com** e clique em **"New repository"**
2. Nome do repositório: `portfolio` (ou `brunocamposmartins5-max.github.io`)
3. Marque como **Public**
4. Clique em **"Create repository"**

### Passo 2 — Suba os arquivos
Abra o terminal na pasta `portfolio-bruno` e rode:
```bash
git init
git add .
git commit -m "feat: portfólio profissional inicial"
git branch -M main
git remote add origin https://github.com/brunocamposmartins5-max/portfolio.git
git push -u origin main
```

### Passo 3 — Ative o GitHub Pages
1. No repositório, clique em **Settings** (engrenagem)
2. No menu lateral, clique em **Pages**
3. Em "Source", selecione **main branch** e pasta **/ (root)**
4. Clique em **Save**
5. Aguarde ~2 minutos

### ✅ Seu portfólio estará online em:
`https://brunocamposmartins5-max.github.io/portfolio`

---
> 💡 Sempre que atualizar o código e der `git push`, o site atualiza automaticamente!
