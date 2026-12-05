
# Controle de sessão

> Versão 3.4.36 ou superior

Por que precisamos de controle de sessão? Considere um plugin de jogo de encadeamento de provérbios chineses no qual um usuário ou grupo precisa manter várias conversas com o bot, em vez de executar um único comando. É nesse cenário que o controle de sessão se torna necessário.

```txt
Usuário: /idiom-chain
Bot: Envie um provérbio
Usuário: Um cavalo toma a dianteira (一马当先)
Bot: Previsão (先见之明)
Usuário: Observação aguçada (明察秋毫)
...
```

O AstrBot oferece funcionalidade de controle de sessão pronta para uso.

Importações:

```py
import astrbot.api.message_components as Comp
from astrbot.core.utils.session_waiter import (
    session_waiter,
    SessionController,
)
```

O código dentro do manipulador pode ser escrito da seguinte forma:

```python
from astrbot.api.event import filter, AstrMessageEvent


@filter.command("idiom-chain")
async def handle_empty_mention(self, event: AstrMessageEvent):
    """Implementação do jogo de encadeamento de provérbios."""
    try:
        yield event.plain_result("Envie um provérbio~")

        # Como usar o controlador de sessão
        @session_waiter(
            timeout=60, record_history_chains=False
        )  # Registra um controlador de sessão com tempo limite de 60 segundos, sem registrar o histórico de mensagens
        async def empty_mention_waiter(
            controller: SessionController, event: AstrMessageEvent
        ):
            idiom = (
                event.message_str
            )  # O provérbio enviado pelo usuário, por exemplo, "um cavalo toma a dianteira"

            if (
                idiom == "exit"
            ):  # Se o usuário quiser sair do jogo digitando "exit"
                await event.send(event.plain_result("Você saiu do jogo de encadeamento de provérbios~"))
                controller.stop()  # Interrompe o controlador de sessão, encerrando-a imediatamente.
                return

            if len(idiom) != 4:  # Se a entrada do usuário não for um provérbio de 4 caracteres
                await event.send(
                    event.plain_result("O provérbio deve ter quatro caracteres~")
                )  # Envia uma resposta; não é possível usar yield
                return
                # Sai do método atual sem executar a lógica seguinte, mas a sessão não é interrompida; a próxima entrada do usuário ainda será processada pela sessão atual

            # ...
            message_result = event.make_result()
            message_result.chain = [
                Comp.Plain("Previsão")
            ]  # import astrbot.api.message_components as Comp
            await event.send(message_result)  # Envia uma resposta; não é possível usar yield

            controller.keep(
                timeout=60, reset_timeout=True
            )  # Redefine o tempo limite para 60 s. Se não for redefinido, a contagem regressiva anterior continuará.

            # controller.stop() # Interrompe o controlador de sessão, encerrando-a imediatamente.
            # Se o histórico de mensagens estiver sendo registrado, você poderá recuperá-lo por meio de controller.get_history_chains()

        try:
            await empty_mention_waiter(event)
        except (
            TimeoutError
        ) as _:  # Quando ocorre um tempo limite, o controlador de sessão lança TimeoutError
            yield event.plain_result("Seu tempo expirou!")
        except Exception as e:
            yield event.plain_result(
                "Ocorreu um erro. Entre em contato com o administrador: " + str(e)
            )
        finally:
            event.stop_event()
    except Exception as e:
        logger.error("Erro em handle_empty_mention: " + str(e))
```

Depois que o controlador de sessão é ativado, as mensagens enviadas posteriormente por esse remetente serão processadas primeiro pela função `empty_mention_waiter` definida acima, até que o controlador de sessão seja interrompido ou o tempo limite seja atingido.

## SessionController

Usado por desenvolvedores para controlar se uma sessão deve ser encerrada e para recuperar cadeias do histórico de mensagens.

- `keep()`: mantém esta sessão ativa.
  - `timeout` (float): obrigatório. Duração do tempo limite da sessão.
  - `reset_timeout` (bool): quando definido como `True`, redefine o tempo limite; `timeout` deve ser maior que 0. Se for menor ou igual a 0, a sessão será encerrada imediatamente. Quando definido como `False`, mantém o tempo limite original; o novo tempo limite será igual ao tempo restante mais `timeout` (e poderá ser menor que 0).
- `stop()`: encerra esta sessão.
- `get_history_chains() -> List[List[Comp.BaseMessageComponent]]`: recupera as cadeias do histórico de mensagens.

## Filtro de ID de sessão personalizado

Por padrão, o controlador de sessão do AstrBot usa `sender_id` (o ID do remetente) como identificador para distinguir sessões diferentes. Se você quiser tratar um grupo inteiro como uma única sessão, será necessário personalizar o filtro de ID da sessão.

```py
import astrbot.api.message_components as Comp
from astrbot.core.utils.session_waiter import (
    session_waiter,
    SessionFilter,
    SessionController,
)


# Usando o manipulador definido anteriormente
# ...
class CustomFilter(SessionFilter):
    def filter(self, event: AstrMessageEvent) -> str:
        return (
            event.get_group_id() if event.get_group_id() else event.unified_msg_origin
        )


await empty_mention_waiter(
    event, session_filter=CustomFilter()
)  # Passe session_filter aqui
# ...
```

Após essa configuração, quando um usuário de um grupo enviar uma mensagem, o controlador de sessão tratará o grupo inteiro como uma única sessão, e as mensagens dos demais usuários desse grupo também serão consideradas parte da mesma sessão.

Você pode até usar esse recurso para habilitar atividades em equipe dentro de grupos!
