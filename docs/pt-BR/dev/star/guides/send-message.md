# Envio de mensagens

## Mensagens passivas

Mensagens passivas são aquelas em que o bot responde de forma reativa às mensagens recebidas.

```python
@filter.command("helloworld")
async def helloworld(self, event: AstrMessageEvent):
    yield event.plain_result("Hello!")
    yield event.plain_result("你好！")

    yield event.image_result("path/to/image.jpg")  # Envia uma imagem
    yield event.image_result(
        "https://example.com/image.jpg"
    )  # Envia uma imagem por URL; deve começar com http ou https
```

## Mensagens ativas

Mensagens ativas são aquelas em que o bot envia mensagens proativamente. Algumas plataformas podem não oferecer suporte ao envio ativo de mensagens.

Para tarefas agendadas ou quando você não quiser enviar mensagens imediatamente, use `event.unified_msg_origin` para obter uma string e armazená-la. Depois, use `self.context.send_message(unified_msg_origin, chains)` para enviar mensagens quando necessário.

```python
from astrbot.api.event import MessageChain


@filter.command("helloworld")
async def helloworld(self, event: AstrMessageEvent):
    umo = event.unified_msg_origin
    message_chain = MessageChain().message("Hello!").file_image("path/to/image.jpg")
    await self.context.send_message(event.unified_msg_origin, message_chain)
```

Com esse recurso, você pode armazenar o `unified_msg_origin` e enviar mensagens quando necessário.

> [!TIP]
> Sobre unified_msg_origin.
> `unified_msg_origin` é uma string que registra o ID exclusivo de uma sessão. O AstrBot a utiliza para identificar a plataforma de mensagens e a sessão às quais ela pertence. Isso permite enviar mensagens para a sessão correta ao usar `send_message`. Para saber mais sobre MessageChain, consulte a próxima seção.

## Mensagens com mídia avançada

O AstrBot oferece suporte ao envio de mensagens com mídia avançada, como imagens, áudio, vídeos etc. Use `MessageChain` para construir as mensagens.

```python
import astrbot.api.message_components as Comp


@filter.command("helloworld")
async def helloworld(self, event: AstrMessageEvent):
    chain = [
        Comp.At(qq=event.get_sender_id()),  # Menciona o remetente da mensagem
        Comp.Plain("Confira esta imagem:"),
        Comp.Image.fromURL("https://example.com/image.jpg"),  # Envia uma imagem por URL
        Comp.Image.fromFileSystem(
            "path/to/image.jpg"
        ),  # Envia uma imagem do sistema de arquivos local
        Comp.Plain("Esta é uma imagem."),
    ]
    yield event.chain_result(chain)
```

O código acima constrói uma `message chain`, que enviará uma mensagem contendo imagens e texto, preservando a ordem dos elementos.

> [!TIP]
> No adaptador de mensagens aiocqhttp, para mensagens do tipo `plain`, o método `strip()` é usado durante o envio para remover espaços e quebras de linha. Você pode adicionar espaços de largura zero (`\u200b`) antes e depois da mensagem para resolver esse problema.

Da mesma forma:

**Arquivo**

```py
Comp.File(file="path/to/file.txt", name="file.txt")  # Não é compatível com algumas plataformas
```

**Gravação de áudio**

```py
path = "path/to/record.wav"  # Atualmente aceita apenas o formato wav; converta os demais formatos por conta própria
Comp.Record(file=path, url=path)
```

**Vídeo**

```py
path = "path/to/video.mp4"
Comp.Video.fromFileSystem(path=path)
Comp.Video.fromURL(url="https://example.com/video.mp4")
```

## Envio de mensagens de vídeo

```python
from astrbot.api.event import filter, AstrMessageEvent


@filter.command("test")
async def test(self, event: AstrMessageEvent):
    from astrbot.api.message_components import Video

    # fromFileSystem exige que o cliente de protocolo do usuário e o bot estejam no mesmo sistema.
    video = Video.fromFileSystem(path="test.mp4")
    # Abordagem mais universal
    video = Video.fromURL(url="https://example.com/video.mp4")
    yield event.chain_result([video])
```

![Envio de mensagens de vídeo](https://files.astrbot.app/docs/source/images/plugin/db93a2bb-671c-4332-b8ba-9a91c35623c2.png)

## Envio de mensagens encaminhadas em grupos

> A maioria das plataformas não oferece suporte a esse tipo de mensagem. Compatibilidade atual: OneBot v11.

Você pode enviar mensagens encaminhadas em grupos da seguinte forma:

```py
from astrbot.api.event import filter, AstrMessageEvent


@filter.command("test")
async def test(self, event: AstrMessageEvent):
    from astrbot.api.message_components import Node, Plain, Image

    node = Node(
        uin=905617992,
        name="Soulter",
        content=[Plain("hi"), Image.fromFileSystem("test.jpg")],
    )
    yield event.chain_result([node])
```

![Envio de mensagens encaminhadas em grupos](https://files.astrbot.app/docs/source/images/plugin/image-4.png)
