# Internacionalização de plugins

Os plugins podem fornecer arquivos `.astrbot-plugin/i18n/*.json` em seu próprio diretório para que a WebUI exiba os nomes, as descrições e os textos de configuração do plugin no idioma atual.

## Estrutura de diretórios

```text
your_plugin/
  metadata.yaml
  _conf_schema.json
  .astrbot-plugin/
    i18n/
      zh-CN.json
      en-US.json
```

Os nomes dos arquivos de localidade devem seguir os códigos de localidade usados pela WebUI, como `zh-CN.json` e `en-US.json`. Cada arquivo deve conter um objeto JSON.

Quando não há tradução para a localidade atual, um campo está ausente ou o arquivo de localidade não existe, o AstrBot usa o texto padrão como alternativa:

- Os nomes dos plugins, as descrições curtas dos cartões e as descrições usam como alternativa os valores de `display_name`, `short_desc` e `desc` em `metadata.yaml`.
- Os textos de configuração usam como alternativa os valores de `description`, `hint` e `labels` em `_conf_schema.json`.
- Os textos das páginas usam como alternativa o nome do diretório da página, o título padrão da página ou o texto alternativo fornecido pelo código da página.

## Metadados

`metadata` substitui o nome do plugin, a descrição curta exibida no cartão e a descrição mostrada nas páginas do plugin.

```json
{
  "metadata": {
    "display_name": "Assistente meteorológico",
    "short_desc": "Consulta meteorológica em uma única linha.",
    "desc": "Consulte a previsão do tempo e receba sugestões de viagem."
  }
}
```

## Configuração

`config` substitui os textos de `_conf_schema.json`. A estrutura é aninhada de acordo com o nome de cada item de configuração.

Exemplo de `_conf_schema.json`:

```json
{
  "enable": {
    "description": "Ativar",
    "type": "bool",
    "hint": "Se este plugin deve ser ativado.",
    "default": true
  },
  "mode": {
    "description": "Modo",
    "type": "string",
    "options": ["fast", "safe"],
    "labels": ["Rápido", "Seguro"]
  }
}
```

Arquivo `.astrbot-plugin/i18n/zh-CN.json` correspondente:

```json
{
  "config": {
    "enable": {
      "description": "启用",
      "hint": "是否启用这个插件。"
    },
    "mode": {
      "description": "模式",
      "labels": ["快速", "安全"]
    }
  }
}
```

Os valores de `options` são valores armazenados na configuração e, em geral, não devem ser traduzidos. Use `labels` para definir os textos exibidos nas opções de seleção.

## Visualizações do plugin

`views` substitui os títulos, as descrições e os textos personalizados das visualizações do painel do plugin (o alias `pages` também é aceito). A estrutura é aninhada de acordo com o nome do diretório de cada visualização.

Exemplo de diretório de visualização do plugin:

```text
views/
  settings/
    index.html
```

Arquivo `.astrbot-plugin/i18n/en-US.json` correspondente:

```json
{
  "views": {
    "settings": {
      "title": "Settings",
      "description": "Manage advanced settings for this plugin.",
      "save": "Save",
      "reset": "Reset"
    }
  }
}
```

`title` é usado na barra lateral, no título da interface da WebUI e no nome do componente de visualização na página de detalhes do plugin. `description` é usada na descrição do componente de visualização na página de detalhes do plugin. Os outros campos são lidos pela página por meio da ponte:

```js
const bridge = window.AstrBotPluginView;

function render() {
  document.getElementById("save").textContent = bridge.t(
    "views.settings.save",
    "Save",
  );
}

await bridge.ready();
render();
bridge.onContext(render);
```

Use `onContext()` para reagir às mudanças de idioma da WebUI; com esse listener, geralmente não é necessário atualizar a página.

## Configuração aninhada

Para itens do tipo `object` em `_conf_schema.json`, as traduções usam a mesma estrutura de campos aninhados.

```json
{
  "config": {
    "sub_config": {
      "name": {
        "description": "Nome",
        "hint": "O nome exibido nas mensagens."
      }
    }
  }
}
```

## Listas de modelos

Os nomes e os campos dos modelos de `template_list` também podem ser traduzidos. Coloque os nomes dos modelos em `templates.<template>.name` e, em seguida, continue o aninhamento para os campos dentro do modelo.

```json
{
  "config": {
    "rules": {
      "description": "Regras",
      "templates": {
        "default": {
          "name": "Modelo padrão",
          "threshold": {
            "description": "Limite",
            "hint": "Aciona a regra quando este valor é atingido."
          }
        }
      }
    }
  }
}
```

## Exemplo completo

Veja um exemplo de tradução em inglês para uma configuração real:

```json
{
  "metadata": {
    "display_name": "HAPI Vibe Coding Remote",
    "desc": "Connect to a HAPI service and control coding agent sessions from chat platforms."
  },
  "config": {
    "hapi_endpoint": {
      "description": "HAPI service URL",
      "hint": "Example: http://localhost:3006"
    },
    "output_level": {
      "description": "SSE delivery level",
      "hint": "silence: permission requests only; simple: plain text messages and system events; summary: recent N messages when a task completes; detail: all messages in real time",
      "labels": ["Silence", "Simple", "Summary", "Detail"]
    }
  }
}
```

## Restrições

A internacionalização de plugins lê apenas o diretório `.astrbot-plugin/i18n`. Os arquivos de localidade devem usar objetos JSON aninhados; entradas planas com chaves separadas por pontos não são compatíveis.
