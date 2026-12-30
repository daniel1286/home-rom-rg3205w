# Painel web

Com o painel web vês como está o ecrã e alteras as suas definições a partir do navegador do telemóvel ou do computador, sem lhe tocar. Só funciona dentro de casa e vem desligado: só o tem quem o escolhe.

## Ligá-lo

- **No assistente**, liga **Painel web** em **Extras**. Fica instalado e ligado.
- **Se atualizaste a partir da 2.0**, é proposto nas novidades, em **Painel web**, com o botão **Ligar**: leva-te a **Extras** e é aí que o ligas.
- **Se não o marcaste**, instala-o a partir de **Atualizações → As minhas apps do Home → Removidas**, com **Instalar**. Fica instalado, mas desligado.
- **Se já o tens**, abre a app **Painel web** e ativa **Ligado**, em cima à direita.

Enquanto está ligado, há um aviso fixo, «Painel web ligado», com o botão **Desligar**.

## Emparelhar o telemóvel ou o computador

1. No ecrã, abre a app **Painel web**. Em **Abrir o painel** aparecem o endereço e um código QR.
2. Lê o código com o telemóvel, ou escreve o endereço tal como aparece, com o `:8443` do fim. Se o escreveres sem `https://`, o ecrã leva-te sozinho para a versão segura.
3. Da primeira vez, o navegador avisa que o certificado não é de uma autoridade conhecida. É normal: é deste ecrã. Confirma que a impressão digital (SHA-256) é a da app: está em **Abrir o painel**, ao tocar em **Mais detalhes**. No navegador, vês a impressão digital tocando no aviso ou no cadeado junto ao endereço e abrindo os detalhes do certificado. Se coincidir, continua.
4. Em **Emparelhe este navegador**, toca em **Pedir o código**. No ecrã aparece o código de 6 algarismos; é válido durante 2 minutos.
5. Escreve-o em **Código do ecrã**. Se quiseres, dá um nome ao aparelho, para o reconheceres depois na lista.
6. Toca em **Emparelhar**.

Já estás no painel. Das próximas vezes, esse navegador entra diretamente, sem código.

> [!TIP]
> Se no ecrã aparecer um código que não pediste, toca em **Fechar** e esse código deixa de ser válido. Alguém da tua rede, incluindo o telemóvel de um convidado ligado ao teu Wi-Fi, está a tentar emparelhar um navegador.

## O que se pode fazer

| Parte | O que tem |
| --- | --- |
| Agora | O que se vê no ecrã e se está tudo bem ou há algo a ver. Com um toque: o ecrã, **Lareira**, **Não incomodar**, **Microfone**, **Projetar** e **Despertador**. Também o brilho, o volume e a música que está a tocar |
| Ecrã | Como o queres ver: Android, Home ou Cupertino. Com Cupertino, o **Mostrador**; com Home, que peças aparecem. E o que se vê em repouso: a cidade do tempo, a noite e o brilho, a chuva e os voos e **Festas e aniversários**. O fundo e as notícias aparecem com Android e com Home; o relógio e o design, só com Android. Além disso, **Texto** e **Despertador** |
| Voz e som | Quem te responde, a palavra de ativação, os idiomas da Voz, o volume dos alarmes e **Coluna para o seu telemóvel** |
| Projetar | Ligá-lo ou desligá-lo, quem pode enviar, cortar o que está a receber e **Enviar para a televisão** |
| Jogos | Com o [Arcade](arcade.md) no ecrã: enviar jogos, abri-los lá, guardar uma cópia do que tens guardado ou devolvê-la, as coleções e apagar |
| Versões | Se o Home está atualizado, descarregar e instalar a versão nova e de quanto em quanto tempo procura sozinho. E as **Apps do Home**, cada uma com o seu estado, para a instalar, remover, parar ou reiniciar |
| Sistema | Como está por dentro, o **Registo do Android**, sem dados pessoais, **Idioma, hora e nome**, **Privacidade**, quem entra no painel, as últimas alterações e **Reiniciar…**, com duas confirmações no navegador e uma contagem decrescente de 15 segundos no ecrã, com **Cancelar** |
| Ajuda | Com o botão de cima: o **Manual do Home**, o mesmo da app Ajuda, para procurar nele e lê-lo no idioma da página. Com a app Ajuda no ecrã, também **Contar um problema** e **Os meus relatórios** |

