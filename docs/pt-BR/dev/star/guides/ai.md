# IA

O AstrBot oferece suporte integrado a vários provedores de Modelos de Linguagem de Grande Porte (LLMs) e disponibiliza uma interface unificada, facilitando o acesso dos desenvolvedores de plugins a diferentes serviços de LLM.

Você pode usar as interfaces de LLM/agente fornecidas pelo AstrBot para implementar seus próprios agentes inteligentes.

A partir da versão `v4.5.7`, fizemos melhorias significativas na forma como os provedores de LLM são invocados. Recomendamos usar a nova abordagem, que é mais concisa e oferece recursos adicionais. O método antigo de invocação continua documentado no guia anterior, disponível somente em chinês.

## Obtendo o ID do modelo de chat da sessão atual

> [!TIP]
> Adicionado na v4.5.7

```py
umo = event.unified_msg_origin
provider_id = await self.context.get_current_chat_provider_id(umo=umo)
```

## Invocando modelos de linguagem de grande porte

> [!TIP]
> Adicionado na v4.5.7


```py
llm_resp = await self.context.llm_generate(
    chat_provider_id=provider_id,  # Chat model ID
    prompt="Hello, world!",
)
# print(llm_resp.completion_text) # Get the returned text
```

## Definindo ferramentas

As ferramentas permitem que os modelos de linguagem de grande porte invoquem recursos externos.

```py
from pydantic import Field
from pydantic.dataclasses import dataclass

from astrbot.core.agent.run_context import ContextWrapper
from astrbot.core.agent.tool import FunctionTool, ToolExecResult
from astrbot.core.astr_agent_context import AstrAgentContext


@dataclass
class BilibiliTool(FunctionTool[AstrAgentContext]):
    name: str = "bilibili_videos"  # Tool name
    description: str = "A tool to fetch Bilibili videos."  # Tool description
    parameters: dict = Field(
        default_factory=lambda: {
            "type": "object",
            "properties": {
                "keywords": {
                    "type": "string",
                    "description": "Keywords to search for Bilibili videos.",
                },
            },
            "required": ["keywords"],
        }
    )

    async def call(
        self, context: ContextWrapper[AstrAgentContext], **kwargs
    ) -> ToolExecResult:
        return "1. Video Title: How to Use AstrBot\nVideo Link: xxxxxx"
```

## Registrando ferramentas no AstrBot

Depois de definir uma ferramenta, se quiser que ela seja invocada automaticamente durante as conversas com os usuários, registre-a no método `__init__` do seu plugin:

```py
class MyPlugin(Star):
    def __init__(self, context: Context):
        super().__init__(context)
        # >= v4.5.1:
        self.context.add_llm_tools(BilibiliTool(), SecondTool(), ...)

        # < v4.5.1:
        tool_mgr = self.context.provider_manager.llm_tools
        tool_mgr.func_list.append(BilibiliTool())
```

> [!WARNING]
> `context.register_llm_tool()` está obsoleto. Não o utilize em novos plugins.
>
> Se precisar usá-lo para manter a compatibilidade com código legado, `func_args` deverá ser uma **lista de dicionários** neste formato:
> ```py
> func_args = [{"type": "string", "name": "arg_name", "description": "..."}, ...]
> ```
> Passar uma lista de strings ou qualquer outro formato causará `AttributeError: 'str' object has no attribute 'pop'`.

### Registrando ferramentas com um decorador

Como alternativa, você pode usar o decorador `@filter.llm_tool` para definir e registrar uma ferramenta em uma única etapa. Siga exatamente o formato abaixo, incluindo a docstring — o AstrBot analisa a docstring para gerar o esquema dos parâmetros:

```py{3,4,5,6,7}
@filter.llm_tool(name="get_weather")  # If name is omitted, the function name is used
async def get_weather(
    self, event: AstrMessageEvent, location: str
) -> MessageEventResult:
    """Get weather information.

    Args:
        location(string): The location to query
    """
    resp = self.get_weather_from_api(location)
    yield event.plain_result("Weather: " + resp)
```

