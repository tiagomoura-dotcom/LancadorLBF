# HTMLTi: guia completo

Versão do app descrita aqui: **HTMLTi 2.3** (cache do PC `lancador-v8`, KaTeX 0.19.1), dezembro de 2026.
Para conferir a versão instalada: botão **Pasta sincronizada** (ou ícone de pasta) → janela de ajustes → última linha.

---

## 1. O que é

O HTMLTi (antes chamado Lançador) guarda e roda os apps em HTML feitos no chat com o Claude. Cada app é um único arquivo `.html` que você baixa do chat e importa.

- Roda no **PC** (Chrome ou Edge), no **Galaxy Tab S11** e no **Galaxy Z Fold4**. O código é o mesmo nos três.
- Os três aparelhos compartilham uma pasta, **`Lancador`**, sincronizada pelo **Syncthing**. Tudo fica nessa pasta: apps, áreas, dados e arquivos. Não há servidor nem conta.
- O que você faz num aparelho aparece nos outros quando o Syncthing sincroniza.

**Links**

| O quê | Onde |
|---|---|
| APK (tablet e Fold) | https://github.com/tiagomoura-dotcom/LancadorLBF/releases/download/ultima-versao/htmlti.apk |
| Versão do PC | https://tiagomoura-dotcom.github.io/LancadorLBF/ |
| Código | https://github.com/tiagomoura-dotcom/LancadorLBF |

---

## 2. Instalação e primeira abertura

### Android (Tab S11 e Z Fold4)

1. Baixe o `htmlti.apk` pelo link acima e instale. O Android pede para permitir "instalar apps desta fonte".
2. Na primeira abertura, informe a pasta a partir da memória interna. O padrão é `Lancador`; outro exemplo é `Syncthing/Lancador`.
3. O HTMLTi pede **acesso a todos os arquivos**. Essa permissão é necessária para ler e gravar a pasta do Syncthing. Depois de permitir, volte e toque de novo em **Usar esta pasta**.
4. APKs novos instalam por cima do anterior sem perder nada, porque todos têm a mesma assinatura.

### PC (Chrome ou Edge)

1. Abra o endereço da versão do PC.
2. Clique em **Escolher pasta** e selecione a pasta `Lancador` do Syncthing. O navegador lembra dela; em algumas aberturas ele pede para confirmar a permissão ("Continuar com Lancador").
3. Para usar como app, clique no ícone **Instalar** da barra de endereço. Instalado, ele abre numa janela própria e funciona sem internet.

### Migração de pastas antigas

Se a pasta estiver no formato antigo (`lancador.json`, `apps/`, `dados/`, `uso/`, `arquivos/`), o HTMLTi converte sozinho para o formato atual na primeira leitura:

- cada app vai para a pasta da área dele, com uma pasta por app;
- os dados salvos (`dados/<id>.json`) viram o `estado.json` do app;
- os arquivos de `arquivos/<pasta>/` vão para `exportados/` do app;
- as pastas antigas são apagadas no fim.

Faça a primeira abertura depois da atualização em **um só aparelho** e espere sincronizar antes de abrir nos outros.

---

## 3. A pasta sincronizada

```
Lancador/
  config.json                      cores das áreas
  .lancador/aparelhos/<id>.json    por aparelho: nome, recentes e app aberto agora
  <Área>/
    <Subárea>/                     opcional (segundo nível)
      <Nome do app>/
        app.html                   o app
        app.json                   id, nome, símbolo, descrição, temas, favorito, modo compatível
        estado.json                dados do app (localStorage e window.storage)
        importados/                arquivos que você escolheu dentro do app
        exportados/                arquivos que o app gerou
        .lancador/<aparelho>.json  marcadores ocultos dos arquivos (origem, data, impressão digital)
```

**Regras de leitura**

- Uma pasta que tem `app.html` ou `app.json` é um **app**.
- As outras pastas são **áreas** (primeiro nível) ou **subáreas** (segundo nível). Um app pode ficar numa área ou numa subárea.
- Pastas e arquivos que começam com ponto, `~syncthing~` ou terminam em `.tmp` não aparecem na biblioteca.
- Você pode criar áreas, subáreas e mover apps direto no gerenciador de arquivos. O HTMLTi lê a estrutura de novo e mostra a mudança.

