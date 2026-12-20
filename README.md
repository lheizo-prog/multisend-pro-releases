# MultiSend Pro — WhatsApp Web, Google Chat & SMS

![Versão](https://img.shields.io/badge/vers%C3%A3o-v1.6.1-1a73e8)
![Chrome](https://img.shields.io/badge/Chrome-102%2B%20(MV3)-1e8e3e)
![Plataformas](https://img.shields.io/badge/OS-Windows%20%7C%20macOS%20%7C%20Linux-555)

Repositório oficial de **releases e atualizações** da extensão Chrome **MultiSend Pro** — disparo de mensagens personalizadas em massa direto do **Google Sheets** para **WhatsApp Web**, **Google Chat** e **SMS (Google Mensagens)**.

> ⚠️ **Acesso:** é necessário possuir usuário e senha ativos para utilizar a extensão.

---

## ⬇️ Download da última versão

- **Pacote Universal (recomendado — Windows, macOS e Linux):**  
  [Baixar `MultiSend-Pro-Latest.zip`](https://github.com/lheizo-prog/multisend-pro-releases/releases/latest/download/MultiSend-Pro-Latest.zip)
- **Todas as versões e instaladores opcionais (`.exe` / `.zip`):**  
  [Ver Releases](https://github.com/lheizo-prog/multisend-pro-releases/releases/latest)

---

## ✨ Principais recursos

- **3 canais integrados:** WhatsApp Web, Google Chat (prioriza `chat.google.com`) e SMS via Google Mensagens.
- **Captura rápida no Google Sheets (`Alt+C`):** parser compatível com células multilinhas, detecção automática de cabeçalhos e limpeza de e-mails (`mailto:`, `Nome <email>`, caracteres invisíveis).
- **Higiene de base automática:** validação de DDD brasileiro, remoção de duplicados e cache de números sem WhatsApp.
- **Proteção Anti-Ban (WhatsApp Web):** delay aleatório (`45s–180s`), macro-pausas (`15–30 min` a cada `8–12` envios), simulação de digitação e trava de janela comercial (com disjuntor opcional).
- **Personalização e Spintax:** suporte a `{opção 1|opção 2}` e variáveis dinâmicas (`{NOME}`, `{PRIMEIRO_NOME}`, `{APP}`, `{PRODUTO}`, `{DIVIDA_TOTAL}`, `{DIAS_ATRASO}`, `{LINK}`, `{TELEFONE}`, `{FINAL_TEL}`, `{CORREO}`, `{ATENDENTE}`, `{LINK_ATENDIMENTO}`, `{SAUDACAO}`).
- **Personalização visual:** 4 temas (padrão, claro, escuro e rosa) sincronizados entre o popup e o painel flutuante.
- **Atualização sem perder dados:** login, modelos de mensagem, colunas e tema são preservados.

---

## 🛠️ Como instalar

### Opção 1 — Pacote Universal (Windows, macOS e Linux)
1. Baixe [`MultiSend-Pro-Latest.zip`](https://github.com/lheizo-prog/multisend-pro-releases/releases/latest/download/MultiSend-Pro-Latest.zip).
2. Extraia o conteúdo em uma **pasta fixa** do computador (ex.: `Documentos\MultiSend-Pro`). **Não apague essa pasta depois.**
3. Abra o Google Chrome (versão **102+**) e acesse `chrome://extensions/`.
4. Ative o **Modo do desenvolvedor** (canto superior direito).
5. Clique em **Carregar sem compactação** e selecione a pasta extraída (onde está o arquivo `manifest.json`).
6. Fixe o ícone da extensão na barra do Chrome e faça login.

### Opção 2 — Instalador Windows (quando disponível na Release)
- Execute `Instalador-MultiSend-Pro-v1.6.1.exe`, mantenha a pasta recomendada (`AppData\Local\MultiSend-Pro`) e a opção de criar o atalho **Atualizar MultiSend Pro** na Área de Trabalho.
- Depois, carregue essa pasta em `chrome://extensions/` (**Modo do desenvolvedor** → **Carregar sem compactação**).

> 📖 **Guia completo de uso:** após instalar, clique em **Guia de Uso** no popup ou no painel flutuante da planilha (ou abra o arquivo `guia.html` dentro da pasta da extensão).

---

## 🔄 Como atualizar

Quando aparecer o banner **Nova versão disponível!** na extensão:

- **Windows (com atalho — 2 cliques):**
  1. Dê dois cliques no atalho **Atualizar MultiSend Pro** na Área de Trabalho (ou em `ATUALIZAR-MULTISEND.bat`).
  2. Clique em **Recarregar** no popup ou no painel da extensão e aperte `F5` na planilha.

- **Manual (macOS, Linux ou sem atalho):**
  1. Clique em **Baixar** no aviso (ou baixe [`MultiSend-Pro-Latest.zip`](https://github.com/lheizo-prog/multisend-pro-releases/releases/latest/download/MultiSend-Pro-Latest.zip)).
  2. Extraia por cima da pasta onde a extensão já está instalada, substituindo os arquivos.
  3. Clique em **Recarregar** no popup ou no painel da extensão e aperte `F5` na planilha.

---

## 📊 Mapeamento padrão da planilha (`WHATS - SMS`)

As colunas são detectadas automaticamente pelo cabeçalho ou podem ser ajustadas em **Editar** no painel:

| Coluna | Índice | Campo |
| :---: | :---: | :--- |
| B | `2` | Celular / Telefone |
| C | `3` | Nome |
| D | `4` | App |
| E | `5` | Correo (e-mail para Google Chat) |
| F | `6` | Produto (`{PRODUTO}`) |
| G | `7` | Dívida Total (`{DIVIDA_TOTAL}`) |
| I | `9` | Dias de Atraso (`{DIAS_ATRASO}`) |
| L | `12` | Link (`{LINK}`) |

---

## ❓ Solução rápida de problemas

- **A extensão sumiu após reiniciar:** a pasta extraída foi movida ou apagada. Extraia novamente em uma pasta fixa e carregue em `chrome://extensions/`.
- **Botão de disparo não aparece após atualizar:** clique em **Recarregar** na extensão e aperte `F5` na aba do Google Sheets e na aba do canal (WhatsApp / Chat / SMS).
- **WhatsApp / Chat / SMS mudou algum botão:** aguarde alguns minutos — ajustes de seletores remotos são aplicados automaticamente quando disponíveis.

---

## 📝 Histórico recente

- **v1.6.1**
  - Colunas padrão atualizadas para o layout `WHATS - SMS` (`PRODUTO` na col. 6 e `LINK` na col. 12; substituição de `{PROTOCOLO}` por `{LINK}`).
  - Melhorias no `extractEmail`, parser TSV multilinha e preferência por `chat.google.com`.
  - Banner de atualização com botões **Baixar** e **Recarregar**, além de suporte a seletores remotos e temas (padrão, claro, escuro e rosa).
