# Visualizações de plugins

As Visualizações de plugins permitem que um plugin forneça suas próprias páginas dentro da WebUI do AstrBot. Os arquivos das visualizações ficam em `views/` no diretório do plugin (a pasta `pages/` continua sendo aceita) e são carregados pelo Dashboard em um iframe restrito. Os scripts de uma visualização se comunicam com o Dashboard por meio da ponte `window.AstrBotPluginView` (alias `window.AstrBotPluginPage`), que encaminha as chamadas às APIs Web de backend registradas pelo plugin.

Se você precisa apenas de um pequeno conjunto de configurações editáveis, prefira [`_conf_schema.json`](./plugin-config.md). As visualizações são mais adequadas para formulários complexos, painéis em tempo de execução, logs, upload/download de arquivos, fluxos SSE, gráficos e outros fluxos de trabalho personalizados.

## Estrutura de diretórios

Cada diretório filho direto de `views/` representa uma Visualização. O AstrBot descobre apenas `views/<view_name>/index.html`; diretórios sem `index.html` são ignorados.

```text
astrbot_plugin_view_demo/
├─ main.py
└─ views/
   ├─ bridge-demo/
   │  ├─ index.html
   │  ├─ app.js
   │  ├─ style.css
   │  └─ assets/
   │     └─ logo.svg
   └─ settings/
      └─ index.html
```

Use nomes simples de diretório para `view_name`, como `settings` ou `bridge-demo`. Não use um nome vazio, `.`, `..`, um nome iniciado por `.` ou um nome que contenha `/` ou `\\`.

Os usuários abrem as visualizações pela página de detalhes do plugin na WebUI.

## Fluxo de desenvolvimento

1. Crie `views/<view_name>/index.html` no diretório do plugin.
2. Use a ponte `window.AstrBotPluginView` na Visualização.
3. Registre as APIs de backend com `context.register_web_api()` em `main.py`.
4. Leia as requisições e retorne respostas com `astrbot.api.web`.
5. Recarregue o plugin após adicionar ou remover diretórios de Visualização; para alterações em recursos estáticos, geralmente basta atualizar a própria Visualização.

## Exemplo mínimo completo

### Backend

O código de backend do plugin deve usar `astrbot.api.web`. Evite expor objetos de requisição brutos do FastAPI, Starlette ou Quart como API pública para a lógica de negócio do plugin.

```python
from astrbot.api.star import Context, Star
from astrbot.api.web import error_response, json_response, request

PLUGIN_NAME = "astrbot_plugin_view_demo"


class MyPlugin(Star):
    def __init__(self, context: Context):
        super().__init__(context)
        context.register_web_api(
            f"/{PLUGIN_NAME}/ping",
            self.page_ping,
            ["GET"],
            "View ping",
        )
        context.register_web_api(
            f"/{PLUGIN_NAME}/settings/save",
            self.save_settings,
            ["POST"],
            "Save View settings",
        )

    async def page_ping(self):
        limit = request.query.get("limit", 20, type=int)
        return json_response(
            {
                "message": "pong",
                "limit": limit,
                "username": request.username,
            }
        )

    async def save_settings(self):
        payload = await request.json(default={})
        if not isinstance(payload.get("enabled"), bool):
            return error_response("enabled must be a boolean")
        return json_response({"saved": True})
```

### Frontend

`views/bridge-demo/index.html`

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <title>Plugin View Demo</title>
    <link rel="stylesheet" href="./style.css" />
  </head>
  <body>
    <button id="ping">Ping</button>
    <pre id="output"></pre>
    <script type="module" src="./app.js"></script>
  </body>
</html>
```

`views/bridge-demo/app.js`

```js
const bridge = window.AstrBotPluginView;
const output = document.getElementById("output");

const context = await bridge.ready();
output.textContent = JSON.stringify(context, null, 2);

document.getElementById("ping").addEventListener("click", async () => {
  const result = await bridge.apiGet("ping", { limit: 20 });
  output.textContent = JSON.stringify(result, null, 2);
});
```

Não é necessário importar manualmente o SDK da ponte. O AstrBot injeta `/api/plugin/page/bridge-sdk.js` no HTML retornado. Se um script inline precisar acessar `window.AstrBotPluginView` de forma síncrona, mova-o para um arquivo de módulo externo ou inclua explicitamente o SDK antes do seu script:

```html
<script src="/api/plugin/page/bridge-sdk.js"></script>
```

## APIs Web do backend

### Registro de rotas

Registre as APIs do plugin com `context.register_web_api(route, view_handler, methods, desc)`.

```python
context.register_web_api(
    f"/{PLUGIN_NAME}/items/<item_id>",
    self.get_item,
    ["GET"],
    "Get item",
)
```

A rota registrada deve incluir o prefixo com o nome do plugin. O endpoint da ponte usado pela Visualização não inclui o nome do plugin:

```js
await bridge.apiGet("items/123");
```

O Dashboard encaminha a chamada para:

```text
/api/v1/plugins/extensions/<plugin_name>/items/123
```

A rota registrada `/<plugin_name>/items/<item_id>` corresponde à requisição, e `item_id` é passado ao manipulador como argumento nomeado:

```python
async def get_item(self, item_id: str):
    return json_response({"item_id": item_id})
