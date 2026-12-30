# Arcade

O Arcade serve para jogar com um comando aos teus jogos de máquinas de arcada, consolas de 8 e 16 bits, portáteis e consolas com disco. É opcional: marca-se no assistente e pode ser desinstalado. O Home não traz jogos nem BIOS, nem diz onde os arranjar: põe só os teus.

## Que sistemas funcionam

Só entram os sistemas que funcionam **sem engasgos** neste ecrã: à velocidade certa durante meia hora seguida, sem saltos de imagem, sem estalidos no som e sem aquecer demasiado. Por isso uns sistemas estão e outros não.

| Sistema | Ficheiros que servem | BIOS |
| --- | --- | --- |
| Máquinas de arcada (anos 80 e 90) | `.zip`, `.7z` (alguns jogos trazem também um `.chd`) | Algumas placas precisam dela, com o seu nome: por exemplo `neogeo.zip` |
| Consola com CD (1994) | `.chd` (o melhor), `.cue` com o seu `.bin`, `.pbp`, `.iso`, `.m3u` | Opcional: sem ela funciona quase tudo |
| Portátil de 8 bits e a sua versão a cores | `.gb`, `.gbc` | Opcional: só dá a animação de arranque |
| Portátil de 32 bits (2001) | `.gba` | Opcional: muito poucos jogos precisam dela |
| Portátil a cores (1990) | `.gg` | Não é precisa |
| Consola de 8 bits (1983 e 1985) | `.nes`, `.sms` | Não é precisa |
| Consola de cartões (1987) | `.pce` | Não é precisa |
| Consola de 16 bits (1988 e 1990) | `.md`, `.gen`, `.bin`, `.sfc`, `.smc` | Não é precisa |

Os de consola também podem vir dentro de um `.zip`. A portátil de discos de 2004 e a de dois ecrãs só aparecem se neste ecrã tiverem passado a prova de funcionar sem engasgos.

**O que não funciona**: as consolas de 64 e 128 bits nem a consola de 2000 com DVD. Precisam de um processador várias vezes mais potente do que o deste ecrã, e o único emulador que corre a de 2000 no Android não é livre. Se enviares um disco dela, o Arcade reconhece-o e avisa-te; não o guarda.

Alguns jogos soltos de um sistema que funciona, como os jogos de arcada em 3D do fim dos anos 90, são demasiado pesados: aparecem em **Por rever** com «Este jogo é demasiado pesado para a Askey» e não abrem, para não dar um mau jogo.

## Enviar os teus jogos

- **A partir do [Painel web](panel-web.md)**, no telemóvel ou no computador: secção **Jogos**. Arrasta os ficheiros; o Arcade reconhece de que sistema é cada um.
- **À mão**: copia os ficheiros para a pasta `Arcade` do ecrã (com `adb push` ou um gestor de ficheiros).

O Arcade arruma tudo sozinho: uma pasta por sistema e, dentro, uma por jogo. O que não reconhece fica onde está e aparece em **Por rever** com o motivo. Nunca apaga nada que não seja seu.

Alguns casos que o Arcade resolve sozinho:

- **Vários discos de um jogo** (`(Disc 1)`, `(Disc 2)`): junta-os na sua pasta e cria a lista de discos. Na pausa aparece **Mudar disco**, e o progresso é o mesmo para todos.
- **Um `.bin` sem o seu `.cue`**: se o disco tiver uma só faixa, o Arcade cria o `.cue`. Se tiver várias, pede que envies o `.cue` com o mesmo nome, e junta-se sozinho.
- **Jogos de arcada de outra versão**: os conjuntos têm de ser da versão que os emuladores do Arcade usam (FinalBurn Neo, e MAME 2003-Plus, que é a 0.78 com os seus acrescentos). Recomendam-se os conjuntos completos, em que cada `.zip` traz tudo o que precisa. Se faltarem ficheiros a um, o Arcade diz quantos.
- **Uma variante sem o seu jogo original**: se o original já estiver noutro jogo, **Completar** copia-lhe o que falta.

## Jogar

Com o comando: escolhe o sistema, escolhe o jogo e carrega em **A**. **Continuar a jogar**, em cima, abre o último jogo onde o deixaste.

Com o dedo: o primeiro toque escolhe o jogo e mostra a sua ficha, e o segundo abre-o. Dentro do jogo, o gesto de voltar abre a pausa.

