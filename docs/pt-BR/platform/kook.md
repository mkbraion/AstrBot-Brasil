# Conectar ao KOOK

## Tipos de mensagem compatíveis

> Versão v4.19.2

| Tipo de mensagem | Receber | Enviar | Observações |
| --------------- | ------- | ------ | ----------- |
| Texto | Sim | Sim | Compatível com a sintaxe oficial de [kmarkdown] |
| Imagem | Sim | Sim | Aceita links externos; somente `jpeg`, `gif` e `png` |
| Áudio | Sim | Sim | Aceita links externos |
| Vídeo | Sim | Sim | Aceita links externos; somente `mp4` e `mov` |
| Arquivo | Sim | Sim | Aceita links externos |
| Cartão (JSON) | Sim | Sim | Consulte [Documentação do Kook — mensagens em cartão] |

Envio proativo de mensagens: compatível  
Modo de recebimento de mensagens: WebSocket

## Criar um bot no Kook

1. Acesse o [Centro de Desenvolvedores do Kook] e siga estas etapas:
2. Entre na sua conta e conclua a verificação de identidade.
3. Clique em **Create Application** (Criar aplicativo) e personalize o apelido do seu bot.
4. Abra o painel do aplicativo, selecione o módulo **Bot** e habilite o **modo de conexão WebSocket**. Salve o **Token** gerado: você precisará dele na configuração do AstrBot.
5. Na página **Bot**, na barra lateral esquerda, clique em **Invite Link** (Link de convite) e configure as permissões do cargo. Recomendamos conceder todas as permissões para garantir o funcionamento de todos os recursos.
6. Copie o link de convite, abra-o no navegador e adicione o bot ao servidor desejado.

   ![Imagem ilustrativa do Kook](https://files.astrbot.app/docs/source/images/kook/image-1.png)

## Configurar no AstrBot

1. Acesse o painel de gerenciamento do AstrBot.
2. Clique em **Plataformas**, na barra lateral esquerda.
3. Clique em `Add Adapter` (Adicionar adaptador), acima da lista de bots.
4. Selecione o adaptador `kook`.
5. Preencha os campos de configuração:
   - ID (`id`): qualquer nome que permita identificar esta instância.
   - Habilitado (`enable`): marque a caixa de seleção.
   - Bot Token: cole o Token gerado no [Centro de Desenvolvedores do Kook].

6. Depois de preencher os campos, clique em **Save** (Salvar).
7. Por fim, em um canal do servidor Kook (crie um, caso ainda não exista), mencione o bot com @ e envie `/sid`. Se o bot responder, a configuração foi concluída com sucesso.

[Centro de Desenvolvedores do Kook]: https://developer.kookapp.cn/app
[kmarkdown]: https://developer.kookapp.cn/doc/kmarkdown
[Documentação do Kook — mensagens em cartão]: https://developer.kookapp.cn/doc/cardmessage