Em `location(string): The location to query`, `location` é o nome do parâmetro, `string` é o tipo e o restante é a descrição.

Tipos compatíveis: `string`, `number`, `object`, `boolean`, `array`. A partir da v4.5.7, também há suporte a subtipos de array, por exemplo, `array[string]`.

> [!WARNING]
> **O bloco `Args:` é obrigatório e deve estar formatado corretamente.**
>
> O decorador `@filter.llm_tool` gera o esquema dos parâmetros analisando a docstring da função — ele **não** lê as anotações de tipo do Python. Se a docstring não tiver um bloco `Args:` ou se o formato não seguir `nome_do_parametro(tipo): descrição`, o esquema gerado ficará vazio. Quaisquer argumentos enviados pelo LLM serão descartados silenciosamente, fazendo a função falhar com um erro de argumento ausente.
>
> Além disso, passar `parameters=...` diretamente ao decorador **não é compatível** e será ignorado silenciosamente. Se precisar controlar manualmente o esquema, use a abordagem `@dataclass` + `add_llm_tools()` apresentada acima.

## Invocando agentes

> [!TIP]
> Adicionado na v4.5.7


Um agente pode ser definido como uma combinação de system_prompt + ferramentas + LLM, permitindo um comportamento inteligente mais sofisticado.

Depois de definir a ferramenta acima, você pode invocar um agente da seguinte maneira:

```py
llm_resp = await self.context.tool_loop_agent(
    event=event,
    chat_provider_id=prov_id,
    prompt="Search for videos related to AstrBot on Bilibili.",
    tools=ToolSet([BilibiliTool()]),
    max_steps=30,  # Maximum agent execution steps
    tool_call_timeout=120,  # Tool invocation timeout
)
# print(llm_resp.completion_text) # Get the returned text
```

O método `tool_loop_agent()` gerencia automaticamente o ciclo de invocações de ferramentas e solicitações ao LLM até que o modelo pare de chamar ferramentas ou que o número máximo de etapas seja atingido.

## Sistemas multiagente

> [!TIP]
> Adicionado na v4.5.7


Sistemas multiagente decompõem aplicações complexas em vários agentes especializados que colaboram para resolver problemas. Em vez de depender de um único agente para executar todas as etapas, arquiteturas multiagente permitem combinar agentes menores e mais focados em fluxos de trabalho coordenados. Implementamos sistemas multiagente usando o padrão `agent-as-tool`.

No exemplo abaixo, definimos um agente principal responsável por delegar tarefas a diferentes subagentes com base nas consultas dos usuários. Cada subagente se concentra em tarefas específicas, como obter informações meteorológicas.