```

Segmentos dinâmicos compatíveis:

- `<name>`: corresponde a um segmento do caminho.
- `<path:name>`: corresponde ao restante do caminho, incluindo vários segmentos.

### Objeto de requisição

Importação recomendada:

```python
from astrbot.api.web import request
```

`request` é um proxy de contexto para a requisição atual e só fica disponível enquanto um manipulador de API Web do plugin está em execução. Campos e métodos comuns:

| API | Descrição |
| --- | --- |
| `request.method` | Método HTTP, como `GET` ou `POST` |
| `request.path` | Caminho atual da API do Dashboard |
| `request.plugin_name` | Nome do plugin extraído do caminho da extensão |
| `request.username` | Nome do usuário atual do Dashboard, possivelmente `None` |
| `request.headers` | Cabeçalhos da requisição |
| `request.cookies` | Cookies da requisição |
| `request.content_type` | Content-Type da requisição |
| `request.client_host` | Endereço do cliente |
| `request.path_params` | Parâmetros dinâmicos da rota |
| `request.query` | Parâmetros de consulta com `get()` e `getlist()` |
| `await request.body()` | Bytes brutos do corpo da requisição |
| `await request.json(default={})` | Corpo JSON, retornando o valor padrão em caso de falha na análise |
| `await request.form()` | Campos do formulário sem os arquivos enviados |
| `await request.files()` | Arquivos enviados |

Exemplo de consulta:

```python
limit = request.query.get("limit", 20, type=int)
tags = request.query.getlist("tag")
```

Exemplo de JSON:

```python
payload = await request.json(default={})
enabled = bool(payload.get("enabled"))
```

Exemplo de upload:

```python
from pathlib import Path

from astrbot.core.utils.astrbot_path import get_astrbot_plugin_data_path
from astrbot.api.web import PluginUploadFile, error_response, json_response, request


async def import_file(self):
    form = await request.form()
    files = await request.files()
    upload: PluginUploadFile | None = files.get("file")
    if not isinstance(upload, PluginUploadFile):
        return error_response("missing file")

    target_dir = (
        Path(get_astrbot_plugin_data_path())
        / (request.plugin_name or "unknown_plugin")
        / "imports"
    )
    target_dir.mkdir(parents=True, exist_ok=True)
    target = target_dir / Path(upload.filename).name
    await upload.save(target)
    return json_response(
        {
            "filename": upload.filename,
            "content_type": upload.content_type,
            "tag": form.get("tag"),
        }
    )
```

`request.form()` e `request.files()` armazenam em cache os dados multipart analisados; portanto, chamar ambos no mesmo manipulador é perfeitamente válido.

### Respostas

Helpers de resposta recomendados:

```python
from astrbot.api.web import (
    error_response,
    file_response,
    json_response,
    stream_response,
)
```

Resposta JSON:

```python
return json_response({"saved": True})
```

Resposta de erro:

```python
return error_response("invalid threshold", status_code=400)
```

Resposta de download de arquivo:

```python
return file_response(
    export_path,
    filename="export.json",
    content_type="application/json",
)
```

Resposta SSE:

```python
import json

from astrbot.api.web import stream_response


async def stream_events(self):
    async def events():
        yield f"data: {json.dumps({'state': 'started'})}\\n\\n"
        yield f"data: {json.dumps({'state': 'done'})}\\n\\n"

    return stream_response(events())
