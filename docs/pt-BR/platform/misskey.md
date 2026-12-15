# Conectar à plataforma Misskey

> [!WARNING]
>
> 1. Antes de implantar um bot em uma instância Misskey que você não administra, recomendamos consultar as regras da instância ou obter autorização da equipe de administração ou moderação. Após a implantação, habilite o identificador `Bot` na conta do bot.
> 2. É estritamente proibido utilizar este projeto para fins ilegais. Se você pretende usar o AstrBot em atividades ou setores ilegais, nos opomos expressamente e não autorizamos esse uso.

## Criar o adaptador da plataforma Misskey no AstrBot

Abra **Plataformas** na WebUI, clique em **Adicionar adaptador**, selecione **Misskey** e preencha os dados de conexão descritos abaixo. Ao terminar, clique em **Salvar**.

## Configurar as opções do adaptador

Na página de configuração do adaptador Misskey do AstrBot, informe os dados de conexão da instância e ajuste o comportamento do adaptador.

::: tip Observação
Antes de salvar, não se esqueça de clicar em **Habilitar** para ativar o adaptador da plataforma Misskey.
:::

As próximas seções explicam como obter as informações de conexão necessárias.

## URL da instância Misskey

Informe o endereço da interface web da instância Misskey na qual está a conta do bot, usando o formato de domínio padrão. Exemplo: `https://misskey.example`.

## Obter o token de acesso da conta do bot

1. Abra a interface web do Misskey e, no menu lateral, acesse **Configurações > Serviços conectados**.

![Abrir a página de serviços conectados do Misskey](https://files.astrbot.app/docs/source/images/misskey/pat-1.png)

2. Clique em **Gerar token de acesso** para criar um token para a conta.

![Gerar token da conta Misskey](https://files.astrbot.app/docs/source/images/misskey/pat-2.png)

3. Na página de configuração do token, informe um nome para identificá-lo, por exemplo, `AstrBot`.

4. Configure as permissões necessárias para que o bot possa interagir com a instância Misskey.

::: tip Observação
Se algum plugin de terceiros do AstrBot exigir permissões adicionais, consulte a documentação desse plugin e adicione as permissões correspondentes. Se você confiar plenamente no ambiente em que o bot será executado, poderá habilitar temporariamente todas as permissões para facilitar a depuração. Ainda assim, recomendamos limitar as permissões do bot em produção.
:::

![Configurar as permissões do token de acesso](https://files.astrbot.app/docs/source/images/misskey/pat-3.png)

**Permissões necessárias por padrão**

| Permissão | Descrição | Finalidade |
|---|---|---|
| Ler informações da conta | Consultar informações básicas da conta | Obter os dados e o ID da própria conta do bot |
| Criar ou excluir publicações | Criar, editar e excluir o conteúdo das publicações | Responder a mensagens e publicar conteúdo |
| Criar ou excluir mensagens | Criar, editar e excluir mensagens diretas | Gerenciar conversas por mensagem direta |
| Visualizar notificações | Receber notificações e lembretes do sistema | Obter menções, respostas e outras notificações |
| Visualizar mensagens | Ler mensagens diretas e o histórico de conversas | Receber e processar mensagens diretas dos usuários |
| Visualizar reações | Consultar respostas e reações às publicações | Processar as interações dos usuários com as mensagens do bot |

5. Depois de configurar as permissões, clique em **Concluído** para visualizar o token de acesso da conta. Copie o token e cole-o no campo **Token de acesso** da página de configuração do AstrBot.

![Visualizar o token da conta](https://files.astrbot.app/docs/source/images/misskey/pat-4.png)

## Visibilidade padrão das publicações

Define a visibilidade padrão das publicações feitas pelo bot.

| Valor | Descrição |
|---|---|
| `public` | Qualquer pessoa pode visualizar as publicações do bot. |
| `home` | As publicações do bot aparecem na linha do tempo inicial da instância. |
| `followers` | Somente quem segue a conta do bot pode ver suas publicações na linha do tempo inicial. |

## Somente local (não federar)

Quando esta opção está habilitada, as publicações enviadas pelo bot não participam da federação do Fediverse. Isso é útil quando você deseja manter e distribuir as publicações do bot apenas dentro da sua própria instância.

## Habilitar respostas a mensagens do Chat

::: tip Observação
O recurso **Chat** do Misskey não é compatível com todas as versões derivadas (*forks*) do Misskey e não permite comunicação federada entre instâncias.

O suporte ao componente **Chat** foi adicionado ao Misskey na versão `v2025.4.0`. Esse recurso está disponível somente na interface web do Misskey e não conta com bom suporte em aplicativos de terceiros.
:::

Esta opção vem habilitada por padrão. Quando ativa, o bot responde às mensagens privadas enviadas pelos usuários no Chat do Misskey.

## Histórico de conversas

O histórico de conversas individuais dos usuários, tanto no Chat quanto nas publicações, fica disponível na WebUI do AstrBot em **Dados e logs** -> **Conversas**. As conversas do Chat usam `chat:UserID` como ID da sessão; as publicações tradicionais usam `note:UserID`.

::: tip Onde encontrar o UserID de um usuário do Misskey?
O ID pode ser encontrado na seção **Raw** da página de perfil do usuário. O `UserID` é o identificador exclusivo de cada usuário dentro de uma mesma instância Misskey.
:::

![UserID](https://files.astrbot.app/docs/source/images/misskey/userid.png)

## Testar a conexão

Depois de concluir a configuração e habilitar o adaptador, acesse o Misskey, crie uma publicação e mencione o bot (`@menção`). Se a conta do bot responder, a configuração está funcionando.

![Exemplo de demonstração](https://files.astrbot.app/docs/source/images/misskey/demo.png)

## Observações adicionais

Recomendamos habilitar o identificador `Bot` nas contas de bots. Isso ajuda a respeitar as regras e os limites de requisições de cada instância Misskey, além de facilitar a identificação e o gerenciamento do uso de bots pelas equipes responsáveis.

**Como habilitar**

Nas configurações avançadas da página de perfil da conta do bot, ative a opção **Esta é uma conta de bot**.

![Esta é uma conta de bot](https://files.astrbot.app/docs/source/images/misskey/botset.png)