![multi-agent-example-1](https://files.astrbot.app/docs/en/dev/star/guides/multi-agent-example-1.svg)

Defina as ferramentas:

```py
from astrbot.api import logger
from astrbot.core.agent.run_context import ContextWrapper
from astrbot.core.agent.tool import FunctionTool, ToolExecResult, ToolSet
from astrbot.core.astr_agent_context import AstrAgentContext
from pydantic import Field
from pydantic.dataclasses import dataclass


@dataclass
class AssignAgentTool(FunctionTool[AstrAgentContext]):
    """Main agent uses this tool to decide which sub-agent to delegate a task to."""

    name: str = "assign_agent"
    description: str = "Assign an agent to a task based on the given query"
    parameters: dict = Field(
        default_factory=lambda: {
            "type": "object",
            "properties": {
                "query": {
                    "type": "string",
                    "description": "The query to call the sub-agent with.",
                },
            },
            "required": ["query"],
        }
    )

    async def call(
        self, context: ContextWrapper[AstrAgentContext], **kwargs
    ) -> ToolExecResult:
        # Here you would implement the actual agent assignment logic.
        # For demonstration purposes, we'll return a dummy response.
        return "Based on the query, you should assign agent 1."


@dataclass
class WeatherTool(FunctionTool[AstrAgentContext]):
    """In this example, sub agent 1 uses this tool to get weather information."""

    name: str = "weather"
    description: str = "Get weather information for a location"
    parameters: dict = Field(
        default_factory=lambda: {
            "type": "object",
            "properties": {
                "city": {
                    "type": "string",
                    "description": "The city to get weather information for.",
                },
            },
            "required": ["city"],
        }
    )

    async def call(
        self, context: ContextWrapper[AstrAgentContext], **kwargs
    ) -> ToolExecResult:
        city = kwargs["city"]
        # Here you would implement the actual weather fetching logic.
        # For demonstration purposes, we'll return a dummy response.
        return f"The current weather in {city} is sunny with a temperature of 25°C."


@dataclass
class SubAgent1(FunctionTool[AstrAgentContext]):
    """Define a sub-agent as a function tool."""

    name: str = "subagent1_name"
    description: str = "subagent1_description"
    parameters: dict = Field(
        default_factory=lambda: {
            "type": "object",
            "properties": {
                "query": {
                    "type": "string",
                    "description": "The query to call the sub-agent with.",
                },
            },
            "required": ["query"],
        }
    )

    async def call(
        self, context: ContextWrapper[AstrAgentContext], **kwargs
    ) -> ToolExecResult:
        ctx = context.context.context
        event = context.context.event
        logger.info(f"the llm context messages: {context.messages}")
        llm_resp = await ctx.tool_loop_agent(
            event=event,
            chat_provider_id=await ctx.get_current_chat_provider_id(
                event.unified_msg_origin
            ),
            prompt=kwargs["query"],
            tools=ToolSet([WeatherTool()]),
            max_steps=30,
        )
        return llm_resp.completion_text


@dataclass
class SubAgent2(FunctionTool[AstrAgentContext]):
    """Define a sub-agent as a function tool."""

    name: str = "subagent2_name"
    description: str = "subagent2_description"
    parameters: dict = Field(
        default_factory=lambda: {
            "type": "object",
            "properties": {
                "query": {
                    "type": "string",
                    "description": "The query to call the sub-agent with.",
                },
            },
            "required": ["query"],
        }
    )

    async def call(
        self, context: ContextWrapper[AstrAgentContext], **kwargs
    ) -> ToolExecResult:
        return "I am useless :(, you shouldn't call me :("
```

Em seguida, invoque o agente da mesma forma, usando o método `tool_loop_agent()`:

```py
@filter.command("test")
async def test(self, event: AstrMessageEvent):
    umo = event.unified_msg_origin
    prov_id = await self.context.get_current_chat_provider_id(umo)
    llm_resp = await self.context.tool_loop_agent(
        event=event,
        chat_provider_id=prov_id,
        prompt="Test calling sub-agent for Beijing's weather information.",
        system_prompt=(
            "You are the main agent. Your task is to delegate tasks to sub-agents based on user queries."
            "Before delegating, use the 'assign_agent' tool to determine which sub-agent is best suited for the task."
        ),
        tools=ToolSet([SubAgent1(), SubAgent2(), AssignAgentTool()]),
        max_steps=30,
    )
    yield event.plain_result(llm_resp.completion_text)
```

## Gerenciador de conversas

### Obtendo o histórico atual da conversa com o LLM de uma sessão

```py
from astrbot.core.conversation_mgr import Conversation

uid = event.unified_msg_origin
conv_mgr = self.context.conversation_manager
curr_cid = await conv_mgr.get_curr_conversation_id(uid)
conversation = await conv_mgr.get_conversation(uid, curr_cid)  # Conversation
```

::: details Definição do tipo Conversation

```py
@dataclass
class Conversation:
    """The conversation entity representing a chat session."""

    platform_id: str
    """The platform ID in AstrBot"""
    user_id: str
    """The user ID associated with the conversation."""
    cid: str
    """The conversation ID, in UUID format."""
    history: str = ""
    """The conversation history as a string."""
    title: str | None = ""
    """The title of the conversation. For now, it's only used in WebChat."""
    persona_id: str | None = ""
    """The persona ID associated with the conversation."""
    created_at: int = 0
    """The timestamp when the conversation was created."""
    updated_at: int = 0
    """The timestamp when the conversation was last updated."""
```

:::

### Adicionando rapidamente registros do LLM a uma conversa com `add_message_pair`

```py
from astrbot.core.agent.message import (
    AssistantMessageSegment,
    UserMessageSegment,
    TextPart,
)

conv_mgr = self.context.conversation_manager
provider_id = await self.context.get_current_chat_provider_id(event.unified_msg_origin)
curr_cid = await conv_mgr.get_curr_conversation_id(event.unified_msg_origin)
user_msg = UserMessageSegment(content=[TextPart(text="hi")])
llm_resp = await self.context.llm_generate(
    chat_provider_id=provider_id,  # Chat model ID
    contexts=[
        user_msg
    ],  # When prompt is not specified, contexts is used as input; if both prompt and contexts are provided, prompt is appended to the end of the LLM input
)
await conv_mgr.add_message_pair(
    cid=curr_cid,
    user_message=user_msg,
    assistant_message=AssistantMessageSegment(
        content=[TextPart(text=llm_resp.completion_text)]
    ),
)
```

### Principais métodos

#### `new_conversation`

- **Uso**
  Cria uma nova conversa na sessão atual e muda automaticamente para ela.
- **Argumentos**
  - `unified_msg_origin: str` – No formato `platform_name:message_type:session_id`
  - `platform_id: str | None` – Identificador da plataforma; por padrão, é obtido a partir de `unified_msg_origin`
  - `content: list[dict] | None` – Histórico inicial de mensagens
  - `title: str | None` – Título da conversa
  - `persona_id: str | None` – ID da persona associada
- **Retorno**
  `str` – ID da conversa recém-gerado no formato UUID

#### `switch_conversation`

- **Uso**
  Muda a sessão para uma conversa específica.
- **Argumentos**
  - `unified_msg_origin: str`
  - `conversation_id: str`
- **Retorno**
  `None`

#### `delete_conversation`

- **Uso**
  Exclui uma conversa da sessão; se `conversation_id` for `None`, exclui a conversa atual.
- **Argumentos**
  - `unified_msg_origin: str`
  - `conversation_id: str | None`
- **Retorno**
  `None`

#### `get_curr_conversation_id`

- **Uso**
  Obtém o ID da conversa atualmente em uso pela sessão.
- **Argumentos**
  - `unified_msg_origin: str`
- **Retorno**
  `str | None` – ID da conversa atual; retorna `None` se ela não existir.

#### `get_conversation`

- **Uso**
  Obtém o objeto completo de uma conversa específica; cria-a automaticamente se ela não existir e `create_if_not_exists=True`.
- **Argumentos**
  - `unified_msg_origin: str`
  - `conversation_id: str`
  - `create_if_not_exists: bool = False`
- **Retorno**
  `Conversation | None`

#### `get_conversations`

- **Uso**
  Recupera a lista completa de conversas de um usuário ou de uma plataforma.
- **Argumentos**
  - `unified_msg_origin: str | None` – Quando `None`, não filtra por usuário
  - `platform_id: str | None`
- **Retorno**
  `List[Conversation]`

#### `update_conversation`

- **Uso**
  Atualiza o título, o histórico ou o `persona_id` de uma conversa.
- **Argumentos**
  - `unified_msg_origin: str`
  - `conversation_id: str | None` – Usa a conversa atual quando `None`
  - `history: list[dict] | None`
  - `title: str | None`
  - `persona_id: str | None`
- **Retorno**
  `None`

## Gerenciador de personas

O `PersonaManager` é responsável por carregar, armazenar em cache e fornecer interfaces CRUD unificadas para todas as personas, mantendo a compatibilidade com o formato legado de persona (v3), anterior ao AstrBot 4.x.
Durante a inicialização, ele lê automaticamente todas as personas do banco de dados e gera dados compatíveis com a v3 para permitir o uso contínuo pelo código legado.

```py
persona_mgr = self.context.persona_manager
```

### Principais métodos

#### `get_persona`

- **Uso**
  Obtém os dados de uma persona pelo ID.
- **Argumentos**
  - `persona_id: str` – ID da persona
- **Retorno**
  `Persona` – Dados da persona; retorna None se ela não existir
- **Exceções**
  `ValueError` – Gerada quando a persona não existe

#### `get_all_personas`

- **Uso**
  Recupera todas as personas do banco de dados de uma só vez.
- **Retorno**
  `list[Persona]` – Lista de personas, que pode estar vazia

#### `create_persona`

- **Uso**
  Cria uma nova persona e a grava imediatamente no banco de dados; atualiza automaticamente o cache local em caso de sucesso.
- **Argumentos**
  - `persona_id: str` – Novo ID da persona (único)
  - `system_prompt: str` – Prompt de sistema
  - `begin_dialogs: list[str]` – Opcional; diálogos iniciais (número par de entradas, alternando usuário/assistente)
  - `tools: list[str]` – Opcional; lista de ferramentas permitidas; `None` = todas as ferramentas, `[]` = desabilita todas
- **Retorno**
  `Persona` – Objeto da persona recém-criada
- **Exceções**
  `ValueError` – Se `persona_id` já existir

#### `update_persona`

- **Uso**
  Atualiza quaisquer campos de uma persona existente e sincroniza as alterações com o banco de dados e o cache.
- **Argumentos**
  - `persona_id: str` – ID da persona a atualizar
  - `system_prompt: str` – Opcional; novo prompt de sistema
  - `begin_dialogs: list[str]` – Opcional; novos diálogos iniciais
  - `tools: list[str]` – Opcional; nova lista de ferramentas, com a mesma semântica de `create_persona`
- **Retorno**
  `Persona` – Objeto da persona atualizado
- **Exceções**
  `ValueError` – Se `persona_id` não existir

#### `delete_persona`

- **Uso**
  Exclui a persona especificada e limpa tanto o banco de dados quanto o cache.
- **Argumentos**
  - `persona_id: str` – ID da persona a excluir
- **Exceções**
  `ValueError` – Se `persona_id` não existir

#### `get_default_persona_v3`

- **Uso**
  Obtém a persona padrão (formato v3) a ser usada com base na configuração da sessão atual.
  Usa `DEFAULT_PERSONALITY` como alternativa se a configuração não especificar uma persona ou se a persona especificada não existir.
- **Argumentos**
  - `umo: str | MessageSession | None` – Identificador da sessão, usado para ler a configuração no nível do usuário
- **Retorno**
  `Personality` – Objeto da persona padrão no formato v3

::: details Definição dos tipos Persona / Personality

```py
class Persona(SQLModel, table=True):
    """Persona is a set of instructions for LLMs to follow.

    It can be used to customize the behavior of LLMs.
    """

    __tablename__ = "personas"

    id: int = Field(primary_key=True, sa_column_kwargs={"autoincrement": True})
    persona_id: str = Field(max_length=255, nullable=False)
    system_prompt: str = Field(sa_type=Text, nullable=False)
    begin_dialogs: Optional[list] = Field(default=None, sa_type=JSON)
    """a list of strings, each representing a dialog to start with"""
    tools: Optional[list] = Field(default=None, sa_type=JSON)
    """None means use ALL tools for default, empty list means no tools, otherwise a list of tool names."""
    created_at: datetime = Field(default_factory=lambda: datetime.now(timezone.utc))
    updated_at: datetime = Field(
        default_factory=lambda: datetime.now(timezone.utc),
        sa_column_kwargs={"onupdate": datetime.now(timezone.utc)},
    )

    __table_args__ = (
        UniqueConstraint(
            "persona_id",
            name="uix_persona_id",
        ),
    )


class Personality(TypedDict):
    """LLM Persona class.

    Starting from v4.0.0 and later, it's recommended to use the Persona class above. Additionally, the mood_imitation_dialogs field has been deprecated.
    """

    prompt: str
    name: str
    begin_dialogs: list[str]
    mood_imitation_dialogs: list[str]
    """Mood imitation dialog preset. Deprecated since v4.0.0 and later."""
    tools: list[str] | None
    """Tool list. None means use all tools, empty list means don't use any tools"""
```

:::
