# Configuração de plugins

À medida que a funcionalidade de um plugin cresce, pode ser necessário definir configurações para permitir que os usuários personalizem seu comportamento.

O AstrBot oferece recursos avançados de análise e visualização de configurações. Os usuários podem configurar plugins diretamente no painel de gerenciamento, sem precisar modificar o código.

## Definição da configuração

Para registrar configurações, primeiro adicione um arquivo JSON chamado `_conf_schema.json` ao diretório do seu plugin.

O conteúdo do arquivo é um `Schema` que representa a configuração. O Schema está no formato JSON. Por exemplo:

```json
{
  "token": {
    "description": "Token do bot",
    "type": "string",
    "secret": true
  },
  "sub_config": {
    "description": "Configuração aninhada de teste",
    "type": "object",
    "hint": "xxxx",
    "items": {
      "name": {
        "description": "subteste",
        "type": "string",
        "hint": "xxxx"
      },
      "id": {
        "description": "subteste",
        "type": "int",
        "hint": "xxxx"
      },
      "time": {
        "description": "subteste",
        "type": "int",
        "hint": "xxxx",
        "default": 123
      }
    }
  }
}
```

- `type`: **Obrigatório**. O tipo da configuração. São aceitos `string`, `text`, `int`, `float`, `bool`, `object`, `list`, `dict`, `template_list` e `file`. Quando o tipo é `text`, o campo é exibido como uma área de texto maior e redimensionável, adequada para textos extensos.
- `description`: Opcional. Descrição da configuração. Recomenda-se uma frase que explique o comportamento dessa configuração.
- `hint`: Opcional. Informação de ajuda da configuração. É exibida ao passar o cursor sobre o botão com ponto de interrogação à direita, mostrado na imagem acima.
- `obvious_hint`: Opcional. Define se a dica da configuração deve ser exibida com destaque, como ocorre com `token` na imagem acima.
- `default`: Opcional. Valor padrão da configuração. Se o usuário não a configurar, esse valor será utilizado. Valores padrão: `int` é `0`, `float` é `0.0`, `bool` é `False`, `string` é `""`, `object` é `{}` e `list` é `[]`.
- `items`: Opcional. Se o tipo da configuração for `object`, o campo `items` deverá ser adicionado. O conteúdo de `items` é o sub-Schema desse item de configuração. Em teoria, o aninhamento pode ser ilimitado, mas não é recomendável exagerar na profundidade.
- `invisible`: Opcional. Define se a configuração ficará oculta. O padrão é `false`. Se definido como `true`, o campo não será exibido no painel de gerenciamento.
- `secret`: Opcional. Aplica-se a campos `string` e a campos `list` cujos elementos são strings. Quando definido como `true`, o painel exibe um campo de senha e permite revelar temporariamente seu valor. Isso apenas mascara o valor na interface; não o criptografa no arquivo de configuração.
- `options`: Opcional. Uma lista, como `"options": ["chat", "agent", "workflow"]`. Fornece as opções de uma lista suspensa.
- `slider`: Opcional. Aplica-se a campos `int` e `float`. É um dicionário, por exemplo `"slider": {"min": 1, "max": 100, "step": 1}`. Exibe um controle deslizante com valores configuráveis de mínimo, máximo e incremento.
- `editor_mode`: Opcional. Define se o modo de editor de código será ativado. Requer AstrBot `>= v3.5.10`. Versões anteriores não apresentarão erros, mas a opção não terá efeito. O padrão é `false`.
- `editor_language`: Opcional. Linguagem do editor de código. O padrão é `json`.
- `editor_theme`: Opcional. Tema do editor de código. As opções são `vs-light` (padrão) e `vs-dark`.
- `_special`: Opcional. Usado para chamar os recursos de visualização do AstrBot para seleção de provedores, personas, bases de conhecimento etc. Consulte os detalhes abaixo.

### Campos de configuração sensíveis

