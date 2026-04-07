# 📱 Calculadora de Precificação — APK Android

## Arquivos do pacote

```
precificacao-pwa/
├── index.html       ← App principal
├── manifest.json    ← Configurações do PWA
├── sw.js            ← Service Worker (modo offline)
├── icons/           ← Ícones do app (8 tamanhos)
│   ├── icon-72x72.png
│   ├── icon-96x96.png
│   ├── icon-128x128.png
│   ├── icon-144x144.png
│   ├── icon-152x152.png
│   ├── icon-192x192.png
│   ├── icon-384x384.png
│   └── icon-512x512.png
└── README.md        ← Este arquivo
```

---

## 🚀 Passo a passo para gerar o APK

### ETAPA 1 — Hospedar os arquivos (grátis, ~3 minutos)

Você precisa de uma URL pública com HTTPS. Use o **GitHub Pages** (gratuito):

1. Acesse **github.com** e crie uma conta (se não tiver)
2. Clique em **"New repository"**
3. Nome: `calculadora-precificacao` | Marque **"Public"** | Clique em **"Create"**
4. Na página do repositório, clique em **"uploading an existing file"**
5. Arraste **todos os arquivos** desta pasta (index.html, manifest.json, sw.js, e a pasta icons/)
6. Clique em **"Commit changes"**
7. Vá em **Settings → Pages → Source: "main" branch → Save**
8. Aguarde ~1 minuto. Sua URL será:
   `https://SEU_USUARIO.github.io/calculadora-precificacao/`

> ⚠️ Teste a URL no celular antes de continuar. O app deve abrir normalmente.

---

### ETAPA 2 — Gerar o APK no PWABuilder (~2 minutos)

1. Acesse **pwabuilder.com**
2. Cole a URL do seu GitHub Pages no campo de busca
3. Clique em **"Start"** — o site vai analisar seu PWA
4. Quando mostrar a pontuação (deve ser alta ✅), clique em **"Package For Stores"**
5. Escolha **Android**
6. Clique em **"Download Package"**
7. Você vai baixar um arquivo `.zip` contendo o **APK**

---

### ETAPA 3 — Instalar o APK no Android

1. Transfira o arquivo APK para o seu celular (WhatsApp, cabo USB, Google Drive, etc.)
2. No Android, vá em **Configurações → Segurança → Fontes desconhecidas** e ative
3. Abra o arquivo APK no celular
4. Clique em **"Instalar"**
5. Pronto! O app aparece na sua tela com o ícone 🧮

---

## ✅ Funcionalidades do app

- 🧮 Calculadora de margem em tempo real
- ➕ Botão para adicionar produtos à tabela
- 📋 Tabela com todos os produtos e totais
- 💾 Salvamento automático (funciona offline)
- ⬇️ Exportar/importar backup em JSON
- 🌙 Modo escuro automático (segue o sistema)
- 📲 Funciona 100% offline após instalação

---

## 💡 Alternativa ainda mais rápida

Se não quiser usar o GitHub, use o **Netlify Drop**:
1. Acesse **app.netlify.com/drop**
2. Arraste a pasta `precificacao-pwa/` inteira para a página
3. Em segundos você tem uma URL HTTPS pública
4. Use essa URL no PWABuilder

---

*Gerado com Claude • Anthropic*
