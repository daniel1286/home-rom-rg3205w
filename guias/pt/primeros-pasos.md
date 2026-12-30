# Primeiros passos

Da primeira vez que é ligado, o Home abre um assistente que deixa o ecrã pronto em poucos minutos. Faz uma pergunta por ecrã, em quatro partes: o básico, o teu ecrã, a voz e os extras. Aqui fica o que pergunta cada uma, o que convém escolher e onde se muda depois.

## Antes de começar

- O ecrã tem de estar ligado à corrente. Não tem bateria: se for desligado da tomada, apaga-se.
- Tem à mão a palavra-passe do teu Wi-Fi.
- Se o vais usar como painel do Home Assistant ou como coluna da casa, deixa o teu servidor ligado: o assistente procura-o na rede.

Em cima vês em que parte estás e, em baixo, **Voltar** e **Seguinte**. Com o Wi-Fi ligado, aparece também **Usar o recomendado**, que te leva à revisão final com tudo já escolhido. O que quase ninguém precisa vem recolhido em **Mais opções**, dentro de cada pergunta. Quase nada é aplicado até ao fim, por isso podes avançar e recuar à vontade.

## O básico

**Idioma.** «Em que língua te falo?». O assistente muda logo e o ecrã fica nesse idioma. Em **Mais opções**, o fuso horário (Espanha peninsular e Baleares, Canárias, Ceuta e Melilla ou Portugal), se a hora é obtida da Internet, o formato de 24 horas e a tua cidade, de onde vêm o tempo, o sol, a chuva e os aviões.

**Wi-Fi.** Escolhe a tua rede, escreve a palavra-passe e toca em **Ligar**. Se a rede não aparecer, toca em **Procurar de novo**. Podes seguir com **Continuar sem Wi-Fi**, mas sem ligação não é possível instalar o painel do Home Assistant nem acertar a hora automaticamente. Em **Mais opções** está o **Nome do ecrã**: como se vai chamar na tua rede, por Bluetooth e ao projetar. Se tiveres mais do que um em casa, dá-lhe o nome da divisão: Sala, Cozinha, Entrada… Aí estão também o IP fixo e o endereço MAC, que têm o seu guia: [IP fixo, MAC e certificados](red-y-certificados.md).

**A procurar atualizações.** Com o Wi-Fi ligado, o assistente vê se há uma versão nova do Home. Se estiver atualizado, diz-to e continua sozinho. Se houver uma nova, mostra-te o que traz: **Atualizar agora** transfere-a e instala-a, o ecrã reinicia sozinho e o assistente continua onde estavas; **Mais tarde** continua o assistente e deixa-a à espera nas Atualizações. Sem ligação, continua sozinho. As apps do Home atualizam-se sozinhas.

**Letra.** Pequena, Normal ou Grande. Vem em Normal. Ao tocar num tamanho, todo o ecrã muda para veres como fica. Vale para todas as apps do Home, incluindo Ambiente. Em **Mais opções** aumentam-se também as Definições, o teclado e as apps que instalares, para o caso de te parecerem pequenos.

## O teu ecrã

**Como queres ver o ecrã?** Escolhe uma das três opções:

| Opção | Como é |
| --- | --- |
| **Android** (modo normal) | O início do LineageOS, com o aspeto do Home, como um tablet. Quando ninguém o está a usar, pode aparecer Ambiente |
| **Home** (modo launcher) | A hora grande, o tempo e as notícias; as apps, na gaveta. Quando ninguém o está a usar, fica igual |
| **Cupertino** (modo launcher) | A hora, o tempo, o calendário e a casa em cartões. Quando ninguém o está a usar, aparece um mostrador em ecrã inteiro |

![As três formas de usar o ecrã: Android, Home e Cupertino](../imagenes/capturas/pt/modo-de-pantalla.webp)

Home e Cupertino são o launcher do Home, cada um com o seu aspeto. Estão explicados em [O início do Home](inicio-de-home.md). Muda-se quando quiseres em **Modo de ecrã**. Em **Mais opções** escolhes como te deslocas pelo ecrã: com **Botões**, à vista em baixo nas apps (vem assim), ou com **Gestos**. Muda logo. Está explicado em [Navegar no Home](moverte-por-home.md).

Por baixo, em **Claro ou escuro**, escolhes se se vê **Claro**, **Escuro** ou **Automático**, que fica escuro à noite, ao mesmo tempo que a noite de Ambiente. O Cupertino vem em claro e o Home, em escuro. Vale também para as Definições e as outras apps.

**O que se vê quando ninguém o usa?** O que aparece quando passa um bocado sem que ninguém lhe toque. Ao tocar-lhe, volta o de sempre. As opções dependem do que escolheste em cima:

- Com Android ou com Home: **Hora e tempo**, sobre um fundo em vídeo; **Hora e tempo, parado**, sobre uma fotografia que não se mexe, que é o que gasta menos; ou **Lareira**.
- Com Cupertino: **Os seus mostradores**. Mudam-se no próprio ecrã inicial.

Em **Mais opções**: com Android, ao fim de quanto tempo aparece; com Android ou com Home, **Como se vê**, para escolheres o fundo e o que mostra; **Desligar o ecrã por completo**, se preferires não deixar nada ligado; **Escurecer o ecrã após** (de origem, aos 5 minutos sem lhe tocar o brilho baixa; ao tocar-lhe, volta) e **Brilho ao escurecer**; e **A noite e o brilho**. Tudo isto se muda depois na app Ambiente, menos desligar o ecrã por completo, que está em **Configurar o Home → Repouso**.

**O que te conta o Ambiente?** Aparece com Android, se tiveres escolhido que apareça Ambiente. Escolhes a tua cidade e se queres avisos de chuva, de aviões, o boletim de notícias e o despertador. Em **Mais opções**, o que mostra, as notícias, as notificações, as festas e as tuas linhas. Tudo se muda depois na app Ambiente.