```

Continuar retornando um `dict`, uma `list`, uma tupla `(body, status_code)` ou um objeto Response de nível inferior também funciona. Plugins novos devem preferir os helpers de `astrbot.api.web` para manter o código desacoplado do framework Web interno do Dashboard.

### Compatibilidade com Quart

Para manter a compatibilidade retroativa, os manipuladores registrados por meio de `context.register_web_api()` continuam sendo executados em um contexto de requisição compatível com Quart. Plugins existentes podem continuar usando:

```python
from quart import jsonify, request
```

Plugins novos e documentação nova devem usar:

```python
from astrbot.api.web import json_response, request
```

Não misture os dois proxies `request` no mesmo manipulador. Migre um manipulador por vez.

## API da ponte

O iframe da Visualização não pode acessar diretamente os cookies do Dashboard, o LocalStorage ou o DOM da página pai. Os scripts da Visualização devem usar `window.AstrBotPluginView` para chamar APIs do backend e ler o contexto.

```js
const bridge = window.AstrBotPluginView;
```

### Contexto

`ready()` aguarda o envio do contexto inicial pela página pai e retorna `Promise<context>`. Aguarde sua resolução durante a inicialização da página.

```js
const context = await bridge.ready();
```

O contexto geralmente contém:

```json
{
  "pluginName": "astrbot_plugin_view_demo",
  "displayName": "Plugin View Demo",
  "pageName": "bridge-demo",
  "pageTitle": "Bridge Demo",
  "locale": "en-US",
  "i18n": {},
  "isDark": false
}
```

APIs de contexto:

| API | Retorno | Descrição |
| --- | --- | --- |
| `ready()` | `Promise<context>` | Aguarda a inicialização da ponte e retorna o contexto inicial |
| `getContext()` | `context \| null` | Lê sincronamente o contexto mais recente |
| `getLocale()` | `string` | Idioma atual da WebUI, com padrão `zh-CN` |
| `getI18n()` | `object` | Recursos de internacionalização atuais do plugin |
| `t(key, fallback)` | `string` | Lê uma chave de tradução separada por pontos e retorna o fallback quando ela não existe |
| `onContext(handler)` | `() => void` | Escuta alterações de contexto e retorna uma função para cancelar a inscrição |

Reaja a alterações de idioma ou tema:

```js
function render() {
  document.title = bridge.t("views.bridge-demo.title", "Bridge Demo");
  document.getElementById("locale").textContent = bridge.getLocale();
}

await bridge.ready();
render();

const off = bridge.onContext(render);
window.addEventListener("beforeunload", off);
```

### Regras para requisições e retornos

O `endpoint` usado por `apiGet`, `apiPost`, `upload`, `download` e `subscribeSSE` é um caminho relativo local ao plugin, como `stats`, `settings/save` ou `files/export`. De preferência, não comece o caminho com `/`; a ponte atual remove barras iniciais por compatibilidade.

O `endpoint` não pode estar vazio, conter `\\`, conter um esquema de URL, conter strings de consulta ou fragmentos, nem conter segmentos vazios, `.` ou `..`.

Não acrescente strings de consulta ao endpoint:

```js
await bridge.apiGet("stats", { limit: 20 });
```

As chamadas JSON da ponte seguem esta regra de compatibilidade:

- Se o backend retornar `{ "status": "ok", "data": value }`, a Promise será resolvida com `value`.
- Se o backend retornar JSON simples, como `{ "message": "pong" }`, a Promise será resolvida com o corpo JSON completo.
- Se o backend retornar `{ "status": "error", "message": "..." }` ou a requisição HTTP falhar, a Promise será rejeitada com `Error`.

Para APIs usadas exclusivamente pela Visualização, prefira retornar JSON simples de negócio:

```python
return json_response({"message": "pong"})
```

Use isto para erros:

```python
return error_response("missing file", status_code=400)
```

Trate os erros na Visualização:

```js
try {
  await bridge.apiPost("settings/save", { enabled: true });
} catch (error) {
  console.error(error.message);
}
```

### `apiGet(endpoint, params)`

Envia uma requisição GET. Os valores de `params` são enviados como parâmetros de consulta.

```js
const stats = await bridge.apiGet("stats", { limit: 20, tag: "today" });
```

Backend:

```python
async def stats(self):
    limit = request.query.get("limit", 20, type=int)
    tag = request.query.get("tag")
    return json_response({"limit": limit, "tag": tag})
```

### `apiPost(endpoint, body)`

Envia uma requisição POST com JSON.

```js
const result = await bridge.apiPost("settings/save", {
  enabled: true,
  threshold: 0.8,
});
```

Backend:

```python
async def save_settings(self):
    payload = await request.json(default={})
    return json_response({"saved": True, "enabled": payload.get("enabled")})
```

### `upload(endpoint, file)`

Envia um arquivo como `multipart/form-data`. O nome do campo é sempre `file`.

```js
const input = document.querySelector("input[type=file]");
const file = input.files[0];
const result = await bridge.upload("files/import", file);
```

Backend:

```python
from astrbot.api.web import PluginUploadFile, error_response, json_response, request


