# Conectar o QQ por meio do QQ Official Bot (Webhook)

> [!WARNING]
> 1. Atualmente, o QQ Official Bot exige uma lista de permissões de IP.
> 2. O modo Webhook requer um servidor com IP público, um domínio e acesso por HTTPS.
> 3. São compatíveis conversas em grupo, conversas privadas, conversas em canais e mensagens privadas de canais.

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
2. Selecione `QQ Official Bot (Webhook)`.
3. Em `Choose setup method`, selecione `One-click QR setup`, clique em iniciar e leia o QR Code com o aplicativo QQ no celular.
4. Depois de confirmar a vinculação pelo QR Code, clique em `Save`.
5. Configure o DNS e um proxy reverso para o servidor, encaminhando as solicitações HTTPS para a porta `6185` do AstrBot.
6. Volte à página de gerenciamento do bot na plataforma aberta do QQ, acesse `Development -> Callback Configuration` e informe a URL de callback Webhook gerada pelo AstrBot.
7. Selecione os eventos de callback necessários. Para receber todas as mensagens dos grupos, confirme que o evento de grupo `GROUP_MESSAGE_CREATE` está selecionado.
8. Salve a configuração de callback e reinicie o AstrBot.

> [!TIP]
> Com o `Unified Webhook Mode`, o AstrBot gera automaticamente uma URL exclusiva para o callback Webhook. Você pode encontrá-la em `Data & Logs → Logs` ou selecionar o bot em `Platforms` e clicar em `View Webhook URL`.

![Unified Webhook Mode](https://files.astrbot.app/docs/source/images/use/unified-webhook.png)

### Uso em conversas de grupo

#### Adicionar a um grupo

Abra a página de perfil do bot do QQ criado (QQ no celular -> Contacts -> guia Bots). A opção `Add to group chat` fica próxima à parte inferior da página. Atualmente, o bot só pode ser adicionado a grupos dos quais você é o proprietário.

#### Definir o escopo de acesso às mensagens e o envio proativo

Nas configurações do grupo no QQ para celular, abra a página de configurações do bot. Recomendamos definir `Messages the bot can access` como `All group messages` e ativar `Allow the bot to proactively speak in the group`.

Com essa configuração, o bot poderá receber todas as mensagens do grupo e enviar mensagens proativamente, como notificações de tarefas agendadas e notificações de plugins.

O modo Webhook também exige que o evento de grupo `GROUP_MESSAGE_CREATE` esteja selecionado na configuração de callbacks da plataforma aberta do QQ. Caso contrário, o AstrBot não receberá os eventos completos de mensagens do grupo.

![Configurações recomendadas para grupos do QQ Official Bot](/qqofficial-group-recommended-config.png)

## Solicitar manualmente um bot do QQ (não recomendado)

### Solicitar um bot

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
4. Selecione `QQ Official Bot (Webhook)`.

Recomendação: use `One-click QR setup`.

1. Em `Choose setup method`, selecione `One-click QR setup`.
2. Clique em iniciar, leia o QR Code com o QQ no celular e confirme a vinculação.
3. Aguarde até que a página indique que a vinculação foi concluída. O AstrBot preencherá `appid` e `secret` automaticamente.
4. Mantenha `Unified Webhook Mode` ativado, ajuste `ID` e as demais opções conforme necessário e clique em `Save`.

Se a configuração por QR Code não estiver disponível, escolha `Manual setup` e preencha:

- ID (`id`): qualquer identificador exclusivo.
- Ativado (`enable`): marcado.
- `appid`: obtido na plataforma QQ Official Bot.
- `secret`: obtido na plataforma QQ Official Bot.
- Unified Webhook Mode (`unified_webhook_mode`): mantenha ativado.

Clique em `Save`.

### Configurar o proxy reverso

Depois de salvar, configure o DNS e o proxy reverso do servidor. Encaminhe as solicitações para a porta `6185` do AstrBot. Se `Unified Webhook Mode` estiver desativado, encaminhe as solicitações para a porta configurada na etapa anterior.

A URL de callback Webhook precisa estar acessível pela internet pública a partir da plataforma aberta do QQ e deve usar HTTPS.

### Configurar a URL e os eventos de callback

Abra `Development -> Callback Configuration`.

Depois que você salvar o bot no AstrBot, ele gerará uma URL exclusiva para o callback Webhook. Você pode encontrá-la em `Data & Logs → Logs` ou selecionar o bot em `Platforms` e clicar em `View Webhook URL`.

Use essa URL como endereço da solicitação.

Em seguida, adicione os eventos de callback. Para receber todas as mensagens dos grupos, selecione o evento de grupo `GROUP_MESSAGE_CREATE`. Selecione também os eventos de conversas privadas, eventos de canais e outros eventos conforme necessário.

![Imagem](https://files.astrbot.app/docs/source/images/webhook/image.png)

Depois de preencher os campos, tire o foco da caixa de entrada para acionar a validação. Se a validação for aprovada, o botão de confirmação à direita ficará disponível.

Em seguida, reinicie o AstrBot.

## Apêndice: configurar o proxy reverso

Se você ainda não tem experiência com proxy reverso, recomendamos o Caddy:

1. Instalar o Caddy: <https://caddy2.dengxiaolong.com/docs/install>
2. Configurar o proxy reverso: <https://caddy2.dengxiaolong.com/docs/quick-starts/reverse-proxy>

O Caddy pode obter certificados TLS automaticamente para o acesso via Webhook.