**Gravação segura.** No Android, todo arquivo é gravado primeiro num temporário (`.syncthing.<nome>.<x>.tmp`, nome que o Syncthing ignora) e depois renomeado de uma vez. Assim o Syncthing nunca envia um arquivo pela metade.

---

## 4. Como o HTMLTi lê e importa um HTML

### Passo a passo

1. **Importar app** → escolha o `.html` no seletor do aparelho.
2. O HTMLTi lê o arquivo e mostra o que encontrou (tabela abaixo).
3. Preencha **nome**, **símbolo** (até 2 letras, gerado do nome), **descrição**, **área ou subárea**, **temas** (etiquetas para filtrar), **favorito** e **modo compatível**.
4. Ao salvar, ele cria a pasta `<Área>/<Nome do app>/` com `app.html`, `app.json`, `importados/` e `exportados/`.

Se já existir um app com o mesmo nome na mesma área, o HTMLTi oferece **atualizar** esse app com o arquivo novo; os dados e os arquivos dele continuam. Para trocar a versão de um app existente, use também **Editar informações → Trocar por uma versão nova**. Mudar a área ou o nome no formulário **move** a pasta do app.

### O que a análise procura

| Achado | Como detecta | O que acontece |
|---|---|---|
| Título | `<title>` | Vira o nome sugerido. |
| Salva dados | `localStorage`, `sessionStorage`, `window.storage` | Aviso: o app terá dados próprios que sincronizam. |
| Gera arquivos | `download`, `showSaveFilePicker`, `createObjectURL` | Aviso: os arquivos vão para `exportados`. |
| Bibliotecas da internet | `<script src>` e `<link rel=stylesheet>` com endereço `http(s)://` (exceto Google Fonts) | Mostra os servidores e oferece **guardar uma cópia** para funcionar offline. |
| IndexedDB | `indexedDB` no código | Aviso: essa parte dos dados fica só no aparelho e não sincroniza. Liga o modo compatível. |
| Vídeo/página incorporada | `<iframe>` | Liga o modo compatível. |
| Arquivos ao lado | `src`/`href` relativos (`imagem.png`, `estilo.css`) | Aviso: esses arquivos não vêm junto; o ideal é tudo num único `.html`. |
| Recursos só do Claude | `api.anthropic.com`, `window.claude` | Aviso: essa parte não funciona fora do Claude. |

### Cópia offline das bibliotecas

Com **"Guardar uma cópia das bibliotecas para funcionar offline"** marcado (padrão):

- cada `<script src="https://…">` é baixado e guardado **dentro do próprio `app.html`** como `<script src="data:text/javascript;base64,…">`. Os atributos `defer`, `async` e `onload` são mantidos, então a biblioteca roda na mesma ordem e no mesmo momento que no original. O endereço original fica em `data-copia-de`;
- cada folha de estilo vira um `<style>` com o conteúdo; os endereços de fontes e imagens dentro dela viram endereços absolutos;
- scripts `type="module"` não são copiados e continuam vindo da internet;
- o que não puder ser copiado continua vindo da internet, e o app ganha o selo **Usa internet**.

Apps importados antes da versão 2.2 têm cópias no formato antigo (texto solto, sem `defer`). Ao abrir, a função `repararCopias()` corrige essas cópias na hora, sem alterar o arquivo guardado.

---

## 5. Como o app roda

### Isolamento

Cada app roda dentro de um `iframe` com `srcdoc` (o HTML do app) e **sandbox**:

```
allow-scripts allow-forms allow-modals allow-popups allow-popups-to-escape-sandbox allow-downloads allow-pointer-lock
```

- O app não enxerga o HTMLTi, a pasta nem os outros apps. Ele só conversa com o HTMLTi por mensagens.
- Permissões repassadas ao app: tela cheia, reprodução automática, copiar para a área de transferência, mídia protegida, picture-in-picture, **microfone** e **câmera**. No Android, o pedido de microfone aparece na primeira vez; o HTMLTi tem a permissão `RECORD_AUDIO` para apps de idiomas.
- **Modo compatível**: acrescenta `allow-same-origin`. Necessário para vídeos incorporados (YouTube), `IndexedDB` e cookies. Fica desligado por padrão porque dá ao app mais acesso.

### O "shim"

Antes do código do app, o HTMLTi injeta um script (o shim, `shimDoApp`) no início do `<head>`. Ele troca algumas funções do navegador para que o app funcione igual dentro e fora do HTMLTi, sem mudar nada no app:

| O app usa | O que o shim faz |
|---|---|
| `localStorage` | Lê e grava num espaço só do app, salvo em `estado.json`. |
| `sessionStorage` | Memória só enquanto o app está aberto. |
| `window.storage` (formato dos artefatos do claude.ai) | `get`, `set`, `delete`, `list` gravados em `estado.json`. |
| `<a download>` com `blob:` ou `data:` | Abre **Salvar como** e grava em `exportados/`. |
| `showSaveFilePicker()` | Mesmo fluxo do **Salvar como**. |
| `<input type="file">` (clique, `click()`, `showPicker()`) e `showOpenFilePicker()` | Mostra primeiro os arquivos da pasta do app; "Escolher do aparelho" copia o arquivo para `importados/`. |
| Links `href="#aba"` | Só trocam o `#`. (Sem isso, o `srcdoc` carregaria o HTMLTi dentro do app.) |
| `history.pushState` / `replaceState` | Funcionam sem erro. |
| LaTeX não renderizado | Renderiza com o KaTeX do HTMLTi (seção 8). |
| `window.lancador` | API para apps feitos para o HTMLTi (seção 12). |

### Barra do app aberto

| Botão | Função |
|---|---|
| **< Biblioteca** | Fecha o app e volta à biblioteca (sempre, mesmo que o app tenha trocado de aba). |
| Compartilhar | Envia o `.html` do app (menu do Android ou do Windows). |
| Sincronizar | Busca dados novos deste app vindos de outro aparelho. |
| Recarregar | Salva os dados e recarrega o app. |
| Tela cheia | Só em telas largas. |
| ⋮ | Arquivos do app, Compartilhar o HTML, Editar informações, Favoritar, Apagar dados salvos, Remover da biblioteca. |

O botão **Voltar do Android** faz, nesta ordem: fecha o menu aberto → fecha a janela aberta → fecha o app → limpa a busca → volta para "Todos os apps" → minimiza o HTMLTi.

---

## 6. Dados dos apps (`estado.json`)

Cada valor salvo pelo app vira um item com **data** e **aparelho**:

```json
{ "versao": 2, "itens": {
  "l:visitas":  { "v": "6", "t": 1794754584230, "a": "Tablet" },
  "s:progresso": { "v": "{...}", "t": 1794754590000, "a": "PC" },
  "l:antigo":   { "x": 1, "t": 1794754000000, "a": "Celular" }
}}
```

- `l:` = `localStorage`; `s:` = `window.storage`. `x: 1` marca um item apagado (a marca some depois de 90 dias).
- O HTMLTi grava **0,5 s** depois da última mudança, ao sair do app, ao trocar de app e quando a tela apaga.
- **Junção item a item:** ao gravar, o HTMLTi lê o `estado.json` da pasta e junta com o do app aberto; em cada item vale **a mudança mais recente**. Por isso usar o mesmo app em dois aparelhos não perde dados: cada aparelho contribui com os itens que mudou.
- Com o app aberto, o HTMLTi confere a cada **8 s** se o `estado.json` mudou por outro aparelho. Se mudou, aparece a faixa **"Há dados novos deste app vindos de outro aparelho"**, com o botão para atualizar.
- **Em uso**: cada aparelho registra o app que está aberto (renovado a cada minuto). Se outro aparelho estiver com o mesmo app aberto nos últimos 3 minutos, o cartão mostra **Em uso: <aparelho>** e, ao abrir, um aviso.
- **Apagar dados salvos** (menu ⋮) apaga o `estado.json`: o app volta a abrir como novo em todos os aparelhos.

---

## 7. Arquivos dos apps

| Pasta | O que vai para lá |
|---|---|
| `exportados/` | O que o app gerou: downloads, `showSaveFilePicker`, `lancador.salvarArquivo`. |
| `importados/` | O que você escolheu do aparelho quando o app pediu um arquivo. |

