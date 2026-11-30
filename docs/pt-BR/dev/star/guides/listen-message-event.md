# Tratamento de eventos de mensagem

Os listeners de eventos podem receber o conteúdo das mensagens entregues pela plataforma e implementar recursos como comandos, grupos de comandos e escuta de eventos.

Os decoradores de listeners de eventos estão localizados em `astrbot.api.event.filter` e devem ser importados primeiro. Certifique-se de importá-los; caso contrário, haverá conflito com a função de ordem superior `filter` nativa do Python.

```py
from astrbot.api.event import filter, AstrMessageEvent
```

## Mensagens e eventos

O AstrBot recebe as mensagens entregues pelas plataformas de comunicação e as encapsula em objetos `AstrMessageEvent`, que são então encaminhados aos plugins para processamento.

![message-event](https://files.astrbot.app/docs/en/dev/star/guides/message-event.svg)

### Eventos de mensagem

`AstrMessageEvent` é o objeto de evento de mensagem do AstrBot. Ele armazena informações sobre o remetente da mensagem, o conteúdo da mensagem etc.

### Objeto de mensagem

`AstrBotMessage` é o objeto de mensagem do AstrBot, que armazena o conteúdo específico das mensagens entregues pela plataforma de comunicação. O objeto `AstrMessageEvent` contém um atributo `message_obj` que permite recuperar esse objeto de mensagem.

```py{11}
class AstrBotMessage:
    """Objeto de mensagem do AstrBot"""

    type: MessageType  # Tipo da mensagem
    self_id: str  # ID de identificação do bot
    session_id: str  # ID da sessão. Depende da configuração unique_session.
    message_id: str  # ID da mensagem
    group_id: str = ""  # ID do grupo; vazio em conversas privadas
    sender: MessageMember  # Remetente
    message: List[
        BaseMessageComponent
    ]  # Cadeia de mensagens. Exemplo: [Plain("Olá"), At(qq=123456)]
    message_str: str  # Representação mais direta da mensagem em texto puro, concatenando as mensagens Plain (mensagens de texto) da cadeia
    raw_message: object
    timestamp: int  # Carimbo de data/hora da mensagem
```

Aqui, `raw_message` é o **objeto de mensagem bruto** recebido do adaptador da plataforma de comunicação.

### Cadeia de mensagens

![message-chain](https://files.astrbot.app/docs/en/dev/star/guides/message-chain.svg)

Uma `cadeia de mensagens` descreve a estrutura de uma mensagem. Ela é uma lista ordenada em que cada elemento é chamado de `segmento de mensagem`.

Entre os tipos comuns de segmentos de mensagem estão:

- `Plain`: segmento de mensagem de texto
- `At`: segmento de menção
- `Image`: segmento de imagem
- `Record`: segmento de áudio
- `Video`: segmento de vídeo
- `File`: segmento de arquivo

A maioria das plataformas de comunicação oferece suporte aos tipos de segmentos de mensagem acima.

Além disso, a plataforma OneBot v11 (contas pessoais do QQ etc.) também oferece suporte aos seguintes tipos comuns de segmentos de mensagem:

- `Face`: segmento de emoji
- `Node`: um nó em uma mensagem encaminhada
- `Nodes`: vários nós em uma mensagem encaminhada
- `Poke`: segmento de cutucada

No AstrBot, as cadeias de mensagens são representadas como listas do tipo `List[BaseMessageComponent]`.

## Comandos

![message-event-simple-command](https://files.astrbot.app/docs/en/dev/star/guides/message-event-simple-command.svg)

```python
from astrbot.api.event import filter, AstrMessageEvent
from astrbot.api.star import Context, Star


class MyPlugin(Star):
    def __init__(self, context: Context):
        super().__init__(context)

    @filter.command("helloworld")  # de astrbot.api.event.filter import command
    async def helloworld(self, event: AstrMessageEvent):
        """Este é um comando de exemplo que exibe uma saudação."""
        user_name = event.get_sender_name()
        message_str = event.message_str  # Obtém o conteúdo da mensagem em texto puro
        yield event.plain_result(f"Olá, {user_name}!")
```

> [!TIP]
> Os comandos não podem conter espaços; caso contrário, o AstrBot interpretará o texto após o espaço como um segundo parâmetro. Você pode usar o recurso de grupos de comandos descrito abaixo ou criar um listener para analisar o conteúdo da mensagem por conta própria.

## Comandos com parâmetros

![command-with-param](https://files.astrbot.app/docs/en/dev/star/guides/command-with-param.svg)

O AstrBot analisará automaticamente os parâmetros dos comandos para você.

```python
@filter.command("add")
async def add(self, event: AstrMessageEvent, a: int, b: int):
    # /add 1 2 -> Resultado: 3
    yield event.plain_result(f"Uau! A resposta é {a + b}!")
```

## Grupos de comandos

Os grupos de comandos ajudam a organizar os comandos.

```python
@filter.command_group("math")
def math():
    pass


@math.command("add")
async def add(self, event: AstrMessageEvent, a: int, b: int):
    # /math add 1 2 -> Resultado: 3
    yield event.plain_result(f"Resultado: {a + b}")


@math.command("sub")
async def sub(self, event: AstrMessageEvent, a: int, b: int):
    # /math sub 1 2 -> Resultado: -1
    yield event.plain_result(f"Resultado: {a - b}")
```

A função do grupo de comandos não precisa implementar nenhuma lógica: basta usar `pass` diretamente ou adicionar comentários dentro da função. Os subcomandos do grupo são registrados usando `nome_do_grupo.command`.

Quando o usuário não informa um subcomando, um erro é exibido e a estrutura em árvore do grupo de comandos é apresentada.

![image](https://files.astrbot.app/docs/source/images/plugin/image-1.png)

![image](https://files.astrbot.app/docs/source/images/plugin/898a169ae7ed0478f41c0a7d14cb4d64.png)

![image](https://files.astrbot.app/docs/source/images/plugin/image-2.png)

Teoricamente, os grupos de comandos podem ser aninhados indefinidamente!

```py
"""
math
├── calc
│   ├── add (a(int),b(int),)
│   ├── sub (a(int),b(int),)
│   ├── help (comando sem parâmetros)
"""


@filter.command_group("math")
def math():
    pass


@math.group("calc")  # Observação: aqui usamos group, não command_group
def calc():
    pass


@calc.command("add")
async def add(self, event: AstrMessageEvent, a: int, b: int):
    yield event.plain_result(f"Resultado: {a + b}")


@calc.command("sub")
async def sub(self, event: AstrMessageEvent, a: int, b: int):
    yield event.plain_result(f"Resultado: {a - b}")


@calc.command("help")
async def calc_help(self, event: AstrMessageEvent):
    # /math calc help
    yield event.plain_result("Este é um plugin de calculadora com os comandos add e sub.")
```

## Aliases de comandos

> Disponível a partir da versão v3.4.28

Você pode adicionar aliases diferentes para comandos ou grupos de comandos:

```python
@filter.command("help", alias={"帮助", "helpme"})
async def help(self, event: AstrMessageEvent):
    yield event.plain_result("Este é um plugin de calculadora com os comandos add e sub.")
```

### Filtragem por tipo de evento

#### Receber todos os eventos

Este filtro recebe todos os eventos.

```python
@filter.event_message_type(filter.EventMessageType.ALL)
async def on_all_message(self, event: AstrMessageEvent):
    yield event.plain_result("Mensagem recebida.")
```

#### Conversas em grupo e conversas privadas

```python
@filter.event_message_type(filter.EventMessageType.PRIVATE_MESSAGE)
async def on_private_message(self, event: AstrMessageEvent):
    message_str = event.message_str  # Obtém o conteúdo da mensagem em texto puro
    yield event.plain_result("Mensagem privada recebida.")
```

`EventMessageType` é um tipo `Enum` que contém todos os tipos de evento. Atualmente, os tipos disponíveis são `PRIVATE_MESSAGE` e `GROUP_MESSAGE`.

#### Plataforma de comunicação

```python
@filter.platform_adapter_type(
    filter.PlatformAdapterType.AIOCQHTTP | filter.PlatformAdapterType.QQOFFICIAL
)
async def on_aiocqhttp(self, event: AstrMessageEvent):
    """Recebe mensagens somente de AIOCQHTTP e QQOFFICIAL."""
    yield event.plain_result("Mensagem recebida.")
```

Na versão atual, `PlatformAdapterType` oferece suporte aos seguintes valores: `AIOCQHTTP`, `QQOFFICIAL`, `QQOFFICIAL_WEBHOOK`, `TELEGRAM`, `WECOM`, `WECOM_AI_BOT`, `LARK`, `DINGTALK`, `DISCORD`, `SLACK`, `KOOK`, `VOCECHAT`, `WEIXIN_OFFICIAL_ACCOUNT`, `SATORI`, `MISSKEY`, `LINE`, `MATRIX`, `WEIXIN_OC`, `MATTERMOST`, `WEBCHAT`, `ALL`.

#### Comandos de administrador

```python
@filter.permission_type(filter.PermissionType.ADMIN)
@filter.command("test")
async def test(self, event: AstrMessageEvent):
    pass
```

Somente administradores podem usar o comando `test`.

### Múltiplos filtros

Vários filtros podem ser usados simultaneamente, adicionando múltiplos decoradores a uma função. Os filtros usam lógica `AND` (E): a função só será executada se todos os filtros forem aprovados.

```python
@filter.command("helloworld")
@filter.event_message_type(filter.EventMessageType.PRIVATE_MESSAGE)
async def helloworld(self, event: AstrMessageEvent):
    yield event.plain_result("Olá!")
```

### Hooks de eventos

> [!TIP]
> Os hooks de eventos não podem ser usados em conjunto com `@filter.command`, `@filter.command_group`, `@filter.event_message_type`, `@filter.platform_adapter_type` ou `@filter.permission_type`.

#### Após a conclusão da inicialização do bot

> Disponível a partir da versão v3.4.34

```python
from astrbot.api.event import filter, AstrMessageEvent


@filter.on_astrbot_loaded()
async def on_astrbot_loaded(self):
    print("Inicialização do AstrBot concluída")
```

#### Enquanto aguarda uma solicitação ao LLM

Este hook é acionado quando o AstrBot está se preparando para chamar o LLM, mas ainda não obteve o bloqueio da sessão.

Ele é adequado para enviar ao usuário um retorno como "Aguardando a solicitação..." ou para obter a solicitação ao LLM fora do bloqueio, sem precisar esperar que ele seja liberado.

```python
from astrbot.api.event import filter, AstrMessageEvent


@filter.on_waiting_llm_request()
async def on_waiting_llm(self, event: AstrMessageEvent):
    await event.send(event.plain_result("🤔 Aguardando a solicitação..."))
```

> Não é possível usar `yield` para enviar mensagens aqui. Se precisar enviar uma mensagem, use diretamente o método `event.send()`.

#### Na solicitação ao LLM

No fluxo de execução padrão do AstrBot, o hook `on_llm_request` é acionado antes da chamada ao LLM.

Você pode obter o objeto `ProviderRequest` e modificá-lo.

O objeto `ProviderRequest` contém todas as informações da solicitação ao LLM, incluindo o texto da solicitação, o prompt de sistema etc.

```python
from astrbot.api.event import filter, AstrMessageEvent
from astrbot.api.provider import ProviderRequest


@filter.on_llm_request()
async def my_custom_hook_1(
    self, event: AstrMessageEvent, req: ProviderRequest
):  # Observe que há três parâmetros
    print(req)  # Exibe o texto da solicitação
    req.system_prompt += "system_prompt personalizado"  # Se houver outra abordagem adequada, evite acrescentar aqui prompts que mudam a cada rodada. Isso pode interromper o cache de prompts e aumentar muito o custo (de 7 a 20 vezes).
```

> [!WARNING]
> **Sobre o acréscimo de prompts**
>
> `req.system_prompt += ...` é adequado para configurações de papel estáveis e duradouras ou regras globais. Não acrescente a `system_prompt` conteúdo que muda a cada rodada, como horário atual, pontuação de afinidade, painel de status, trechos de memória de curto prazo ou resumos de recuperação. Isso faz com que o prompt de sistema seja diferente em cada solicitação, o que pode interromper o cache de prompts do provedor e aumentar significativamente tanto o custo quanto o tempo até o primeiro token.
>
> Para prompts dinâmicos pequenos ou médios que mudam a cada rodada, prefira acrescentá-los por meio de `req.extra_user_content_parts`. Essas partes são adicionadas após a entrada atual do usuário como conteúdo extra da mensagem do usuário, sendo mais adequadas para contextos dinâmicos como "horário atual", "afinidade com o personagem" ou "trechos de memória relevantes":
>
> ```python
> from astrbot.core.agent.message import TextPart
>
> @filter.on_llm_request()
> async def add_dynamic_prompt(self, event: AstrMessageEvent, req: ProviderRequest):
>     req.extra_user_content_parts.append(
>         TextPart(
>             text=(
>                 "<dynamic_context>\n"
>                 "Horário atual: 2026-05-03 20:00\n"
>                 "Afinidade: 72\n"
>                 "Memória relevante: o usuário prefere respostas concisas e diretas.\n"
>                 "</dynamic_context>"
>             )
>         )
>     )
> ```
>
> Se o conteúdo acrescentado deve afetar somente a solicitação atual ao LLM e não deve ser persistido no histórico da conversa, chame `.mark_as_temp()` para marcá-lo como temporário:
>
> ```python
> req.extra_user_content_parts.append(
>     TextPart(text="<runtime_hint>Esta dica se aplica somente à solicitação atual.</runtime_hint>").mark_as_temp()
> )
> ```
>
> Para memória de longo prazo, bases de conhecimento ou consultas a sistemas externos que possam gerar muito conteúdo ou não sejam necessárias em todas as rodadas, não coloque tudo diretamente no prompt. Prefira registrá-los como funções `llm_tool`, para que o modelo possa chamá-las quando necessário, ou recupere apenas um pequeno resumo relevante no seu plugin e acrescente esse resumo por meio de `extra_user_content_parts`.

> Não é possível usar `yield` para enviar mensagens aqui. Se precisar enviar uma mensagem, use diretamente o método `event.send()`.

#### Após a conclusão da resposta do LLM

Depois que a solicitação ao LLM é concluída, o hook `on_llm_response` é acionado.

Você pode obter o objeto `ProviderResponse` e modificá-lo.

```python
from astrbot.api.event import filter, AstrMessageEvent
from astrbot.api.provider import LLMResponse


@filter.on_llm_response()
async def on_llm_resp(
    self, event: AstrMessageEvent, resp: LLMResponse
):  # Observe que há três parâmetros
    print(resp)
```

> Não é possível usar `yield` para enviar mensagens aqui. Se precisar enviar uma mensagem, use diretamente o método `event.send()`.

#### No início da execução do agente

> Requer AstrBot em versão superior a v4.23.1

Quando o agente começa a ser executado, o hook `on_agent_begin` é acionado.

```python
from astrbot.api.event import filter, AstrMessageEvent
from astrbot.core.agent.run_context import ContextWrapper
from astrbot.core.astr_agent_context import AstrAgentContext


@filter.on_agent_begin()
async def on_agent_begin(
    self, event: AstrMessageEvent, run_context: ContextWrapper[AstrAgentContext]
):  # Observe que há três parâmetros
    print("Agente iniciado")
```

> Não é possível usar `yield` para enviar mensagens aqui. Se precisar enviar uma mensagem, use diretamente o método `event.send()`.

#### Antes da chamada de uma ferramenta do LLM

> Requer AstrBot em versão superior a v4.23.1

Quando o agente está prestes a chamar uma ferramenta do LLM, o hook `on_using_llm_tool` é acionado.

Você pode obter o objeto `FunctionTool` e os argumentos da chamada da ferramenta.

```python
from astrbot.api.event import filter, AstrMessageEvent
from astrbot.core.agent.tool import FunctionTool


@filter.on_using_llm_tool()
async def on_using_llm_tool(
    self,
    event: AstrMessageEvent,
    tool: FunctionTool,
    tool_args: dict | None,
):
    print(tool.name, tool_args)
```

> Não é possível usar `yield` para enviar mensagens aqui. Se precisar enviar uma mensagem, use diretamente o método `event.send()`.

#### Após a chamada de uma ferramenta do LLM

> Requer AstrBot em versão superior a v4.23.1

Depois que a chamada da ferramenta do LLM é concluída, o hook `on_llm_tool_respond` é acionado.

Você pode obter o objeto `FunctionTool`, os argumentos da chamada da ferramenta e o resultado da chamada.

```python
from mcp.types import CallToolResult

from astrbot.api.event import filter, AstrMessageEvent
from astrbot.core.agent.tool import FunctionTool


@filter.on_llm_tool_respond()
async def on_llm_tool_respond(
    self,
    event: AstrMessageEvent,
    tool: FunctionTool,
    tool_args: dict | None,
    tool_result: CallToolResult | None,
):
    print(tool.name, tool_args, tool_result)
```

> Não é possível usar `yield` para enviar mensagens aqui. Se precisar enviar uma mensagem, use diretamente o método `event.send()`.

#### Quando o agente termina

> Requer AstrBot em versão superior a v4.23.1

Depois que o agente termina a execução, o hook `on_agent_done` é acionado. Esse hook é acionado após `on_llm_response`.

```python
from astrbot.api.event import filter, AstrMessageEvent
from astrbot.api.provider import LLMResponse
from astrbot.core.agent.run_context import ContextWrapper
from astrbot.core.astr_agent_context import AstrAgentContext


@filter.on_agent_done()
async def on_agent_done(
    self,
    event: AstrMessageEvent,
    run_context: ContextWrapper[AstrAgentContext],
    resp: LLMResponse,
):  # Observe que há quatro parâmetros
    print(resp)
```

> Não é possível usar `yield` para enviar mensagens aqui. Se precisar enviar uma mensagem, use diretamente o método `event.send()`.

#### Antes de enviar uma mensagem

Antes do envio de uma mensagem, o hook `on_decorating_result` é acionado.

Você pode implementar aqui algum tipo de decoração da mensagem, como convertê-la em áudio ou imagem, adicionar prefixos etc.

```python
from astrbot.api.event import filter, AstrMessageEvent
import astrbot.api.message_components as Comp


@filter.on_decorating_result()
async def on_decorating_result(self, event: AstrMessageEvent):
    result = event.get_result()
    chain = result.chain
    print(chain)  # Exibe a cadeia de mensagens
    chain.append(
        Comp.Plain("!")
    )  # Adiciona um ponto de exclamação ao final da cadeia de mensagens
```

> Não é possível usar `yield` para enviar mensagens aqui. Este hook serve apenas para decorar `event.get_result().chain`. Se precisar enviar uma mensagem, use diretamente o método `event.send()`.

#### Após o envio da mensagem

Depois que uma mensagem é enviada à plataforma de comunicação, o hook `after_message_sent` é acionado.

```python
from astrbot.api.event import filter, AstrMessageEvent


@filter.after_message_sent()
async def after_message_sent(self, event: AstrMessageEvent):
    pass
```

> Não é possível usar `yield` para enviar mensagens aqui. Se precisar enviar uma mensagem, use diretamente o método `event.send()`.

### Prioridade

É possível definir prioridades para comandos, listeners de eventos e hooks de eventos, fazendo com que sejam executados antes de outros comandos, listeners ou hooks. A prioridade padrão é `0`.

```python
@filter.command("helloworld", priority=1)
async def helloworld(self, event: AstrMessageEvent):
    yield event.plain_result("Olá!")
```

## Controlando a propagação de eventos

```python{6}
@filter.command("check_ok")
async def check_ok(self, event: AstrMessageEvent):
    ok = self.check()  # Sua própria lógica
    if not ok:
        yield event.plain_result("Verificação falhou")
        event.stop_event()  # Interrompe a propagação do evento
```

Quando a propagação de um evento é interrompida, todas as etapas seguintes deixam de ser executadas.

Por exemplo, suponha que exista um plugin A. Depois que A interrompe a propagação do evento, nenhuma das operações seguintes será executada, como executar os manipuladores de outros plugins ou solicitar uma resposta ao LLM.
