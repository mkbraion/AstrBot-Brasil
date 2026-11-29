# Texto para imagem

> [!TIP]
> Para facilitar o desenvolvimento, você pode usar o [AstrBot Text2Image Playground](https://t2i-playground.astrbot.app/) para editar e testar modelos HTML visualmente pela internet.

## Uso básico

O AstrBot oferece suporte à renderização de texto em imagens.

```python
@filter.command("image")  # Register an /image command that accepts a text parameter.
async def on_aiocqhttp(self, event: AstrMessageEvent, text: str):
    url = await self.text_to_image(
        text
    )  # text_to_image() is a method of the Star class.
    # path = await self.text_to_image(text, return_url = False) # If you want to save the image locally
    yield event.image_result(url)
```

![image](https://files.astrbot.app/docs/source/images/plugin/image-3.png)

## Personalização (baseada em HTML)

Se você considerar que as imagens renderizadas pelo padrão não são esteticamente satisfatórias, poderá usar modelos HTML personalizados para renderizar as imagens.

O AstrBot oferece suporte à renderização de modelos de texto para imagem usando `HTML + Jinja2`.

```py{7}
# Custom Jinja2 template with CSS support
TMPL = """
<div style="font-size: 32px;">
<h1 style="color: black">Todo List</h1>

<ul>
{% for item in items %}
    <li>{{ item }}</li>
{% endfor %}
</div>
"""


@filter.command("todo")
async def custom_t2i_tmpl(self, event: AstrMessageEvent):
    options = {}  # Optionally pass rendering options.
    url = await self.html_render(
        TMPL, {"items": ["Eat", "Sleep", "Play Genshin"]}, options=options
    )  # The second parameter is the data for Jinja2 rendering
    yield event.image_result(url)
```

Resultado:

![image](https://files.astrbot.app/docs/source/images/plugin/fcc2dcb472a91b12899f617477adc5c7.png)

Este é apenas um exemplo simples. Graças aos recursos avançados de HTML e dos renderizadores DOM, você pode criar designs mais complexos e visualmente atraentes. Além disso, o Jinja2 oferece suporte a sintaxe de loops, condicionais e outros recursos para trabalhar com estruturas de dados como listas e dicionários. Você pode aprender mais sobre Jinja2 na internet.

**Opções de renderização de imagem (`options`)**:

Consulte a API de [screenshot](https://playwright.dev/python/docs/api/class-page#page-screenshot) do Playwright.

- `timeout` (float, opcional): duração do tempo limite da captura de tela.
- `type` (Literal["jpeg", "png"], opcional): formato da imagem capturada.
- `quality` (int, opcional): qualidade da imagem; aplicável somente a imagens no formato JPEG.
- `omit_background` (bool, opcional): define se o fundo branco padrão deve ser ocultado, permitindo capturas com transparência. Aplicável somente ao formato PNG.
- `full_page` (bool, opcional): define se a página inteira deve ser capturada, em vez de apenas a área visível. O padrão é True.
- `clip` (dict, opcional): região a ser recortada após a captura de tela. Consulte a API de screenshot do Playwright.
- `animations`: (Literal["allow", "disabled"], opcional): define se as animações CSS podem ser executadas.
- `caret`: (Literal["hide", "initial"], opcional): quando definido como hide, o cursor de texto será ocultado durante a captura. O padrão é hide.
- `scale`: (Literal["css", "device"], opcional): configuração de escala da página. Quando definido como css, a resolução do dispositivo é mapeada individualmente para os pixels CSS, o que pode resultar em capturas menores em telas de alta densidade (high-DPI). Quando definido como device, a escala é baseada nas configurações de escala da tela do dispositivo ou no parâmetro device_scale_factor do Page/Context atual do Playwright.