- **Salvar como**: quando o app gera um arquivo, o HTMLTi pergunta o nome (a extensão fica separada). Se o nome já existe, avisa e oferece **Substituir**. **Descartar** não salva.
- **Escolher arquivo**: quando o app pede um arquivo, aparecem primeiro os arquivos da pasta do app que combinam com o tipo pedido (`accept`). Um arquivo do aparelho idêntico a um já importado (mesma impressão digital SHA-256) não é copiado de novo.
- **Marcadores** (`.lancador/<aparelho>.json` dentro da pasta do app): guardam quem criou cada arquivo, quando e a impressão digital. Cada aparelho só grava no próprio marcador, então eles nunca entram em conflito.
- **Painel "Arquivos do app"** (menu ⋮, tela de editar, ou seção **Arquivos** da biblioteca): para cada arquivo, **Abrir** (no Android, em outro app, como um leitor de PDF; no PC, numa aba nova), **Compartilhar**, **Renomear** e **Apagar**.
- **Seção Arquivos** (menu lateral ou barra de baixo): lista todos os apps com a quantidade de arquivos de cada um.
- **Compartilhar**: no Android usa o menu de compartilhar do sistema; no PC usa o compartilhamento do Chrome/Edge (Windows); se o navegador não tiver, baixa o arquivo.

---

## 8. Equações e LaTeX

O HTMLTi garante que as fórmulas apareçam renderizadas, em três camadas.

### Camada 1: a biblioteca do próprio app

Se o app traz KaTeX ou MathJax e eles funcionam, nada muda. O HTMLTi não toca nesses apps.

### Camada 2: cópia offline correta

A cópia offline mantém `defer`, `async` e `onload` (seção 4). Isso é o que faz funcionar a receita comum do KaTeX:

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/katex@0.16.11/dist/katex.min.css">
<script defer src="https://cdn.jsdelivr.net/npm/katex@0.16.11/dist/katex.min.js"></script>
<script defer src="https://cdn.jsdelivr.net/npm/katex@0.16.11/dist/contrib/auto-render.min.js"
        onload="renderMathInElement(document.body);"></script>
```

### Camada 3: o renderizador do próprio HTMLTi

O HTMLTi traz o **KaTeX 0.19.1** embutido (`www/katex/`), com as fontes dentro do CSS, então funciona offline e dentro do app isolado.

**Quando entra em ação**

- **1,2 s** depois que o app termina de carregar (tempo para a biblioteca do app renderizar primeiro);
- de novo **0,4 s** depois de qualquer mudança no conteúdo da página, como trocar de aba ou mostrar uma resposta;
- **só se** ainda houver LaTeX cru na tela. Se não houver, não carrega nada.

**O que reconhece**

| Escrita | Tipo |
|---|---|
| `\( … \)` | na linha |
| `\[ … \]` | em destaque |
| `$$ … $$` | em destaque |
| `\begin{equation} … \end{equation}` (e `equation*`) | em destaque |
| `\begin{align}`, `align*`, `gather`, `gather*`, `multline`, `CD` | em destaque |

**O que não reconhece de propósito**

- `$ … $` com um cifrão só: seria confundido com valores em dinheiro ("R$ 10 e R$ 20").
- Texto dentro de `<pre>`, `<code>`, `<textarea>`, `<script>`, `<style>`, `<option>`, SVG e MathML.
- Fórmulas já renderizadas pelo KaTeX ou pelo MathJax.
- Elementos com a classe `nao-latex` (use para mostrar código LaTeX de exemplo sem renderizar).

**Comportamento com erros.** Uma fórmula com erro de LaTeX aparece em vermelho, com o código, e não impede as outras (`throwOnError: false`).

**Ao pedir apps com fórmulas para o Claude**, o mais seguro é dizer: "use `\(…\)` para fórmulas na linha e `\[…\]` para fórmulas em destaque". Com isso, mesmo que o app não traga biblioteca nenhuma, o HTMLTi renderiza.

---

## 9. Biblioteca e navegação

- **Todos os apps**: "Continuar de onde parou" (os 3 últimos abertos) e os apps agrupados por área.
- **Recentes**, **Favoritos** e **Arquivos**.
- **Áreas e subáreas** com cor própria; **Nova área ou subárea**; **Editar área** (renomear, mudar de cor, mover para dentro de outra área, apagar se estiver vazia).
- **Temas**: etiquetas livres para filtrar.
- **Busca** por nome, descrição, tema ou área. No PC, a tecla `/` vai para a busca.
- **Ordenar** por Recentes ou de A a Z.
- **Editar um app**: segure o dedo sobre o cartão (ou clique com o botão direito no PC).

### Tela de cada aparelho

| Largura da janela | Aparelho típico | Layout |
|---|---|---|
| 1100 px ou mais | PC, Tab S11 deitado | Menu lateral completo. |
| 600 a 1099 px | Tab S11 em pé, Fold aberto | Trilho estreito à esquerda; áreas e temas em fileiras de botões. |
| até 599 px | Fold fechado | Barra de baixo (Biblioteca, Recentes, Favoritos, Arquivos, Pasta); janelas em tela cheia. |

Abrir ou fechar o Fold e girar a tela não recarrega o HTMLTi, então o app aberto continua onde estava.

---

## 10. Sincronização e conflitos

- O HTMLTi relê a pasta a cada **20 s**, quando a janela ganha foco e quando a tela volta a ficar visível (só na biblioteca, não com um app aberto). O botão **Sincronizar** força uma leitura e mostra o resumo ("1 app novo, 1 atualizado…").
- Cada aparelho tem um **nome** (Ajustes → Nome deste aparelho). Ele aparece em "Em uso" e nos marcadores de arquivos.

### Cópias de conflito do Syncthing (`*.sync-conflict-*`)

| Arquivo | O que o HTMLTi faz |
|---|---|
| `estado.json` | Junta sozinho, item a item (vale o mais recente). |
| `app.json` | Junta sozinho (vale a edição mais recente). |
| `config.json` | Junta sozinho. |
| `app.html` | Pergunta: manter a atual, usar a outra, ou guardar as duas. |
| arquivos de `importados/` e `exportados/` | Pergunta, mostrando de qual aparelho veio cada versão. |

O aviso aparece no topo da biblioteca: **"N arquivos têm duas versões… Resolver"**.

---

## 11. Android por dentro

| Item | Como funciona |
|---|---|
| Base | Capacitor 8.6 (WebView do Android) com o mesmo `www/` do PC. `appId` `com.pessoal.lancador`. |
| Android mínimo | 11 (API 30), por causa do acesso a todos os arquivos. |
| Arquivos | Plugin nativo `ArquivosPlugin.java` (nome JS `LancadorArquivos`) com `java.io.File` a partir da memória interna. A ponte em JavaScript é `window.LancadorNativo` (`www/nativo.js`). |
| Permissões | `MANAGE_EXTERNAL_STORAGE`, `RECORD_AUDIO`, `MODIFY_AUDIO_SETTINGS`, `INTERNET`. |
| Botão Voltar | O plugin `@capacitor/app` chama `window.lancadorVoltar()`; se ela responder `false`, o HTMLTi é minimizado. |
| Fold e rotação | `resizeableActivity="true"` e `configChanges` amplo: a Activity não é recriada. |
| Barra de status | O conteúdo fica abaixo das barras do sistema e acima do teclado; a cor de fundo segue a `theme-color` da página. |
| Seletor de arquivos | O de `<input type="file">` do Android, com tolerância para tipos que o Android não conhece. |
| Compartilhar e abrir externo | Arquivo passado por `FileProvider` (cache do app ou a própria pasta). |
| Depuração | WebView depurável pelo `chrome://inspect` no PC com o aparelho no cabo. |

