# Conectando ao Mattermost

O adaptador do Mattermost conecta-se ao seu servidor Mattermost por meio de um Bot Token e de uma conexão WebSocket. Após concluir as duas etapas abaixo, o AstrBot poderá enviar e receber mensagens em canais e conversas diretas do Mattermost.

## Criar o adaptador de plataforma Mattermost no AstrBot

Acesse a página **Plataformas**, clique em **Adicionar adaptador** e escolha **Mattermost**.

Na página de configuração, habilite o adaptador e preencha os campos:

- `Mattermost URL`: URL do seu servidor Mattermost, por exemplo, `https://chat.example.com`.
- `Mattermost Bot Token`: token de acesso gerado após criar uma conta de bot no Mattermost.
- `Mattermost Reconnect Delay`: intervalo que o AstrBot aguarda antes de tentar se reconectar após uma desconexão do WebSocket. O valor padrão é `5`.

Em seguida, clique em **Salvar**.

## Implantar o Mattermost

Se você ainda não possui um servidor Mattermost, utilize o repositório oficial do Mattermost para Docker Compose:

- Documentação oficial: https://docs.mattermost.com/deployment-guide/server/containers/install-docker.html
- Repositório oficial: https://github.com/mattermost/docker

O fluxo rápido atualmente recomendado pelo Mattermost é:

```bash
git clone https://github.com/mattermost/docker
cd docker
cp env.example .env
```

Depois, atualize pelo menos os seguintes valores no arquivo `.env`:

- `DOMAIN`
- `MATTERMOST_IMAGE_TAG`
- Também é recomendável configurar `MM_SUPPORTSETTINGS_SUPPORTEMAIL`.

Crie os diretórios de dados e ajuste as permissões:

```bash
mkdir -p ./volumes/app/mattermost/{config,data,logs,plugins,client/plugins,bleve-indexes}
sudo chown -R 2000:2000 ./volumes/app/mattermost
```

Escolha um dos modos de inicialização:

Sem o NGINX incluído:

```bash
docker compose -f docker-compose.yml -f docker-compose.without-nginx.yml up -d
```

Com o NGINX incluído:

```bash
docker compose -f docker-compose.yml -f docker-compose.nginx.yml up -d
```

URLs de acesso:

- Sem NGINX: `http://seu-dominio:8065`
- Com NGINX: `https://seu-dominio`

> [!TIP]
> Atualmente, o Mattermost informa que o suporte a Docker em produção é exclusivo para Linux. macOS e Windows são mais indicados para desenvolvimento ou testes.

## Criar um bot no Mattermost

### 1. Habilitar a criação de contas de bot

Abra o console do sistema Mattermost:

`System Console > Integrations > Bot Accounts`

Habilite a opção `Enable Bot Account Creation`.

### 2. Criar a conta do bot

Acesse:

`Product menu > Integrations > Bot Accounts`

Clique em `Add Bot Account` e preencha os campos:

- `Username`
- `Display Name`
- `Description`

Após a criação, copie o Bot Token gerado. Ele será exibido apenas uma vez. Cole-o no campo `Mattermost Bot Token` do AstrBot.

### 3. Adicionar o bot a um canal

Adicione o bot ao canal em que o AstrBot deverá atuar. Caso contrário, o bot não conseguirá receber e enviar mensagens corretamente nesse canal.

## Como preencher a Mattermost URL

O campo `Mattermost URL` deve conter o endereço externo do seu servidor Mattermost, sem uma barra no final. Por exemplo:

```text
https://chat.example.com
```

Se estiver apenas fazendo testes localmente, você também poderá usar:

```text
http://127.0.0.1:8065
```

Se o AstrBot e o Mattermost estiverem em contêineres, prefira um endereço acessível a partir do contêiner do AstrBot, como o nome do serviço Mattermost na mesma rede Docker.

## Iniciar e verificar

Após salvar a configuração do adaptador de plataforma no AstrBot:

1. Verifique se os registros do AstrBot não apresentam erros de autenticação no Mattermost ou de conexão WebSocket.
2. Envie uma mensagem em um canal ao qual o bot tenha sido adicionado ou envie uma mensagem direta ao bot.
3. Se o AstrBot responder normalmente, a integração está funcionando.

## Problemas comuns

### Erros de token inválido

As causas mais comuns são:

- Você copiou um token de usuário em vez do token do bot.
- O token contém espaços extras.
- A conta do bot foi excluída ou o token foi gerado novamente.

### Conectado, mas nenhuma mensagem dos canais é recebida

Verifique primeiro:

- Se o bot foi adicionado ao canal desejado.
- Se o valor de `Mattermost URL` aponta para um endereço que o AstrBot realmente consegue acessar.
- Se o proxy reverso do Mattermost encaminha corretamente o tráfego WebSocket.

### O Mattermost abre no navegador, mas o AstrBot não consegue se conectar

Se o AstrBot estiver em um contêiner e o campo `Mattermost URL` estiver configurado como `localhost` ou `127.0.0.1`, o AstrBot tentará se conectar a si próprio, em vez de acessar o serviço Mattermost. Nesse caso, altere o endereço para outro que possa ser acessado dentro da rede Docker.