async def import_file(self):
    files = await request.files()
    upload: PluginUploadFile | None = files.get("file")
    if not isinstance(upload, PluginUploadFile):
        return error_response("missing file", status_code=400)
    return json_response({"filename": upload.filename})
```

Se precisar de campos estruturados adicionais, envie-os em uma chamada separada de `apiPost` ou use parâmetros de consulta para selecionar o comportamento da importação. O método atual `upload()` da ponte envia um único arquivo.

### `download(endpoint, params, filename)`

Solicita um arquivo ao endpoint do backend do plugin e inicia o download no navegador. Os valores de `params` são enviados como parâmetros de consulta. `filename` é opcional; quando omitido, a ponte tenta obtê-lo dos cabeçalhos da resposta.

```js
await bridge.download("files/export", { format: "json" }, "export.json");
```

Backend:

```python
async def export_file(self):
    fmt = request.query.get("format", "json")
    return file_response(
        export_path,
        filename=f"export.{fmt}",
        content_type="application/json",
    )
```

`download()` é resolvido com:

```json
{ "filename": "export.json" }
```

### `subscribeSSE(endpoint, handlers, params)`

Inscreve-se no SSE do backend do plugin e retorna `Promise<subscriptionId>`. `handlers` pode incluir `onOpen`, `onMessage` e `onError`.

```js
const subscriptionId = await bridge.subscribeSSE(
  "events",
  {
    onOpen() {
      console.log("SSE opened");
    },
    onMessage(event) {
      console.log(event.raw, event.parsed, event.lastEventId);
    },
    onError() {
      console.warn("SSE error");
    },
  },
  { topic: "logs" },
);
```

`event.raw` é a string bruta. Se a mensagem for uma string JSON, `event.parsed` será analisado automaticamente; caso contrário, será igual à string bruta. `event.eventType` corresponde ao campo SSE `event:` e, por padrão, é `message`.

O backend deve retornar `text/event-stream`:

```python
async def events(self):
    async def stream():
        yield 'data: {"message": "ready"}\\n\\n'

    return stream_response(stream())
```

Cancelar a inscrição:

```js
await bridge.unsubscribeSSE(subscriptionId);
```

Limpar ao descarregar a página:

```js
window.addEventListener("beforeunload", () => {
  bridge.unsubscribeSSE(subscriptionId);
});
```

## Metadados e internacionalização da Visualização

Coloque os metadados da Visualização, como título e descrição, em `.astrbot-plugin/i18n/<locale>.json` dentro do diretório do plugin, aninhados em `views.<view_name>`. `views` é um campo JSON de nível superior do arquivo de idioma, ao lado de `metadata` e `config`; `<view_name>` deve corresponder exatamente ao nome do diretório em `views/`.

Por exemplo, os metadados localizados da Visualização `bridge-demo` são armazenados assim:

```text
astrbot_plugin_view_demo/
├─ views/
│  └─ bridge-demo/
│     └─ index.html
└─ .astrbot-plugin/
   └─ i18n/
      ├─ zh-CN.json
      └─ en-US.json
```

`.astrbot-plugin/i18n/en-US.json`:

```json
{
  "views": {
    "bridge-demo": {
      "title": "Bridge Demo",
      "description": "Shows how a plugin page reads the WebUI locale and translations.",
      "heading": "Plugin View",
      "refresh": "Render again"
    }
  }
}
```

Referência dos campos:

| Campo | Obrigatório | Finalidade |
| --- | --- | --- |
| `title` | Não | Nome da Visualização na barra lateral, no shell da WebUI e na página de detalhes do plugin. |
| `description` | Não | Descrição da Visualização na página de detalhes do plugin. |
| Outros campos | Não | Traduções específicas da Visualização, como `heading` e `refresh` neste exemplo; leia-as com `bridge.t()`. |

Adicione cada idioma ao arquivo de idioma correspondente, como `.astrbot-plugin/i18n/zh-CN.json` para chinês. Use `views` em plugins novos; a chave antiga `pages` permanece apenas como alias de compatibilidade. Recarregue o plugin após editar os arquivos de idioma para que a WebUI receba os metadados mais recentes.

Se o idioma atual não tiver `title`, a barra lateral sem agrupamento exibirá o nome do plugin. No modo agrupado, ela exibirá o nome do diretório da Visualização, pois o grupo já mostra o nome do plugin. Renderize os demais textos dentro da Visualização com `bridge.t()` e reaja às alterações de idioma com `onContext()`:

```js
function render() {
  document.title = bridge.t("views.bridge-demo.title", "Bridge Demo");
  document.getElementById("heading").textContent = bridge.t(
    "views.bridge-demo.heading",
    "Plugin View",
  );
}