### Funções da ponte `window.LancadorNativo`

`pastaPadrao`, `temAcesso`, `pedirAcesso`, `listar`, `lerTexto`, `escreverTexto`, `lerBase64`, `escreverBase64`, `info`, `criarPasta`, `apagar`, `apagarPasta`, `mover`, `abrirExterno`, `compartilhar`. Todas devolvem Promise; os erros trazem `code`: `NAO_ENCONTRADO`, `SEM_ACESSO`, `CAMINHO_INVALIDO` ou `ERRO_ES`. Nenhum caminho pode sair da memória interna. O contrato completo está no `CLAUDE.md` do repositório.

---

## 12. PC por dentro

- Publicado no **GitHub Pages** a partir de `www/`.
- A pasta é acessada pela **File System Access API** do Chrome/Edge; a escolha fica guardada no IndexedDB do navegador.
- Um **service worker** (`sw.js`) guarda o HTMLTi e o KaTeX para abrir sem internet. Ele usa a cópia guardada na hora e atualiza em segundo plano; a versão nova vale na abertura seguinte (ou com Ctrl+F5).
- Preferências deste aparelho (nome, ordem, último local usado) ficam no `localStorage` do navegador, com prefixo `lancador.`.

---

## 13. Para quem cria apps: `window.lancador`

Um app comum funciona sem mudar nada. Um app feito para o HTMLTi também pode usar a API diretamente, desde que continue funcionando fora dele:

