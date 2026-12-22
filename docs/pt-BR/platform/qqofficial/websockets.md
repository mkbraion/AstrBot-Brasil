# Conectar o QQ por meio do QQ Official Bot (WebSocket)

## Tipos básicos de mensagem compatíveis

> Versão v4.19.6.

| Tipo de mensagem | Receber | Enviar | Observações |
| --- | --- | --- | --- |
| Texto | Sim | Sim | |
| Imagem | Sim | Sim | |
| Áudio | Sim | Sim | |
| Vídeo | Sim | Sim | |
| Arquivo | Sim | Sim | |

Envio proativo de mensagens: compatível.

## Criar um bot do QQ no AstrBot com configuração por QR Code em um clique (recomendado)

### Etapas de configuração

1. Na interface Web do AstrBot, clique em `Platforms` na barra lateral esquerda e, em seguida, em `Add Adapter`.
2. Selecione `QQ Official Bot (WebSocket)`.
3. Em `Choose setup method`, selecione `One-click QR setup`, clique em iniciar e leia o QR Code com o aplicativo QQ no celular.
4. Após confirmar a vinculação pelo QR Code, o AstrBot preencherá automaticamente `AppID` e `AppSecret`. Verifique se `Enable` está marcado e clique em `Save`.
5. Na página da plataforma aberta do QQ, clique em `Scan QR Code to Chat`, ao lado do seu bot, e leia o código com o QQ no celular para começar a conversar.

### Uso em conversas de grupo

#### Adicionar a um grupo

Abra a página de perfil do bot do QQ criado (QQ no celular -> Contacts -> guia Bots). A opção `Add to group chat` fica próxima à parte inferior da página. Atualmente, o bot só pode ser adicionado a grupos dos quais você é o proprietário.

#### Definir o escopo de acesso às mensagens e o envio proativo

Nas configurações do grupo no QQ para celular, abra a página de configurações do bot. Recomendamos definir `Messages the bot can access` como `All group messages` e ativar `Allow the bot to proactively speak in the group`.

Com essa configuração, o bot poderá receber todas as mensagens do grupo e enviar mensagens proativamente, como notificações de tarefas agendadas e notificações de plugins.

![Configurações recomendadas para grupos do QQ Official Bot](/qqofficial-group-recommended-config.png)

## Solicitar manualmente um bot do QQ (não recomendado)

### Solicitar um bot

> [!WARNING]
> 1. Atualmente, o QQ Official Bot exige uma lista de permissões de IP.
> 2. São compatíveis conversas em grupo, conversas privadas, conversas em canais e mensagens privadas de canais.

Acesse [QQ Official Bot](https://q.qq.com) e entre na sua conta.

Crie um bot, preencha o nome, a descrição e o avatar e envie a solicitação para análise. Após a aprovação na verificação de segurança, a criação estará concluída.

Abra o bot criado para acessar a página de gerenciamento:

![Imagem](https://files.astrbot.app/docs/source/images/qqofficial/image.png)

### Permitir o bot em canais, grupos e conversas privadas

Abra `Sandbox Configuration` para configurar um canal de teste, um grupo do QQ ou uma conversa privada do QQ (até 20 membros).

Em seguida, configure os grupos do QQ, as contas do QQ para conversas privadas e os canais do QQ conforme necessário.

![Imagem](https://files.astrbot.app/docs/source/images/qqofficial/image-1.png)

### Obter `appid` e `secret`

Depois de adicionar o bot aos locais desejados, abra `Development -> Development Settings` e copie `appid` e `secret`.

Se você usar a opção `One-click QR setup` da interface Web do AstrBot, poderá pular esta etapa. O AstrBot preencherá `appid` e `secret` automaticamente após a vinculação por QR Code.

### Adicionar IP à lista de permissões

Abra `Development -> Development Settings`, localize a lista de permissões de IP e adicione o IP do seu servidor.

![Imagem](https://files.astrbot.app/docs/source/images/qqofficial/image-3.png)

> [!TIP]
> Se você não souber o IP do servidor, execute `curl ifconfig.me` ou consulte [ip138.com](https://ip138.com/).
>
> Em ambientes NAT sem IP público, o IP observado pode mudar de acordo com a operadora. Se necessário, use um proxy ou túnel.

### Configurar no AstrBot

1. Abra o painel do AstrBot.
2. Clique em `Platforms` na barra lateral esquerda.
3. Clique em `Add Adapter`.
4. Selecione `qq_official`.

Recomendação: use `One-click QR setup`.

1. Em `Choose setup method`, selecione `One-click QR setup`.
2. Clique em iniciar, leia o QR Code com o QQ no celular e confirme a vinculação.
3. Aguarde até que a página indique que a vinculação foi concluída. O AstrBot preencherá `appid` e `secret` automaticamente.
4. Ajuste `ID`, `Enable group/C2C message list`, `Enable guild direct message` e as demais opções conforme necessário. Em seguida, clique em `Save`.

Se a configuração por QR Code não estiver disponível, escolha `Manual setup` e preencha:

- ID (`id`): qualquer identificador exclusivo.
- Ativado (`enable`): marcado.
- `appid`: obtido na plataforma QQ Official Bot.
- `secret`: obtido na plataforma QQ Official Bot.
- Ativar lista de mensagens de grupo/C2C (`enable_group_c2c`): mantenha ativado se precisar receber mensagens privadas do QQ pela lista de mensagens.
- Ativar mensagens diretas de guildas (`enable_guild_direct_message`): mantenha ativado se precisar receber mensagens diretas de guildas.

Clique em `Save`.
