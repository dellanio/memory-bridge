# Roteiro de publicação — Partner Center (Edge Add-ons)

Segue as etapas de https://learn.microsoft.com/en-us/microsoft-edge/extensions/publish/publish-extension.
Tudo o que estiver em bloco de código é para **copiar e colar** no campo indicado.

Arquivos (pasta `D:\projetos-pessoal\mem0-edge\`):
- Pacote: `dist\memory-bridge-1.0.3.zip`
- Imagens: `store\`

---

## Etapa 1 — Preparar (já feito)

- Protótipo funcionando: ✔
- Conta de desenvolvedor: **sua parte** (Partner Center → Programas → Microsoft Edge → Introdução, conta **Individual**).
- `.zip` com o `manifest.json` na raiz: ✔ `dist\memory-bridge-1.1.3.zip` (Edge) e `dist\memory-bridge-1.1.3-chrome.zip` (Chrome)
- Campos do manifest que viram texto da loja (não editáveis no Partner Center):
  - Nome: "Memory Bridge for Mem0" / "Memory Bridge para Mem0"
  - Descrição curta: "Automatically save what matters from your ChatGPT, Gemini and Claude chats to your own Mem0 account." / "Salve automaticamente o que importa das suas conversas do ChatGPT, Gemini e Claude na sua própria conta Mem0."

## Etapa 2 — Criar a extensão

Partner Center → **Página inicial** → cartão **Edge** → **Create new extension**.

## Etapa 3 — Enviar o pacote

Arraste `dist\memory-bridge-1.1.3.zip` → aguarde a validação → **Continue**.
O Partner Center deve listar **quatro idiomas** (en, pt_BR, fr, zh_CN). Se aparecer só um, ver "If a single locale appears" na página da Microsoft.

### Atalho: publicar pela API oficial (sem Partner Center)

Depois da primeira publicação, dá para subir a próxima versão pela **API de update do Edge Add-ons** (REST v1.1), que existe para CI/CD.

Dados desta extensão:

| | |
|---|---|
| Product ID | `c092211a-4fae-493b-a048-7f8cb12c13fd` |
| Store ID | `0RDCKB8HRMN4` |
| CRX ID | `hajblgdoncpkaojaklgpmndibhdoaice` |
| Client ID (Publish API) | `7733d7a4-f45c-4a11-8800-bf498221f3b4` |

**URL pública da listagem** (é o **CRX ID** no caminho, não o Store ID):

```
https://microsoftedge.microsoft.com/addons/detail/memory-bridge-para-mem0/hajblgdoncpkaojaklgpmndibhdoaice
```

> Armadilha: `.../edgewebstore/extension/0RDCKB8HRMN4/...` (Store ID no lugar do CRX ID)
> **redireciona para a home** e o `Invoke-WebRequest` devolve **200** da home — parece que a
> listagem está no ar quando não está. O mesmo vale para o `?pli=1`. Para conferir a versão
> pública, abra a URL com o CRX ID e leia "Versão X.Y.Z" no rodapé da página.

1. Partner Center → **Microsoft Edge** → **Publish API** (`partner.microsoft.com/en-us/dashboard/microsoftedge/publishapi`) → **Turn on API**. O botão liga a API e **cria as credenciais na hora** (Client ID + API key). **A chave só é exibida nessa sessão** ("It won't be available for copy in your next session") — copie na hora.
2. As credenciais ficam em `store/edge-credentials.local.json` (no `.gitignore`, nunca vai para o git). O script lê esse arquivo; variáveis de ambiente (`EDGE_PRODUCT_ID`, `EDGE_CLIENT_ID`, `EDGE_API_KEY`) têm precedência.
3. Na pasta do projeto:

```
npm run package
npm run publish:edge -- --dry-run     # mostra o plano sem enviar
npm run publish:edge -- --yes         # sobe o pacote e publica
npm run publish:edge -- --yes --notes "texto para a certificação"
```

O script empacota, envia o `.zip` para o rascunho (`POST /v1/products/$productID/submissions/draft/package`), acompanha a operação e publica (`POST /v1/products/$productID/submissions`). Sem `--yes` ele para no rascunho. A API **não** serve para criar produto novo nem para mexer em metadados (descrição, capturas) — isso continua sendo pela tela.

> A API também **não tem endpoint de leitura**: em 15/11/2026 foram testados `GET /v1/products/$productID`, `/submissions`, `/submissions/mostrecent`, `/submissions/draft/status` e `/status` — todos respondem `404 Resource not found`. O status da revisão (se a 1.1.0 já saiu, se a fila liberou) só aparece no **Partner Center**, com login Microsoft.

**Fila de submissão (importante).** A API só publica quando **não há nenhuma submissão em revisão**: se houver, a operação volta `Failed` com `errorCode: InProgressSubmission` ("Can't publish extension as your extension submission is in progress"). O script detecta isso, imprime a mensagem e sai com código 1 — o pacote **fica no rascunho**, e basta rodar `--yes` de novo depois. Para destravar na hora: Extension overview → **Cancel submission** na versão em revisão (leva 5–10 minutos) e só então publicar de novo.

O **rascunho da listagem (descrição, tiles, capturas) viaja junto da submissão do pacote**: depois de publicar, o botão "Publish" da tela "Store listings" responde *"Can't publish extension as your extension has not been modified since last push"* — sinal de que o metadado novo já foi para a revisão. Ele não é publicado sozinho.

> Histórico: 1.0.2 publicada em 07/10/2026 pela tela. 1.0.3 publicada em 11/11/2026 pela API (upload e publicação `succeeded`); revisão cancelada em 12/11/2026 para liberar a fila. 1.1.0 (Claude) publicada em 12/11/2026 pela API — upload e publicação `succeeded`, status "In review". **1.1.3 (consentimento de política de dados + francês e chinês + correção do Claude) publicada em 06/12/2026 pela API** — upload e publicação `succeeded`, status "In review" (~7 dias úteis). (A 1.1.2 nunca foi publicada no Edge: foi empacotada, mas o adapter do Claude quebrou com a mudança de HTML de dez/2026, então virou 1.1.3 antes de subir. No Chrome a 1.1.2 foi aprovada e está no ar.)

> **Status verificado no Partner Center em 06/12/2026**: a **1.1.0 está "Live"** (a revisão
> dela foi liberada e a Microsoft a publicou; a listagem pública mostra a 1.1.0). A **1.1.3
> foi submetida em 06/12/2026** pela API (upload e publicação `succeeded`) e o painel mostra
> **"UPDATE - Memory Bridge for Mem0 Version 1.1.3 · In review"**, com o aviso *"Microsoft is
> reviewing your submission currently. Expect to hear back from us in 7 business days"*
> (≈ 15/12/2026). A fila do Edge está ocupada de novo pela 1.1.3.

> **Conta do Partner Center**: o workspace "Microsoft Edge" só existe na conta **pessoal**
> `dellanio_web@hotmail.com`. A conta de trabalho
> (`dellanio_web_hotmail.com#EXT#@dellaniowebhotmail.onmicrosoft.com`) entra no Partner
> Center, mas a home mostra "No quick starts are available for your workspaces" e
> `.../dashboard/microsoftedge/products` redireciona para a home — sinal de que não é essa
> conta. Para trocar: menu "..." → conta → **Sign in with another account**.

## Etapa 4 — Disponibilidade (Availability)

- Visibility: **Public**
- Markets: **todos** (padrão)
- **Save & Continue**

## Etapa 5 — Propriedades (Properties)

| Campo | Valor |
|---|---|
| Category | **Productivity** |
| Website | `https://dellanio.github.io/memory-bridge/` |
| Support contact detail | `dellanio@gmail.com` |
| Mature content | **não** marcar |

**Save & Continue**

## Etapa 6 — Privacidade (Privacy)

### Single Purpose Description

```
Saves the user's ChatGPT, Gemini and Claude conversations to the user's own Mem0 account, so the facts and preferences found in those chats become long-term memory that other Mem0-connected assistants can use. The extension adds a "Save to Mem0" button to chatgpt.com, gemini.google.com and claude.ai and sends the last question and answer to Mem0 when the user clicks it (or automatically, if the user turns on automatic mode).
```

### Permission justification

**storage**
```
Stores the user's settings (User ID, capture mode, enabled sites, memory-filter text, language), the Mem0 sign-in token or API key, identifiers of conversations already sent (to avoid sending duplicates) and the last 30 activity entries shown in the toolbar popup. Everything is kept in chrome.storage.local (and diagnostics in chrome.storage.session); nothing is synchronized or sent elsewhere.
```

**identity**
```
Used only for chrome.identity.launchWebAuthFlow and getRedirectURL, to let the user sign in to their Mem0 account with Mem0's official OAuth 2.1 flow (PKCE) at https://mcp.mem0.ai. No Google or Microsoft account data is read.
```

**declarativeNetRequestWithHostAccess**
```
Adds a single session rule that removes the Origin header only from the extension's own requests (tabId = none) to mcp.mem0.ai. The Mem0 MCP server rejects any request carrying an Origin header with HTTP 403 "Invalid Origin header", and fetch() in an extension service worker always adds Origin: chrome-extension://<id>. No other request, site or header is touched.
```

**Host permission: https://mcp.mem0.ai/\***
```
The official Mem0 MCP server: OAuth sign-in, token refresh and the add_memory / get_event_status calls that save the conversation and check whether a memory was created.
```

**Host permission: https://api.mem0.ai/\***
```
The official Mem0 REST API, used only when the user chooses to connect with their own Mem0 API key instead of OAuth (add memories, check the processing event, test the key).
```

**Content scripts (chatgpt.com, chat.openai.com, gemini.google.com, claude.ai)** — se o formulário pedir:
```
Reads the last question and the last answer of the conversation open in the tab and shows the "Save to Mem0" button. The content script runs only on these four sites and does not read other pages, cookies or form fields.
```

### Are you using remote code?

**No, I am not using remote code.**

### Data usage — What user data do you plan to collect

Marque **somente**:
- [x] **Website content** (o texto da pergunta e da resposta da conversa aberta)
- [x] **Personal communications** (as mensagens que o usuário troca com o ChatGPT, o Gemini ou o Claude, enviadas para a conta Mem0 dele)

Não marque: identificação pessoal, saúde, finanças, autenticação, localização, histórico de navegação, atividade do usuário.

> Observação: o User ID é um texto livre escolhido pelo usuário e o token do Mem0 fica só no navegador, por isso não entram nas categorias de coleta. Se o revisor questionar, a política de privacidade descreve os dois.

### I certify that the following disclosures are true

Marque **todas** as três:
- [x] I do not sell or transfer user data to third parties, outside of the approved use cases
- [x] I do not use or transfer user data for purposes that are unrelated to my item's single purpose
- [x] I do not use or transfer user data to determine creditworthiness or for lending purposes

### Privacy Policy URL

```
https://dellanio.github.io/memory-bridge/privacy.html
```

**Save & Continue**

## Etapa 7 — Página da loja (Store listings), um idioma por vez

Clique **Edit details** em cada linha (English e Português).

| Campo | English | Português (Brasil) |
|---|---|---|
| Description | bloco "English → Description" do `LISTING.md` | bloco "Português → Descrição" do `LISTING.md` |
| Extension logo | `store\logo-300.png` | `store\logo-300.png` (ou **Duplicate**) |
| Small promotional tile | `store\promo-440x280-en.png` | `store\promo-440x280-pt.png` |
| Large promotional tile | `store\promo-1400x560-en.png` | `store\promo-1400x560-pt.png` |
| Screenshots | `screenshot-1-options-en.png`, `screenshot-2-popup-en.png` | `screenshot-1-options-pt.png`, `screenshot-2-popup-pt.png` |
| Search terms | `mem0`, `memory`, `chatgpt`, `gemini`, `claude`, `ai memory`, `productivity`, `context` | `mem0`, `memória`, `chatgpt`, `gemini`, `claude`, `memória ia`, `produtividade`, `contexto` |

Não use o botão "Generate with AI": a descrição pronta já foi revisada.
**Save draft** em cada idioma. A coluna Status deve ficar **Complete** nas duas linhas.

### Como essa tela se comporta (armadilhas)

- **Imagem só existe depois de "Save draft".** Excluir ou enviar um tile/captura muda só o modelo do cliente; a gravação é o `PUT .../listings/Assets/bulk` que sai no "Save draft" (o upload em si é `POST .../listings/Assets` + `.../commit`, que acontecem na hora).
- **Um refresh do modelo apaga o que não foi salvo.** O app busca `GET .../listings/storeListings` de tempos em tempos (também quando a aba volta ao foco). Se isso rolar entre a troca de imagem e o "Save draft", a exclusão/upload é perdida e o servidor devolve a versão antiga. Faça as trocas de imagem e salve em sequência, sem pausas.
- **Captura tem tamanho fixo: exatamente 1280 × 800 ou 640 × 400.** Qualquer outro tamanho é recusado com "File size is incorrect for `<arquivo>`. Please try uploading a valid .png file that is exactly 1280 x 800 pixels or 640 x 400 pixels." — por isso `tools/store-assets.mjs` gera tudo em 1280 × 800.
- **O "Edit" da captura edita o título (legenda), não a imagem.** Para trocar a imagem: excluir a antiga (há confirmação) e enviar a nova pelo "Add Image".
- **O bloco promocional só tem "Magnify"/"Delete".** O "Add Image" (com o tamanho exigido) só aparece no slot vazio, depois de excluir o antigo.
- **"Publish" fica bloqueado enquanto houver submissão em revisão**: "Your extension is in-review. Update cannot be published right now, please try again later." As alterações ficam salvas (as duas linhas seguem **Complete**) e vão ao ar quando a revisão terminar — ou junto da próxima submissão.
- **Termos de busca**: o campo só registra o texto digitado (o Angular não pega valor colado); digite e clique em "Add Term". No máximo 7 termos e 21 palavras ao todo.

## Etapa 8 — Notas para certificação e envio

**Publish** (canto superior direito) → cole em **Notes for certification**:

> Texto da **1.1.3** (o da 1.1.2/1.1.1 é o mesmo sem o passo 1 do aceite; o da 1.1.0 é o mesmo sem o
> passo 1 e sem a frase de consentimento). Leia o bloco completo em
> `store/LISTING.md` → "Notas para a certificação".

```
The extension needs a free Mem0 account (https://app.mem0.ai) to be tested. No other account is required; chatgpt.com works without signing in.

1. After installing, the settings page opens (also available from the toolbar icon > Settings). It starts with a data-policy disclosure: tick "I have read and agree: the last question and answer may be sent to my Mem0 account, and nothing is sent to the developer" and click "Save". Without that consent the extension refuses to send anything.
2. Click "Connect" and sign in to Mem0 (official Mem0 OAuth at https://mcp.mem0.ai, via chrome.identity.launchWebAuthFlow). Alternatively choose "API key (advanced)" and paste a Mem0 API key.
3. Type any "User ID" (for example: tester), choose "Automatic", and click "Save".
4. Open https://chatgpt.com and send: "My favorite food is pizza. Reply only: ok".
5. A few seconds after the answer, the purple "Save to Mem0" button at the bottom right turns green ("Saved ✓"), and the toolbar popup lists the memory created (e.g. "User's favorite food is pizza").
6. Send a question with nothing personal (e.g. "What is 12 x 12?"): the button only blinks grey, because Mem0 decides there is nothing worth keeping.
7. The same works on https://gemini.google.com (requires a Google account).
8. The same "Save to Mem0" button is injected on https://claude.ai — open any conversation there (a free Anthropic account is required to chat) and the button appears at the bottom right, saving the last exchange in the same way. The settings page shows a separate "Claude" site with its own app_id (claude).

The interface is available in English (US), Portuguese (Brazil), French and Simplified Chinese; the language can be changed at the top of the settings page (it also follows the browser language by default).
No remote code is used. The only servers contacted are mcp.mem0.ai and api.mem0.ai. Source code: https://github.com/dellanio/memory-bridge
```

**Publish**. A certificação leva até 7 dias úteis; depois disso o status vira **In the Store**.

---

## Publicação da 1.1.3 (consentimento de política de dados + francês e chinês + correção do Claude) — FEITA em 06/12/2026

A **1.1.3** é o mesmo `src/` da 1.1.0 mais o bloco de consentimento, mais dois idiomas
(**fr** e **zh_CN**), mais a correção do adapter do Claude (o site mudou o DOM do chat e tem
o **Claude Duet** — `https://claude.ai/duet` — com um layout completamente diferente, onde a
extensão parava de ler as mensagens).

**Publicada em 06/12/2026** pela API (upload `succeeded` + publicação `succeeded`). O painel
mostra **"UPDATE - Memory Bridge for Mem0 Version 1.1.3 · In review"** e o aviso de ~7 dias
úteis da Microsoft. A 1.1.0 já estava **Live** quando a 1.1.3 foi enviada — **não foi preciso
cancelar revisão nenhuma** (a fila estava livre).

**O que foi feito, na ordem**

1. `npm run package` → `dist\memory-bridge-1.1.3.zip` (alvo Edge, sem `minimum_chrome_version`).
2. `npm run publish:edge` (sem `--yes`) → sobe o pacote para o **rascunho** e para aí. É esse
   passo que faz o Partner Center reconhecer os **quatro** idiomas do pacote.
3. **Store listings**: adicionar os idiomas que faltavam (*Add a language* → French → Chinese
   (China)) e preencher cada listagem:
   - descrição nos **quatro** idiomas (en, pt-BR, fr, zh-CN) com o parágrafo do consentimento
     e a frase dos quatro idiomas — os textos estão em `store/LISTING.md`;
   - logo 300×300 (`store\logo-300.png`), tiles 440×280 e 1400×560 e as **duas** capturas
     1280×800, por idioma (`store\screenshot-1-options-<idioma>.png` e
     `store\screenshot-2-popup-<idioma>.png`);
   - **Save draft** em cada listagem. O status só vira *Complete* depois do save (e só depois
     que a última imagem termina de subir — a interface não avisa quando a imagem ainda está
     em processamento).
4. `npm run publish:edge -- --yes --notes "<bloco de notas da 1.1.3>"` → publica. As notas
   usadas estão em `store/notes-1.1.3.txt` (o script aceita `EDGE_NOTES` no ambiente, que é
   mais prático no PowerShell do que passar um texto longo na linha de comando).
5. Conferir: `upload ... succeeded` **e** `publish ... succeeded`; o painel passa a mostrar
   "UPDATE - Memory Bridge for Mem0 Version 1.1.3 · In review".

**Armadilhas da tela Store listings (06/12/2026)**

- **A listagem de um idioma novo nasce vazia** e com status *Incomplete*: sem descrição, sem
  logo, sem capturas. "Complete" aparece quando os três estão lá.
- **O input de arquivo é escondido** (`height: 0; visibility: hidden`), e o `upload_files` do
  runtime o recusa (`FILE_UPLOAD_NOT_OBSERVED: selected file count did not match`). O que
  funciona: tornar o input visível (`style.cssText = 'position:fixed;...;opacity:0.98'`),
  dar um `aria-label` nele e então chamar `upload_files` com o `ref` devolvido por
  `query kind="semantic"`. **O upload funciona mesmo com esse erro** — o app processa o
  arquivo e limpa o input, e é por isso que o runtime não consegue mais contar os arquivos.
- **Uma imagem por vez**: o input de capturas aceita um arquivo só. Para a segunda captura,
  clicar em *Add Image* e enviar de novo.
- **O validador de URL do painel é mais estrito que o do Chrome**: ele extrai URLs do texto da
  descrição e rejeita a listagem com `The entered URL(s) seem broken or invalid`. No texto em
  chinês, `（https://mem0.ai）` (parênteses fullwidth) passa; `（` dentro da frase faz o
  extrator pegar a URL errada. No Edge a descrição em zh-CN foi publicada com parênteses
  ASCII em volta do URL. A chamada é `GET .../api/UrlCheck?urlValue=<url>` e responde
  `{"reachable":true}`.
- O aviso **"Description field(s) require your attention"** é genérico e aparece **também** em
  listagens *Complete*: ele não é o motivo de uma listagem estar *Incomplete*.

**Declarações de dados**: as do Edge Add-ons não mudam para a 1.1.3 — o destino continua sendo a
conta Mem0 do próprio usuário. Se o painel perguntar de novo, manter as respostas atuais e
acrescentar que o envio só ocorre após o aceite na tela de configurações da extensão.

---

## Se der erro

- **Validação do pacote falhou**: mande o print da mensagem.
- **Só um idioma aparece**: confirme que enviou o 1.1.0 (tem `_locales/en` e `_locales/pt_BR`).
- **Rejeitado por permissão ou marca**: mande o texto da rejeição; a correção vai num novo `.zip` com versão maior (1.1.0…).