```js
if (window.lancador) {
  // Salva em exportados/. Pergunta o nome; { perguntar: false } salva direto.
  await lancador.salvarArquivo('resumo.csv', textoOuBlob);

  // Lista exportados/, importados/ ou os dois (sem argumento).
  // [{ caminho, nome, pasta, tamanho, modificado, criadoPor, criadoEm }]
  const lista = await lancador.listarArquivos('exportados');

  // Lê um arquivo da pasta do app (Blob).
  const blob = await lancador.lerArquivo('exportados/resumo.csv');

  // Abre a escolha de arquivos do HTMLTi. Devolve [File].
  const arquivos = await lancador.escolherArquivo({ accept: '.csv', multiple: false });
}
```

`lancador.versao` vale `2` e `lancador.app` é o nome do app.

### Dicas ao pedir um app para o Claude

- "Tudo num único arquivo `.html`" (imagens embutidas em `data:` ou SVG).
- "Guarde o progresso com `localStorage`": sincroniza entre os aparelhos.
- "Para exportar, baixe o arquivo com `<a download>`": vai para `exportados` com o nome que você escolher.
- "Fórmulas com `\(…\)` e `\[…\]`": renderizam mesmo sem biblioteca.
- "Abas com botões, ou links `#aba`": os dois funcionam.
- Evite `IndexedDB` se quiser que os dados sincronizem.

---

## 14. Limitações conhecidas

- Dados em **IndexedDB** e **cookies** ficam só no aparelho e não sincronizam (e exigem o modo compatível).
- Arquivos que o app espera **ao lado dele** (`imagem.png`, `dados.json` soltos) não são importados.
- Recursos exclusivos do Claude (`window.claude`, chamadas à API) não funcionam.
- Bibliotecas em `type="module"` e bibliotecas que carregam partes extras pela internet (MathJax completo, por exemplo) precisam de internet.
- LaTeX com um cifrão só (`$x$`) não é renderizado pelo HTMLTi (seção 8).
- Downloads de endereços `http(s)://` comuns (não `blob:` nem `data:`) não passam pelo **Salvar como**.

---

## 15. Manutenção (repositório)

| Caminho | Conteúdo |
|---|---|
| `www/index.html` | O HTMLTi inteiro (HTML, CSS e JS num arquivo, sem etapa de build). |
| `www/nativo.js` | Ponte do Android. |
| `www/sw.js`, `manifest.webmanifest`, `icone*` | Instalação e uso offline no PC. |
| `www/katex/` | KaTeX embutido (gerado por `npm run katex`). |
| `android/` | Projeto Capacitor; `ArquivosPlugin.java` e `MainActivity.java`. |
| `scripts/` | `icones.mjs` (ícones do Android a partir de `www/icone-512.png`) e `katex.mjs`. |
| `.github/workflows/` | `android.yml` (APK na release `ultima-versao`) e `pages.yml` (site do PC). |
| `CLAUDE.md` | Regras do projeto e contrato da ponte nativa. |

**Regras principais**

- Toda mudança em `www/` exige subir a versão do cache em `sw.js` (`lancador-v8` → `lancador-v9`…).
- Os identificadores internos continuam com "lancador" (`com.pessoal.lancador`, pasta `Lancador`, `window.LancadorNativo`, `window.lancador`) para o APK novo instalar por cima e os dados continuarem valendo.
- Cada push na `main` compila o APK e substitui o arquivo da release `ultima-versao`.

**Pendência:** o branch padrão do repositório ainda é `claude/teste-build`. Enquanto não for trocado para `main` (Settings do repositório → Default branch), a publicação automática do site pela `main` falha.

### Histórico

| Versão | Mudança |
|---|---|
| 1.0 | Lançador: biblioteca de HTMLs na pasta do Syncthing, APK e versão do PC. |
| 1.1 | Nome HTMLTi e logo; compartilhar o HTML; arquivos do app. |
| 1.2 | Pasta por app, "salvar com nome", seção Arquivos. |
| 1.3 | Botão "<" sempre volta à biblioteca; links `#aba` e `pushState` dentro dos apps. |
| 2.0 / 2.1 | Versão 2: áreas e subáreas como pastas, uma pasta por app, `importados`/`exportados`, junção de dados entre aparelhos, "Em uso", API `window.lancador`. |
| 2.2 | Cópia offline mantém `defer`/`onload` (KaTeX); conserto das cópias antigas ao abrir. |
| 2.3 | Renderizador de LaTeX próprio (KaTeX 0.19.1 embutido). |
