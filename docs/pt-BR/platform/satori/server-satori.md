# Conectar ao server-satori (Koishi)

> [!TIP]
> `server-satori` é um plugin do Koishi que disponibiliza o Koishi como servidor Satori. Assim, o AstrBot pode se conectar ao Koishi por meio do protocolo Satori.

## Preparação

Verifique se você já tem uma instância do Koishi em execução.

Se ainda não tiver, consulte primeiro a documentação oficial:

- Guia inicial do Koishi: <https://koishi.chat/zh-CN/manual/starter/windows.html>
- Comunidade do Koishi: <https://koishi.chat/zh-CN/about/contact.html>

## Ative o `server-satori` no Koishi

1. Abra o painel de administração do Koishi.
2. Acesse `Plugin Config`.
3. Instale e ative `server-satori` (normalmente, as configurações padrão funcionam).

Depois de ativado, o `server-satori` disponibiliza a API Satori no caminho `/satori`.

![image](https://files.astrbot.app/docs/source/images/satori/2025-09-07_17-14-55.png)

## Configure o adaptador Satori no AstrBot

1. Abra o painel do AstrBot.
2. Clique em `Plataformas`.
3. Clique em `Adicionar adaptador`.
4. Selecione `satori`.

Preencha os campos:

- ID do bot (`id`): `server-satori`
- Ativado (`enable`): marcado
- Endpoint da API Satori (`satori_api_base_url`): `http://localhost:5140/satori/v1`
- Endpoint WebSocket do Satori (`satori_endpoint`): `ws://localhost:5140/satori/v1/events`
- Token do Satori (`satori_token`): geralmente pode ficar vazio, a menos que tenha sido configurado no Koishi

> [!NOTE]
> - A porta padrão do Koishi é `5140`.
> - O caminho padrão do `server-satori` é `/satori`.
> - Portanto, o endereço completo da API é `http://localhost:5140/satori/v1`.
> - Se sua instância do Koishi usar outro host, porta ou caminho, ajuste os endereços conforme necessário.

![image](https://files.astrbot.app/docs/source/images/satori/2025-10-10_16-16-25.png)

Clique em `Salvar`.

## Concluído

Agora o AstrBot deve estar conectado ao Koishi por meio do `server-satori`.

Para testar, envie um comando do AstrBot (por exemplo, `/help`) no ambiente de testes do Koishi.

![image](https://files.astrbot.app/docs/source/images/satori/2025-09-07_17-19-04.png)

## Solução de problemas

Se a conexão falhar, verifique se:

1. O Koishi está em execução.
2. O `server-satori` está instalado e ativado.
3. A porta e o caminho estão configurados corretamente.
4. O firewall não está bloqueando as portas necessárias.
