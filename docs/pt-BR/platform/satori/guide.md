# Conectar ao protocolo Satori

## Visão geral do protocolo Satori

> Trecho adaptado de: https://satori.chat/introduction.html

Satori é um protocolo unificado de comunicação por chat. Seu objetivo é reduzir as diferenças entre plataformas de mensagens e permitir que desenvolvedores criem aplicações de chat multiplataforma, extensíveis e de alto desempenho com menor custo.

O protocolo recebeu esse nome em referência a [Komeiji Satori](https://satori.js.org), do Touhou Project. A ideia é que o Satori funcione como uma ponte entre plataformas de chat, assim como Komeiji Satori se comunica por telepatia.

A equipe de desenvolvimento do Satori trabalha há bastante tempo com desenvolvimento de bots e conhece os padrões de comunicação de diversas plataformas. Após cerca de quatro anos de desenvolvimento, o Satori conta com um projeto e uma implementação maduros. Atualmente, o projeto oficial oferece adaptadores para mais de 15 plataformas, incluindo serviços de mensagens populares em todo o mundo, como QQ, Discord, WeCom, KOOK e outros.

## 1. Configure o servidor do protocolo

Consulte a documentação de implantação do projeto que implementa o protocolo escolhido.

## 2. Configure o protocolo Satori no AstrBot

1. Abra a WebUI do AstrBot.
2. Clique em `Plataformas`, na barra lateral esquerda.
3. Clique em `Adicionar adaptador`, acima da lista de bots.
4. Selecione `satori`.

Preencha o formulário:

- ID do bot (`id`): por exemplo, `satori` (pode ser qualquer valor).
- Ativado (`enable`): marque esta opção.
- URL base da API Satori (`satori_api_base_url`): `http://localhost:5600/v1` (use a mesma porta da implementação do protocolo).
- Endpoint WebSocket do Satori (`satori_endpoint`): `ws://localhost:5600/v1/events` (use a mesma porta da implementação do protocolo).
- Token do Satori (`satori_token`): preencha conforme as configurações da implementação.

Clique em `Salvar`.