Strings sensíveis, como chaves de API, tokens de acesso e senhas, devem usar `"secret": true`. Por padrão, o painel oculta seu conteúdo e oferece um controle para revelá-lo ou ocultá-lo temporariamente. Listas de strings também aceitam esse campo, o que é útil quando um plugin recebe várias chaves de API:

```json
{
  "api_key": {
    "description": "Chave de API",
    "type": "string",
    "default": "",
    "secret": true
  },
  "backup_api_keys": {
    "description": "Chaves de API de reserva",
    "type": "list",
    "default": [],
    "secret": true
  }
}
```

`secret` não altera o valor nem o tipo de dado recebido pelo plugin. Ele apenas mascara o valor no painel; o valor original continua armazenado no arquivo de configuração do plugin. Os plugins devem evitar registrar em logs, reproduzir ou expor esses valores de qualquer outra forma.

### Internacionalização da configuração (opcional)

Os campos `description`, `hint` e os `labels` das opções de seleção podem acompanhar o idioma da WebUI. Consulte [Internacionalização de plugins](./plugin-i18n).

Quando o editor de código está ativado, ele é exibido assim:

![editor_mode](https://files.astrbot.app/docs/source/images/plugin/image-6.png)

![editor_mode_fullscreen](https://files.astrbot.app/docs/source/images/plugin/image-7.png)

O campo **`_special`** só está disponível a partir da versão v4.0.0. Entre os valores comuns estão `select_provider`, `select_provider_tts`, `select_provider_stt`, `select_persona` e `select_knowledgebase`. Eles permitem que os usuários selecionem rapidamente provedores de modelos, personas, bases de conhecimento e outros dados já configurados na WebUI.

- `select_provider`, `select_provider_tts`, `select_provider_stt` e `select_persona` retornam strings.
- `select_knowledgebase` retorna uma `list` e aceita seleção múltipla. Portanto, o item de configuração correspondente deve usar `type: list`, com valor padrão `[]`.

> [!NOTE]
> Para referência, o núcleo do AstrBot também utiliza outros valores internos de `_special`, como `select_providers`, `provider_pool`, `persona_pool`, `select_plugin_set`, `t2i_template`, `get_embedding_dim` e `select_agent_runner_provider:*` (em que `*` é um espaço reservado para o tipo de executor). Essas são implementações internas e podem mudar a qualquer momento — evite utilizá-las nos plugins.

Usando `select_provider` como exemplo, a exibição será a seguinte:

![image](https://files.astrbot.app/docs/source/images/plugin/image-select-provider.png)

### Schema do tipo `file`

Introduzido na versão v4.13.0, esse recurso permite que plugins definam itens de configuração para envio de arquivos, orientando os usuários a carregar os arquivos necessários ao plugin.

```json
{
  "demo_files": {
    "type": "file",
    "description": "Arquivos enviados para demonstração",
    "default": [],
    "file_types": ["pdf", "docx"]
  }
}
```

### Schema do tipo `dict`

Usado para visualizar a edição de uma configuração do tipo `dict` do Python. Por exemplo, a configuração de parâmetros adicionais personalizados do corpo da requisição no núcleo do AstrBot:

```py
"custom_extra_body": {
  "description": "Parâmetros personalizados do corpo da requisição",
  "type": "dict",
  "items": {},
  "hint": "Usado para adicionar parâmetros extras às requisições, como temperature, top_p, max_tokens etc.",
  "template_schema": {
      "temperature": {
          "name": "Temperatura",
          "description": "Parâmetro de temperatura",
          "hint": "Controla a aleatoriedade da saída, normalmente entre 0 e 2. Quanto maior o valor, mais aleatória será a saída.",
          "type": "float",
          "default": 0.6,
          "slider": {"min": 0, "max": 2, "step": 0.1},
      },
      "top_p": {
          "name": "Top-p",
          "description": "Amostragem top-p",
          "hint": "Parâmetro de amostragem por núcleo, normalmente entre 0 e 1. Controla a massa de probabilidade considerada.",
          "type": "float",
          "default": 1.0,
          "slider": {"min": 0, "max": 1, "step": 0.01},
      },
      "max_tokens": {
          "name": "Máximo de tokens",
          "description": "Número máximo de tokens",
          "hint": "Número máximo de tokens a serem gerados.",
          "type": "int",
          "default": 8192,
      },
  },
}
```

### Schema do tipo `template_list`

> [!NOTE]
> Introduzido na versão v4.10.4. Para mais detalhes, consulte [#4208](https://github.com/AstrBotDevs/AstrBot/pull/4208).

Os desenvolvedores de plugins podem adicionar uma configuração no estilo de lista de modelos ao `_conf_schema`, no formato a seguir (um pouco semelhante a configurações aninhadas):

```json
 "field_id": {
  "type": "template_list",
  "description": "Campo de lista de modelos",
  "templates": {
    "template_1": {
        "name": "Modelo um",
        "hint": "dica",
        "display_item": "attr_name",
        "hide_hint_in_list": true,
        "items": {
          "attr_name": {
            "description": "Nome do atributo",
            "type": "string",
            "default": ""
          },
          "attr_a": {
            "description": "Atributo A",
            "type": "int",
            "default": 10
          },
          "attr_b": {
            "description": "Atributo B",
            "hint": "Este é um atributo booleano",
            "type": "bool",
            "default": true
          }
        }
      },
    "template_2": {
      "name": "Modelo dois",
      "hint": "dica",
      "items": {
        "attr_c": {
          "description": "Atributo A",
          "type": "int",
          "default": 10
        },
        "attr_d": {
          "description": "Atributo B",
          "hint": "Este é um atributo booleano",
          "type": "bool",
          "default": true
        }
      }
    }
  }
}
```

Exemplo de configuração salva:

```json
"field_id": [
    {
        "__template_key": "template_1",
        "attr_name": "",
        "attr_a": 10,
        "attr_b": true
    },
    {
        "__template_key": "template_2",
        "attr_c": 10,
        "attr_d": true
    }
]
```

Os modelos também aceitam os seguintes campos opcionais:

- `display_item`: Especifica a chave de um item `string` dentro de `items` do modelo. Quando definido, a WebUI mostra o valor atual desse campo na lista recolhida de entradas de modelo adicionadas, por exemplo, `Nome do atributo: meu-adaptador`. Isso facilita distinguir várias entradas criadas a partir do mesmo modelo. Caminhos com pontos são aceitos para campos dentro de objetos aninhados, por exemplo, `meta.name`.
- `hide_hint_in_list`: Quando definido como `true`, a WebUI oculta a `hint` do modelo na lista recolhida de entradas adicionadas. A lista suspensa de seleção de modelos continua exibindo a `hint`, e as dicas dos campos dentro da entrada expandida não são afetadas.

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/74876d30-11a4-491b-a7a0-8ebe8d603782" />

## Usando configurações nos plugins

Ao carregar os plugins, o AstrBot verifica se existe um arquivo `_conf_schema.json` no diretório do plugin. Se existir, a configuração será analisada automaticamente e salva em `data/config/<plugin_name>_config.json` (uma entidade de arquivo de configuração criada de acordo com o Schema), sendo então passada para `__init__()` ao instanciar a classe do plugin.

```py
from astrbot.api import AstrBotConfig


class ConfigPlugin(Star):
    def __init__(
        self, context: Context, config: AstrBotConfig
    ):  # AstrBotConfig herda de Dict e possui todos os métodos de dicionário
        super().__init__(context)
        self.config = config
        print(self.config)

        # Permite salvar a configuração diretamente
        # self.config.save_config() # Salva a configuração
```

## Atualizações da configuração

Quando você atualiza o Schema entre versões diferentes, o AstrBot inspeciona recursivamente os itens de configuração do Schema, adicionando automaticamente valores padrão aos itens ausentes e removendo aqueles que não existem mais.
