# Diagnóstico

Esta página apresenta uma lista geral de verificação para diagnosticar problemas no AstrBot. Quando algo der errado, primeiro identifique qual etapa foi afetada e, em seguida, colete os logs relevantes. Isso facilita a reprodução e a investigação dos relatos de problemas.

## Tipos comuns de problemas

- Falhas na inicialização: o processo é encerrado após iniciar, a WebUI fica indisponível ou ocorre uma falha ao carregar o banco de dados ou a configuração.
- Problemas de conexão com plataformas: QQ, OneBot, Telegram, WeCom ou outras plataformas não conseguem se conectar, receber mensagens ou enviá-las.
- Problemas em solicitações ao modelo: as respostas demoram, as solicitações expiram, aparecem erros 429/5xx ou o proxy/endereço-base da API fica indisponível.
- Problemas com plugins ou MCP: a ativação falha, as chamadas de ferramentas não funcionam, as dependências não são instaladas ou um serviço MCP não responde.
- Tarefas lentas ou uso anormal da CPU: mensagens, tarefas proativas ou tarefas agendadas começam, mas só continuam muito tempo depois; ou o processo mantém um uso de CPU excepcionalmente alto.

## Primeiros logs a verificar

Quando a WebUI estiver disponível, abra `Dados e logs → Logs` para visualizar os logs em tempo real. Para alterar os níveis de log do console ou dos arquivos, abra `Configurações → Geral → Logs` e salve as alterações.

Comece pelo log principal do AstrBot:

```text
data/logs/astrbot.log
```

Em implantações com Docker, verifique também os logs do contêiner:

```bash
docker logs <container-name>
```

Se o problema envolver tarefas lentas, uso anormal da CPU ou várias sessões ficando lentas ao mesmo tempo, verifique também os logs de diagnóstico do loop de eventos:

```text
data/logs/event_loop_watchdog.log
data/logs/event_loop_watchdog.log.1
```

O arquivo `event_loop_watchdog.log` é rotacionado para `.1` quando ultrapassa 1 MB.

## Lista geral de verificação

1. Identifique o horário da ocorrência e colete os logs de 1 a 3 minutos antes e depois dela.
2. Verifique o alcance do problema: todas as plataformas, uma plataforma, um grupo, um usuário ou um plugin.
3. Para respostas lentas ou ausentes do modelo, verifique o status do provedor, a chave de API, o endereço-base da API, o proxy, a rede, o tempo limite da solicitação e os logs de novas tentativas.
4. Para problemas com plugins ou MCP, primeiro desative os plugins instalados ou atualizados recentemente; depois, verifique as dependências dos plugins e os logs do serviço MCP.
5. Para problemas de envio de mensagens nas plataformas, verifique se o adaptador está conectado, se as configurações da plataforma estão corretas e se os endereços de callback/WebSocket estão acessíveis.
6. Para tarefas lentas ou uso anormal da CPU, consulte a seção "Diagnóstico de atrasos no loop de eventos" abaixo.

## Diagnóstico de atrasos no loop de eventos

O loop de eventos agenda mensagens, plugins, tarefas agendadas, solicitações aos modelos e chamadas de ferramentas. Se ele for bloqueado por código síncrono, vários recursos podem apresentar atrasos ao mesmo tempo.

Sintomas comuns:

- Os logs param após `ready to request llm provider`, `acquired session lock for llm request` ou um resultado de ferramenta e só continuam muito tempo depois.
- Uma tarefa proativa ou agendada começa, mas uma etapa intermediária demora muito para continuar.
- Várias plataformas ou sessões ficam lentas ao mesmo tempo.
- O uso da CPU permanece em 100%, ou o uso da CPU é baixo, mas as solicitações continuam aguardando um serviço externo.

Se o log principal contiver a seguinte entrada, o loop de eventos sofreu um atraso perceptível no agendamento:

```text
Event loop lag detected: 18.432s (threshold 15.000s).
```

Se o loop de eventos não voltar a ser executado por muito tempo, o AstrBot gravará as pilhas das threads do Python em:

```text
data/logs/event_loop_watchdog.log
```

Ao ler esse arquivo, concentre-se nos quadros do topo da pilha. Indícios úteis geralmente incluem funções de plugins, adaptadores de plataformas, ferramentas MCP, solicitações de rede síncronas, `time.sleep()`, `subprocess.run()` ou loops que consomem muita CPU.

## O que incluir em um relato de problema

Ao abrir um relato de problema, inclua o máximo possível das seguintes informações:

- Horário aproximado da ocorrência e fuso horário.
- Versão do AstrBot, método de implantação (Docker, implantação manual, cliente desktop etc.) e sistema operacional.
- Caminho que acionou o problema: inicialização, conversa normal, conversa em grupo, callback da plataforma, tarefa agendada, ferramenta MCP, recurso de plugin etc.
- Alcance: todas as sessões, uma plataforma, um grupo, um usuário ou um plugin.
- Logs de `data/logs/astrbot.log` referentes a 1 a 3 minutos em torno da ocorrência.
- Se o problema envolver atrasos ou uso anormal da CPU, inclua `data/logs/event_loop_watchdog.log` e `data/logs/event_loop_watchdog.log.1`.
- Em implantações com Docker, inclua a saída correspondente de `docker logs`.
- Lista de plugins instalados e informação sobre se o problema continua acontecendo após desativar plugins de terceiros.

Antes de compartilhar logs, oculte chaves de API, tokens, cookies, conteúdo privado de conversas e outras informações confidenciais.
