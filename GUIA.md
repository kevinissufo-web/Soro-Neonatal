# 📱 Soro de Manutenção Neonatal — Guia de Instalação e Deploy

## O que está nesta pasta

```
soro-neonatal/
├── index.html       ← A aplicação completa
├── manifest.json    ← Configuração da PWA (nome, ícone, cores)
├── sw.js            ← Service Worker (permite funcionar offline)
├── icon-192.png     ← Ícone para Android / Chrome
├── icon-512.png     ← Ícone grande para splash screen
└── GUIA.md          ← Este ficheiro
```

---

## ✅ OPÇÃO 1 — Usar localmente no PC / Laptop

1. Guarda a pasta `soro-neonatal` no computador
2. Abre o ficheiro `index.html` diretamente no browser (Chrome, Edge, Firefox)
3. A app funciona imediatamente — sem internet necessária após abertura

> ⚠️ Para instalar como PWA no PC precisa de servidor (ver Opção 3).
> Para uso local simples, abrir o `index.html` diretamente é suficiente.

---

## 📱 OPÇÃO 2 — Hospedar online GRÁTIS (Netlify Drop)

**Mais fácil. Funciona em telemóvel, tablet, e partilha com colegas via link.**

### Passo a passo:

1. Vai a **https://app.netlify.com/drop** (sem precisar de criar conta)
2. Arrasta a pasta `soro-neonatal` inteira para a zona cinzenta da página
3. Aguarda ~10 segundos
4. Recebes um link tipo: `https://amazing-fox-abc123.netlify.app`
5. **Partilha este link** com colegas via WhatsApp, email, etc.

### Para ter um link permanente (opcional):
- Cria conta gratuita em netlify.com
- O link não muda, mesmo que re-faças o deploy

---

## 📱 OPÇÃO 3 — Instalar como App no Telemóvel (Android)

Após hospedar no Netlify (Opção 2):

1. Abre o link no **Chrome para Android**
2. Aparece automaticamente um banner em baixo: **"Instalar como App"**
3. Toca em **Instalar**
4. A app aparece no ecrã inicial como qualquer outra app
5. **Funciona offline** — sem internet!

---

## 🍎 OPÇÃO 4 — Instalar no iPhone / iPad (iOS Safari)

1. Abre o link no **Safari** (tem de ser Safari, não Chrome)
2. Toca no botão de **Partilhar** (ícone ⬆️ no fundo do ecrã)
3. Seleciona **"Adicionar ao Ecrã Principal"**
4. Confirma o nome e toca em **Adicionar**
5. A app aparece no ecrã inicial com ícone próprio

> Nota: No iOS, o modo offline é mais limitado que no Android, mas a app funciona
> normalmente com ligação à internet (incluindo dados móveis).

---

## 🔗 OPÇÃO 5 — GitHub Pages (para quem sabe usar Git)

```bash
# 1. Cria repositório no github.com (ex: soro-neonatal)
# 2. Faz upload dos ficheiros
git init
git add .
git commit -m "Soro neonatal PWA"
git remote add origin https://github.com/SEU_USER/soro-neonatal.git
git push -u origin main

# 3. Em Settings → Pages → Source: "main branch"
# Link: https://SEU_USER.github.io/soro-neonatal
```

---

## 📤 Partilhar com Colegas

Após hospedar online, podes partilhar:
- **Link direto** via WhatsApp / Telegram / Email
- Cada colega pode **instalar como app** no próprio telemóvel
- A app **não necessita de login** nem de conta

---

## 🔄 Atualizar a App

Se precisares de atualizar a ferramenta:
1. Substitui o ficheiro `index.html` pelo novo
2. No Netlify: arrasta novamente a pasta para netlify.com/drop
3. O link mantém-se igual — colegas recebem a atualização automaticamente

---

## ⚠️ Aviso clínico

Esta ferramenta é um **auxiliar de cálculo**. Os resultados devem ser sempre
verificados e ajustados conforme o protocolo institucional, ionograma,
balanço hídrico e estado clínico do recém-nascido.

---
*Gerado em 2026 · Versão 2.0 com suporte a alimentação enteral*