await bridge.ready();
render();
bridge.onContext(render);
```

## Tema claro/escuro

O AstrBot sincroniza o tema atual com as Visualizações de plugins. O SDK da ponte mantém um atributo `data-theme` em `<html>`:

- Modo claro: `<html data-theme="light">`
- Modo escuro: `<html data-theme="dark">`

Quando **Seguir o sistema** está selecionado, a Visualização ainda recebe `light` ou `dark`.

Recomenda-se usar variáveis CSS:

```css
:root {
  --bg: #ffffff;
  --text: #1a1a1a;
}

[data-theme="dark"] {
  --bg: #1a1a1a;
  --text: #e0e0e0;
}

body {
  background: var(--bg);
  color: var(--text);
}
```

O servidor injeta `data-theme` no HTML retornado para reduzir o flash inicial. Se o JavaScript precisar reagir a alterações de tema, leia `bridge.getContext()?.isDark` e escute as mudanças com `onContext()`.

## Caminhos de recursos estáticos

Use caminhos relativos normais:

```html
<link rel="stylesheet" href="./style.css" />
<script type="module" src="./app.js"></script>
<img src="./assets/logo.svg" alt="" />
```

O AstrBot autentica os recursos da visualização com um token de caminho: o `content_path` retornado pelo endpoint de configuração da entrada tem o formato `/api/v1/plugins/<plugin>/views/<view>/_t/<token>/`, e as URLs relativas dentro da página são resolvidas sob esse prefixo e herdam o token pela resolução normal de URLs. O conteúdo é servido como está, sem reescrita. O token permanece válido durante a sessão do dashboard e é restrito exatamente àquele plugin e àquela visualização.

Não fixe URLs de conteúdo no código, não acrescente `asset_token` por conta própria e não dependa de `..` para sair da raiz da Visualização. O formato legado `/api/plugin/page/content/...?asset_token=...` foi removido.

Se você criar uma SPA, prefira o roteamento por hash. O servidor de recursos estáticos resolve caminhos de arquivos reais; com roteamento baseado no histórico, atualizar uma página exige que exista um arquivo real naquele caminho.

## Restrições de segurança

As Visualizações de plugins são executadas em um iframe restrito:

```text
allow-scripts allow-forms allow-downloads
```

A Visualização não pode acessar diretamente os cookies do Dashboard, o LocalStorage ou o DOM da página pai, nem contornar a ponte para reutilizar a autenticação do Dashboard. Todas as operações que precisam da identidade do Dashboard devem passar pela ponte.

As respostas dos recursos incluem cabeçalhos de segurança como:

- `X-Frame-Options: SAMEORIGIN`
- `Content-Security-Policy: frame-ancestors 'self'; object-src 'none'; base-uri 'self'`
- `Cache-Control: no-store`
- `X-Content-Type-Options: nosniff`

Os manipuladores de backend ainda precisam validar as entradas. Não confie em caminhos, nomes de arquivo, formatos ou intervalos numéricos enviados pela Visualização. Armazene arquivos somente em diretórios seguros e prefira nomes de arquivo permitidos por lista ou gerados novamente.

## Dicas de depuração

- Visualização ausente: verifique se `views/<view_name>/index.html` existe, se o plugin está habilitado e se a página de detalhes do plugin foi atualizada.
- Ponte ausente: certifique-se de que seu script seja executado depois da injeção do SDK da ponte; recomenda-se usar scripts externos com `type="module"`.
- API não corresponde à rota: verifique se a rota registrada inclui o prefixo do nome do plugin, como `/{PLUGIN_NAME}/stats`, enquanto o endpoint da Visualização é `stats`.
- Consulta ou JSON vazio: passe valores GET por `apiGet(endpoint, params)` e JSON POST por `apiPost(endpoint, body)`.
- Upload vazio: `upload()` sempre usa o nome de campo `file`; leia-o com `(await request.files()).get("file")`.
- SSE sem mensagens: certifique-se de que a resposta do backend seja `text/event-stream` e que cada mensagem termine com uma linha em branco, como `data: ...\\n\\n`.
- SSE retorna 401: não chame `new EventSource("/api/v1/...")` diretamente na Visualização. O `EventSource` nativo não pode enviar o cabeçalho `Authorization`; faça a chamada por meio de `bridge.subscribeSSE()`.
