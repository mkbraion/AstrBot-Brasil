# Conectando ao Matrix

> [!TIP]
> Este adaptador de plataforma é mantido pela comunidade ([stevessr](https://github.com/stevessr)). Se ele for útil para você, considere apoiar o desenvolvedor dando uma estrela ao repositório. ❤️

## Implantando um servidor Matrix

Matrix é um protocolo de mensagens instantâneas (IM) com diversas implementações de servidor.

Consulte [Servidores Matrix](https://matrix.org/ecosystem/servers/) para conhecer as implementações disponíveis.

## Tipos de mensagem compatíveis

| Tipo de mensagem | Receber | Enviar | Observações |
| --------------- | ------- | ------ | ----------- |
| Texto           | Sim     | Sim    |             |
| Imagem*         | Sim     | Sim    |             |
| Áudio*          | Sim     | Sim    |             |
| Vídeo*          | Sim     | Sim    |             |
| Arquivo*        | Sim     | Sim    |             |
| Enquete         | Sim     | Não    |             |

\*: Os arquivos serão armazenados localmente. O plugin fará a limpeza de acordo com a configuração. Os arquivos serão enviados antes do envio da mensagem; uploads que excederem o limite de tamanho do servidor falharão.

## Instalando o plugin astrbot_plugin_matrix_adapter

Na interface Web do AstrBot, acesse `Extensões → Plugins → Mercado de plugins do AstrBot`, pesquise por `astrbot_plugin_matrix_adapter` e clique em **Instalar**.

Depois da instalação, acesse `Plataformas → Adicionar adaptador` e selecione **Matrix**. Se a opção não aparecer, tente reiniciar o AstrBot ou verifique o status da instalação do plugin.

Na janela de configuração exibida, clique em **Ativar**.

## Configuração

- **`matrix_homeserver` (obrigatório)**: URL completa da sua instância Matrix. O campo oferece suporte à descoberta automática baseada em delegação. Exemplo de instância oficial: `https://matrix.org`.
- **`matrix_user_id`**: Seu nome de usuário completo no Matrix, por exemplo, `@username:homeserver.com`.
- **`matrix_auth_method` (obrigatório)**: Método de autenticação. Opções: `password`, `token`, `oauth2` e `qr`. Recomenda-se usar `password` ou o modo `oauth2/qr`. No modo `oauth2/qr`, certifique-se de que o dispositivo usado para autenticação ou leitura do código consiga acessar o endereço público configurado no AstrBot.

Para ver outras opções de configuração, consulte o [README.md do repositório do plugin](https://github.com/stevessr/astrbot_plugin_matrix_adapter?tab=readme-ov-file#astrbot-matrix-adapter-%E6%8F%92%E4%BB%B6).

## Relato de problemas

Se tiver dúvidas, abra uma issue no [repositório do plugin](https://github.com/stevessr/astrbot_plugin_matrix_adapter/issues).