O **botão central** do comando (o do logótipo) é a tecla do Arcade. Carregado sozinho, abre a pausa: continuar, guardar, carregar, mudar disco, reiniciar e sair, e em **Este jogo**, as definições só desse jogo. Mantido com outro botão, faz um atalho sem abrir a pausa:

| Atalho | O que faz |
| --- | --- |
| Central + A | Guardar na ranhura rápida |
| Central + B | Carregar a ranhura rápida |
| Central + ← → | Mudar a ranhura rápida (1 a 4) |
| Central + R (manter) | Avanço rápido |
| Central + L (manter) | Rebobinar, se estiver ligado |
| Central + Select | Mudar de disco ou de vista |
| Central + Y | Captura, para a pasta do jogo |
| Central + Start | Sair do jogo, guardando antes |

Num comando sem botão central, **Select** faz de tecla do Arcade: **Select + Start** abre a pausa. Se o próprio jogo pedir Select, está na pausa: **Premir Select**, ou **Pôr uma moeda** nas máquinas de arcada.

## Comandos

No Arcade, **Comandos e definições → Comandos e atalhos → Ligar um comando**: põe o comando em modo de emparelhamento e escolhe-o, sem sair do Arcade. Funcionam os comandos Bluetooth habituais. O primeiro que se liga é o jogador 1, e quem entra a meio, o seguinte livre. A ordem muda-se no mesmo ecrã.

Sem comando? Serve o telemóvel: abre nele o **Painel web**, entra em **Jogos** e toca em **Abrir o comando**. Cada telemóvel que se ligue é mais um jogador, até quatro. Funciona melhor com o telemóvel deitado.

Ao ligar um comando, o início avisa **Comando ligado · Abrir Arcade**. Nunca abre o Arcade sozinho, e o aviso desliga-se em **Comandos e definições → Comandos e atalhos** ou no Painel web.

## Os teus jogos guardados

Tudo o que é de um jogo está na sua pasta, dentro de `Arcade`:

- `Guardado`: o que o próprio jogo guarda no seu menu. É escrito assim que o jogo guarda, por isso uma falha de luz não o perde.
- `Ranuras`: as quatro ranhuras da pausa e a automática, que se guarda ao sair e a cada 5 minutos. Carregar uma ranhura não mexe no que o jogo guardou.

Os jogos guardados usam o formato do libretro: servem noutros emuladores do computador ou do telemóvel. Um jogo guardado de outro emulador (`.sav` ou `.srm`) com o nome de um jogo que tens vai sozinho para o seu `Guardado`; se já houver progresso, o Arcade pergunta antes de o substituir. Copia a pasta de um jogo e levas o jogo com os seus jogos guardados.

Em **Painel web → Jogos** podes transferir uma cópia do que guardaste, de um jogo ou de todos, e repô-la quando quiseres. O Arcade guarda ao lado o que lá estava.

Se um emulador for atualizado, alguma ranhura feita com a versão anterior pode não abrir: o Arcade avisa. O que o próprio jogo guarda não tem esse problema.

## BIOS

As BIOS vão para a pasta `BIOS` do seu sistema. O Arcade confirma que é uma que conhece e diz-te para que serve. Na maioria dos sistemas são opcionais: o emulador traz uma própria. Em **Comandos e definições → Jogos → BIOS e emuladores** vê-se o que tem cada sistema.

## Emuladores

O Arcade usa emuladores conhecidos, compilados pelo projeto libretro e sem alterações. Quase todos são software livre. Alguns (os de arcada e os de 16 bits) são **não comerciais**: podem ser usados de graça, mas a licença não deixa vendê-los, por isso não são software livre. Vêm todos dentro do Arcade: não é preciso descarregar nada. Em **Comandos e definições → Emuladores** vê-se cada um com a sua licença, e na pausa, em **Este jogo**, as suas definições.

## A tua privacidade

- O Arcade não se liga à Internet: nem conquistas, nem contas, nem transferências.
- A lista dos teus jogos só é vista pelo ecrã e pelos aparelhos que ligaste ao Painel web.
- Enquanto jogas, a palavra de ativação da Voz para e volta ao sair.

## Remover o Arcade

Desinstala-se como qualquer app, e nenhuma atualização o volta a pôr. **Os teus jogos e os teus jogos guardados não são apagados**: continuam na pasta `Arcade`, e se o voltares a instalar aparece tudo. Para os apagares de vez, antes de o remover usa **Apagar tudo do Arcade** no Painel web, ou apaga a pasta `Arcade`.