## Voz

**Queres falar com o ecrã?** Escolhe quem te responde. A palavra de ativação é ouvida no ecrã, sem Internet.

| Opção | O que faz |
| --- | --- |
| **Não** | Sem assistente de voz |
| **Home** | Alarmes, temporizadores, o tempo ou abrir uma app. Tudo no ecrã, sem Internet. O que dizes não é guardado nem sai do ecrã |
| **Outra app de voz** | Responde a app de outro assistente, se a tiveres. O que disseres depois da palavra sai de casa. Precisa dessa app com a tua conta e das **Apps da Google**, em **Extras** |
| **Home Assistant** | Responde o teu Home Assistant, dentro da rede de casa |

Com qualquer uma menos **Não**, é instalada a app Voz e é transferido o idioma do ecrã. Em **Mais opções**, a **Palavra de ativação**, para o chamar sem tocar em nada. Está tudo explicado em [Voz](voz.md).

## Extras

**Que mais queres que faça?** Liga o que vais usar: o que deixares desligado não é instalado nem fica a funcionar.

| Opção | Para quê |
| --- | --- |
| Projetar | O que se vê e ouve no teu iPhone, Mac, Windows ou Android, neste ecrã. Ao ligá-lo, em **Receber de** escolhes de que aparelhos |
| Coluna para o teu telemóvel | A música do telemóvel toca aqui por Bluetooth |
| Painel web | Controlar o ecrã a partir do navegador do telemóvel ou do computador, dentro de casa |
| Apps da Google (microG) | Para apps do Google Play como o YouTube ou a Netflix. Usa cerca de 100 MB de memória enquanto funciona |

Em **Mais opções**:

- **Mais apps**: Monitor, [Arcade](arcade.md), Ajuda, o **Painel do Home Assistant** (o teu painel em ecrã inteiro, que abre sozinho ao ligar), a **Coluna da casa** (toca ao mesmo tempo que as restantes colunas, com o teu servidor de música), **Controlar o ecrã a partir do computador**, F-Droid, Aurora Store e, se as quiseres, **Calendário**, **Gravador**, **Música** e **Galeria**, que são transferidas ao escolhê-las.
- **Quem pode enviar** para o Projetar. **Com código da primeira vez** (vem assim): os aparelhos da Apple escrevem um código de quatro algarismos que aparece no ecrã, e os outros pedem autorização nele. **Qualquer pessoa da casa**: qualquer aparelho da tua rede envia sem perguntar. **Com palavra-passe**: os aparelhos da Apple usam uma palavra-passe escolhida por ti.
- **Para especialistas**: certificados próprios, depuração (ADB) e root. Estão explicados na secção [Avançado](README.md#avançado).

Com Home ou Cupertino, a seguir aparece **A casa no ecrã inicial**: liga o teu Home Assistant para veres e controlares as tuas luzes e aparelhos. E, se algo do que ligares precisar de mais alguma coisa, o assistente também to pergunta: onde está o teu Home Assistant (procura-o na tua rede; se não aparecer, escreve o endereço, por exemplo `homeassistant.local:8123`), o servidor de música da coluna da casa, como emparelhar o telemóvel e o que funciona com as apps da Google.

**A tua privacidade.** O **Microfone**, a **Câmara** e **Ajudar a melhorar o Home**: se quiseres, o ecrã conta uma vez por dia como está configurado. Vem ativado, é anónimo e podes desativá-lo logo ali. Em **Mais opções** vês o que é enviado e o que nunca é enviado.

**Tudo pronto para começar.** Revê o que vai ser configurado. Toca na linha que quiseres rever e, quando estiver tudo bem, toca em **Começar a usá-lo**.

O ecrã vai mostrando o que está a fazer. Não o desligues nem o tires da tomada entretanto. Se algo não correr bem, mostra-o e o resto fica configurado. Não é preciso reiniciar, a não ser que mudes o MAC do aparelho.

A Ajuda, o Monitor, a Voz, o Painel web e as outras opcionais desinstalam-se depois como qualquer app.

## Onde se muda depois

Quase tudo se muda em **Configurar o Home**: o que o ecrã tem configurado, em três cartões: **Ecrã**, **Funções** e **Aparelho**. Toca no que quiseres e muda-o: fica guardado ao voltar atrás. Com **Anular** fica como estava. Abre-se:

- Nas **Definições**, em **Configurar o Home**, na primeira página.
- No launcher, com o botão **Configurar o Home** do menu de cima (Home) ou do centro de controlo (Cupertino).
- Com o seu ícone, entre as apps.

![Configurar o Home: toca no que quiseres mudar](../imagenes/capturas/pt/configurar-home.webp)

| O quê | Onde, além de Configurar o Home |
| --- | --- |
| Android, Home ou Cupertino | **Modo de ecrã**: no menu de cima (Home), no centro de controlo (Cupertino) ou, com Android, nas definições rápidas. Também no [Painel web](panel-web.md) |
| Idioma | Definições → Sistema → Idiomas |
| Tamanho da letra | Definições → Ecrã → Tamanho do tipo de letra |
| Wi-Fi | Definições → Rede e Internet, ou no menu de cima do launcher |
| Nome | Definições → Acerca do dispositivo → Nome do dispositivo |
| O que tem a ver com o repouso | App Ambiente |
| A voz | App Voz |
| Projetar | App Projetar |
| Gestos ou botões | Definições → Sistema → Gestos → Navegação no sistema |
| Remover ou voltar a instalar uma app | Atualizações → As minhas apps do Home |
| Ajudar a melhorar o Home | App Atualizações → Definições |
