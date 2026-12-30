# Depuração ADB

O ADB permite controlar o ecrã a partir de um computador com comandos: instalar apps, ver o registo, copiar ficheiros. Vem desativado e é só para quem precisa.

> [!WARNING]
> Com o ADB ativado, quem tiver acesso à tua rede pode tentar controlar o ecrã. Ativa-o só enquanto o usares e desativa-o no fim.

## Ativá-lo

### No assistente

Em **Extras**, abre **Mais opções** e, em **Para especialistas**, **Depuração (ADB)**. Ativa **Depuração por USB** e, se a quiseres sem cabo, **Depuração pela rede**. Por baixo aparece o endereço para te ligares, sempre com a porta 5555. Vem desligada. Depois muda-se da mesma forma em **Configurar o Home**, na linha **Extras**.

### Nas Definições

1. Em **Definições → Acerca do dispositivo**, toca sete vezes em **Número de compilação**. Aparecem as **Opções de programador**.
2. Entra em **Definições → Sistema → Opções de programador**.
3. Ativa **Depuração USB** ou **Depuração sem fios**.

Da primeira vez que um computador se ligar, o ecrã pergunta se o autorizas.

## Pela rede

Com **Depuração pela rede** ligada no assistente, o ecrã fica sempre à escuta na porta 5555 e continua assim depois de reiniciar. No computador:

`adb connect <IP do ecrã>:5555`

Da primeira vez, o ecrã pergunta se autorizas esse computador. O IP aparece no assistente, por baixo do interruptor.

Se preferires a **Depuração sem fios** do Android, em **Opções de programador**, a sincronização faz-se com um código (`adb pair`) e a porta muda sempre que é ativada.

## Por cabo

É preciso o mesmo cabo que para instalar o Home: no Rev5, com o adaptador ligado ao conector interno. Está explicado no [guia de instalação](../INSTALL.md#2-rev4-or-rev5-and-connecting-it-to-the-pc), em inglês.

> [!IMPORTANT]
> Com o cabo USB do computador ligado, o ecrã não acaba de arrancar. Retira-o antes de o reiniciar.

## Desativá-lo

Em **Configurar o Home → Extras → Para especialistas → Depuração (ADB)**, desliga **Depuração pela rede** e **Depuração por USB**. Se usaste a do Android, desativa também **Depuração sem fios** em **Opções de programador**.
