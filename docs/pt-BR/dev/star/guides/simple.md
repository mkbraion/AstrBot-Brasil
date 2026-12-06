# Exemplo mínimo

O arquivo `main.py` no modelo de plugin é uma implementação mínima de um plugin.

```python
from astrbot.api.event import filter, AstrMessageEvent, MessageEventResult
from astrbot.api.star import Context, Star
from astrbot.api import logger  # Use a interface de registro de logs fornecida pelo AstrBot


class MyPlugin(Star):
    def __init__(self, context: Context):
        super().__init__(context)

    # Decorador para registrar um comando. O nome do comando é "helloworld". Após o registro, enviar `/helloworld` acionará este comando e responderá com `Hello, {user_name}!`
    @filter.command("helloworld")
    async def helloworld(self, event: AstrMessageEvent):
        """Este é um comando de olá mundo"""  # Esta é a descrição do manipulador, que será interpretada para ajudar os usuários a entender a funcionalidade do plugin. É altamente recomendável fornecê-la.
        user_name = event.get_sender_name()
        message_str = event.message_str  # Obtém o conteúdo de texto simples da mensagem
        logger.info("Hello world command triggered!")
        yield event.plain_result(f"Hello, {user_name}!")  # Envia uma mensagem de texto simples

    async def terminate(self):
        """Implementação opcional da função terminate, chamada quando o plugin é desinstalado/desativado."""
```

Explicação:

- Os plugins devem herdar da classe `Star`.
- A classe `Context` é usada para a interação do plugin com o AstrBot Core, permitindo chamar várias APIs fornecidas pelo AstrBot Core.
- Funções manipuladoras específicas são definidas dentro da classe do plugin, como a função `helloworld` neste exemplo.
- `AstrMessageEvent` é o objeto de evento de mensagem do AstrBot, que armazena informações sobre o remetente, o conteúdo da mensagem etc.
- `AstrBotMessage` é o objeto de mensagem do AstrBot, que armazena o conteúdo específico das mensagens entregues pela plataforma de mensagens. Ele pode ser acessado por meio de `event.message_obj`.

> [!TIP]
>
> Os manipuladores devem ser registrados dentro da classe do plugin, e os dois primeiros parâmetros devem ser `self` e `event`. Se o arquivo ficar muito longo, você pode escrever serviços externamente e chamá-los a partir do manipulador.
>
> O arquivo que contém a classe do plugin deve se chamar `main.py`.

Todas as funções manipuladoras devem ser escritas dentro da classe do plugin. Para manter o conteúdo conciso, nas seções seguintes podemos omitir a definição da classe do plugin.
