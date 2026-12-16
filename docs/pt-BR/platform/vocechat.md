# Conectar ao VoceChat

> [!TIP]
> O AstrBot não inclui esse adaptador por padrão. Instale o plugin [astrbot_plugin_vocechat](https://github.com/HikariFroya/astrbot_plugin_vocechat), desenvolvido por [HikariFroya](https://github.com/HikariFroya).

> [!WARNING]
> Esse adaptador é mantido pela comunidade e não conta com manutenção oficial da equipe do AstrBot.

## Implantar o VoceChat

O VoceChat é uma plataforma de mensagens instantâneas de código aberto, com implantação simples em várias plataformas.

Consulte os métodos de implantação no [site oficial do VoceChat](https://voce.chat/en-US).

## Instalar o `astrbot_plugin_vocechat`

Na WebUI do AstrBot, acesse `Extensions → Plugins → AstrBot Plugin Market`, pesquise por `astrbot_plugin_vocechat` e instale o plugin.

Após a instalação, acesse `Platforms` -> `Add Adapter` -> `VoceChat`.
Se o VoceChat não aparecer, reinicie o AstrBot ou verifique se o plugin foi instalado corretamente.

Ative o adaptador na janela de configuração.

## Configuração

- `vocechat_server_url` (obrigatório): URL completa do servidor VoceChat, por exemplo, `http://localhost:3009` ou `https://seu.dominio.vocechat` (sem `/` no final).
- `api_key` (obrigatório): chave de API gerada para a conta do bot no VoceChat.
- `webhook_path` (padrão recomendado/personalizável): caminho do webhook usado pelo AstrBot para receber mensagens do VoceChat, por exemplo, `/vocechat_webhook`.
- `webhook_listen_host` (geralmente `0.0.0.0`): endereço de escuta do servidor de webhook do AstrBot.
- `webhook_port` (obrigatório): porta de escuta do servidor de webhook do AstrBot, por exemplo, `8080`.
- `get_user_nickname_from_api` (booleano, padrão `true`): obtém o apelido do usuário por meio da API do VoceChat.
- `send_plain_as_markdown` (booleano, padrão `false`): envia texto simples no formato Markdown.
- `default_bot_self_uid` (obrigatório): UID da conta do bot no VoceChat.

Depois de configurar, clique em Save e faça um teste no VoceChat.

## Relato de problemas

Se necessário, relate problemas nos seguintes canais:

- Repositório do plugin: <https://github.com/HikariFroya/astrbot_plugin_vocechat/issues>
- Repositório do AstrBot: <https://github.com/AstrBotDevs/AstrBot/issues/new?template=bug-report.yml>
