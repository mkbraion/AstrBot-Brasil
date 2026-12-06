# Armazenamento de plugins

## Armazenamento KV simples

> [!TIP]
> Requer AstrBot na versão >= 4.9.2.

Os plugins podem usar o armazenamento simples de chave-valor do AstrBot para persistir configurações ou dados temporários. O armazenamento é isolado por plugin, portanto cada plugin possui seu próprio espaço independente.

```py
class Main(star.Star):
    @filter.command("hello")
    async def hello(self, event: AstrMessageEvent):
        """Aloha!"""
        await self.put_kv_data("greeted", True)
        greeted = await self.get_kv_data("greeted", False)
        await self.delete_kv_data("greeted")
```


## Convenção para armazenamento de arquivos grandes

Para manter consistente o tratamento de arquivos grandes, armazene-os em `data/plugin_data/{plugin_name}/`.

Você pode obter o diretório de dados do plugin com:

```py
from pathlib import Path
from astrbot.core.utils.astrbot_path import get_astrbot_data_path

plugin_data_path = (
    Path(get_astrbot_data_path()) / "plugin_data" / self.name
)  # self.name é o nome do plugin; disponível a partir da v4.9.2. Em versões anteriores, especifique o nome do plugin manualmente.
```
