# A tua privacidade

O Home não traz apps do operador nem nada que envie os teus dados a alguém. Aqui fica como controlar o microfone e a câmara, e tudo o que pode sair do ecrã: para onde e quando.

## Microfone e câmara

Escolhem-se no assistente, em **A tua privacidade**. Para mudar depois:

- O microfone, com **Microfone** no menu de cima do launcher ou no centro de controlo, nas definições rápidas do Android ou no [Painel web](panel-web.md).
- Os dois, nas definições rápidas do Android, no Painel web, em **Configurar o Home → Privacidade** ou em **Definições → Segurança e privacidade → Controlos de privacidade**: **Acesso ao microfone** e **Acesso à câmara**.

![No início, de cima sai o menu do Home: Wi-Fi, Bluetooth, microfone, Não incomodar e mais](../imagenes/capturas/pt/menu-de-arriba.webp)

Com o acesso desativado, nenhuma app os pode usar, mesmo que tenha autorização.

Enquanto uma app usa o microfone ou a câmara, o menu de cima do launcher diz qual é a app. O Android mostraria também um ponto de cor num canto; o Home traz isso desligado, porque com «Olá, Home» ligado estaria sempre lá.

## O que sai do ecrã

| O quê | Para onde | Quando |
| --- | --- | --- |
| Procurar atualizações | Para o servidor do Home | Quando procura, conforme a procura automática, ou ao tocar em **Procurar agora** |
| Transferir uma versão do Home | Para o servidor do Home, que a contabiliza e redireciona para o GitHub, de onde é transferida | Só quando a transferes |
| Atualizar as apps do Home | Tal como uma versão do Home | Sozinhas depois de cada procura, se **Atualizar sozinhas** estiver ligado, como vem de origem |
| Aviso de nova versão na faixa | Para o servidor do Home | Com a faixa ligada; vem ativado e desliga-se em Ambiente |
| Ajudar a melhorar o Home | Para o servidor do Home | Uma vez por dia e depois de cada atualização, de forma anónima; vem ativado e podes desativá-lo |
| Contar um problema | Para o servidor do Home | Ao tocar em **Enviar** e, enquanto o relatório continuar aberto, a cada 6 horas para ver se há resposta |
| O tempo e a procura de cidades | Open-Meteo | Com Ambiente, ao escolheres a tua cidade e ao perguntares o tempo à Voz |
| O radar de chuva | RainViewer | Com o aviso de chuva ativado |
| Os aviões | adsb.lol, adsb.fi, adsbdb.com e planespotters.net | Com o aviso de aviões ativado |
| As notícias | Os meios que escolheres | Com as manchetes ou o boletim ativados |
| Os fundos e o mapa | GitHub, onde o Home é publicado | Os fundos, uma vez, ao transferir o pacote; do mapa, só as partes da tua zona |
| As vozes e o reconhecimento da Voz | Para o servidor do Home | Ao transferi-los, se usares a Voz |
| Snapcast e droidVNC-NG | GitHub, onde o autor de cada um os publica | Ao ligá-los em Extras |

A esses serviços só chega o que precisam: a cidade ou a zona que estás a ver, nunca quem és. Nenhum exige conta nem chave.

## O que fica em casa

- O **Projetar** funciona pela tua rede de casa ou diretamente de um aparelho para outro. O que envias não passa pela Internet, exceto os vídeos que mandas a partir do leitor de um iPhone, de um iPad ou de um Mac: esses, o ecrã transfere-os por sua conta.
- O **Monitor** não usa a Internet: o que mostra não sai do ecrã.
- O **painel do Home Assistant** fala apenas com o teu Home Assistant. O Fully Kiosk é transferido do site oficial uma vez, ao instalá-lo.

## Ao procurar atualizações

Sempre que procura, o ecrã indica que versão do Home tem. Com «Ajudar a melhorar o Home» ativado, é também contado uma vez por dia, para saber quantos ecrãs há em cada versão. Não leva nada que identifique o ecrã nem quem és, e o endereço IP não é guardado.

Tudo o resto de [«Ajudar a melhorar o Home»](busqueda-y-ayudar.md) é opcional: vem ativado e podes desativá-lo quando quiseres.
