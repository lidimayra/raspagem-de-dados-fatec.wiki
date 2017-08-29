O exemplo [lista_profs04.py](https://github.com/lidimayra/raspagem-de-dados-fatec/blob/master/lista_profs04.py) faz uso da plataforma _If This Then That_ para disparar a criação de um e-mail rascunho em uma conta _gmail_ associada. Confira os passos necessários para a configuração:

1. Acesse [a plataforma](https://ifttt.com/discover) e crie uma conta no IFTTT
2. Selecione a opção `My applets` na barra de navegação
3. Clique no botão `New applet`
4. Clique na palavra _this_ em azul
5. Procure e selecione o serviço `Webhooks`
6. Selecione `Receive a web request`
7. Escolha um nome para o seu evento e preencha o campo `Event Name` (ex: `enviar_email`)
8. Clique em `create_trigger`
9. Clique na palavra _that_ em azul
10. Procure e selecione o serviço `Gmail`
11. Selecione a opção `Create a draft`
12. O primeiro campo, `To address` é o destinatário. Clique no botão `Add ingredient` e selecione a opção `Value1`
13. Os demais campos `CC address`, `BCC address`, `Subject` e `Body` e `Attachment` podem ser preenchidos com valores estáticos ou podem ser deixados em branco. Se preenchidos, o e-mail rascunho será criado com os mesmos valores.
14. Clique em `Create action`
15. Revise as informações. Se estiverem corretas, clique em `Finish`. O _applet_ será criado.

16. Agora é necessário coletar a sua chave webhook. Acesse as [configurações](https://ifttt.com/services/maker_webhooks/settings) do Webhooks.
17. O campo `URL` contém um endereço no seguinte formato: `https://maker.ifttt.com/use/cJa2NEu5DC2z0lVdVNvgRO`. O final desta url corresponde a chave. No caso deste exemplo seria `cJa2NEu5DC2z0lVdVNvgRO`.

18. Abra o arquivo [lista_profs04.py](https://github.com/lidimayra/raspagem-de-dados-fatec/blob/master/lista_profs04.py)
19. Na [linha 30](https://github.com/lidimayra/raspagem-de-dados-fatec/blob/master/lista_profs04.py#L30) substitua a string `'nome_do_evento'` pelo nome definido no passo 7.
20. Na [linha 31](https://github.com/lidimayra/raspagem-de-dados-fatec/blob/master/lista_profs04.py#L31) substitua a string `'chave_webhook'` pela chave encontrada no passo 17.

21. Execute o script chamando `python lista_profs04.py nome-do-professor` a partir do terminal de comando.
 