O que nunca se pode fazer a partir do painel: alterar o Wi-Fi ou a sua palavra-passe, a depuração ADB, o root ou os certificados; instalar ou remover apps que não sejam do Home; usar a câmara ou ouvir pelo microfone.

## Contar um problema a partir do navegador

Em **Ajuda → Contar um problema** contas uma falha sem ires ao ecrã. Não é o navegador que a envia: é a app Ajuda do ecrã, tal como se a contasses lá, e fica na sua lista **Os meus relatórios**.

1. Em **Do que se trata?**, escolhe a parte do Home que falha.
2. Em **O que acontece**, conta o que estavas a fazer, o que esperavas e o que aconteceu.
3. Se quiseres, marca **Anexar o registo do sistema**.
4. Toca em **Rever**. Em **É assim que é enviado** vês exatamente o que vai sair do ecrã, já sem e-mails, endereços web, IP, MAC, nomes da rede de casa nem chaves de acesso.
5. Toca em **Enviar**. Recebes um código, como `H-7K3Q2M`. A resposta aparece em **Os meus relatórios**, aqui e na app Ajuda.

> [!NOTE]
> Sem a app Ajuda no ecrã, esta parte não aparece; o manual, sim. Mais em [Contar um problema](contar-un-problema.md).

## Seguro dentro de casa

- Só escuta no Wi-Fi de casa e rejeita o que não venha de lá. Não abre nada no router nem passa por nenhuma nuvem.
- Tudo vai cifrado (HTTPS), com um certificado próprio deste ecrã. A sua chave é guardada no armazenamento de chaves do Android e nunca sai do ecrã.
- Cada alteração aparece por momentos no ecrã e fica registada em **Últimas alterações**, com o aparelho que a fez.
- Um navegador que não seja usado durante 90 dias tem de voltar a ser emparelhado.

## Se não deixar emparelhar

| O que acontece | O que fazer |
| --- | --- |
| O código não aparece no ecrã | Abre a app **Painel web** no ecrã e toca em **Emparelhar**: aparece o código que está em uso ou um novo |
| «Esse não é o código. Restam … tentativas.» | Olha bem para o código do ecrã e escreve-o outra vez |
| «O código expirou. Peça outro.» | Passaram os 2 minutos: toca outra vez em **Pedir o código** |
| «Demasiadas tentativas com esse código. Peça outro.» | Pede um código novo |
| «Este aparelho já não tem tentativas com este código…» | Cada aparelho tem 2 tentativas por código. Espera que expire, ao fim de 2 minutos, e pede outro |
| «Falharam vários códigos seguidos…» | Abre a app **Painel web** no ecrã e toca em **Emparelhar** |
| «Aguarde … segundos antes de pedir outro código.» | Espera o tempo indicado e volta a pedi-lo |
| «Já há 12 aparelhos emparelhados. Remova algum no ecrã.» | Na app, em **Aparelhos emparelhados**, remove algum que já não uses |

## Remover um aparelho ou desligar o painel

- **No ecrã**, na app **Painel web**: em **Aparelhos emparelhados**, toca em **Remover** num deles ou, se houver mais do que um, em **Remover todos**.
- **No navegador**: em **Sistema → Quem entra neste painel**, toca em **Remover** no que quiseres, ou em baixo em **Desemparelhar este navegador**. Esse navegador volta a pedir o código.
- **Desligá-lo**: toca em **Desligar** no aviso ou desativa **Ligado** na app. Desligado, não há nada à escuta.
- Se achares que alguém tem uma cópia do certificado, na app, em **Abrir o painel → Mais detalhes**, toca em **Criar um certificado novo** e confirma com **Criar um novo**. A impressão digital muda e cada navegador volta a avisar mais uma vez.

## Removê-lo ou voltar a instalá-lo

O painel web desinstala-se como qualquer app e volta a instalar-se a partir de **Atualizações → As minhas apps do Home → Removidas**. Está explicado em [Remover ou voltar a instalar apps](quitar-o-poner-apps.md).

- Ao voltar a instalá-lo, fica desligado: abre a app e ativa **Ligado**.
- O ecrã cria outro certificado: cada navegador volta a avisar mais uma vez e é preciso emparelhá-los de novo.
- Ao atualizar o painel, pelo contrário, o certificado não muda e os navegadores continuam a entrar sem código.
