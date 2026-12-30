# Panel web

Co panel web ves como está a pantalla e cambias os seus axustes desde o navegador do móbil ou do ordenador, sen tocala. Só funciona dentro da casa e vén apagado: só o ten quen o escolle.

## Acendelo

- **No asistente**, acende **Panel web** en **Extras**. Queda instalado e acendido.
- **Se actualizaches desde a 2.0**, ofrécese nas novidades, en **Panel web**, co botón **Acender**: lévate a **Extras** e alí o acendes.
- **Se non o marcaches**, ponlo desde **Actualizacións → As miñas apps de Home → Quitadas**, con **Instalar**. Ponse apagado.
- **Se xa o tes**, abre a app **Panel web** e activa **Acendido**, arriba á dereita.

Mentres está acendido hai un aviso fixo, «Panel web acendido», co botón **Apagar**.

## Emparellar o móbil ou o ordenador

1. Na pantalla, abre a app **Panel web**. En **Abrir o panel** saen o enderezo e un código QR.
2. Escanea o código co móbil, ou escribe o enderezo tal como sae, co `:8443` do final. Se o escribes sen `https://`, a pantalla lévate soa á versión segura.
3. A primeira vez, o navegador avisa de que o certificado non é dunha autoridade coñecida. É normal: é desta pantalla. Comproba que a súa pegada (SHA-256) é a da app: está en **Abrir o panel**, ao tocar **Máis detalles**. No navegador vese tocando o aviso ou o cadeado xunto ao enderezo e abrindo os detalles do certificado. Se coincide, continúa.
4. En **Emparella este navegador**, toca **Pedir o código**. Na pantalla sae o código de 6 cifras; vale 2 minutos.
5. Escríbeo en **Código da pantalla**. Se queres, ponlle un nome ao aparello, para recoñecelo despois na lista.
6. Toca **Emparellar**.

Xa estás no panel. As seguintes veces ese navegador entra directamente, sen código.

> [!TIP]
> Se na pantalla sae un código que non pediches, toca **Pechar** e ese código deixa de valer. Alguén da túa rede, tamén o móbil dun convidado conectado á túa wifi, está tentando emparellar un navegador.

## Que se pode facer

| Parte | Que hai |
| --- | --- |
| Agora | Que se ve na pantalla e se vai ben ou hai algo que mirar. Cun toque: a pantalla, **Lareira**, **Non molestar**, **Micrófono**, **Proxectar** e **Espertador**. Tamén o brillo, o volume e a música que soa |
| Pantalla | Como a queres ver: Android, Home ou Cupertino. Con Cupertino, a **Esfera**; con Home, que pezas saen. E o que se ve en repouso: a cidade do tempo, a noite e o brillo, a choiva e os voos e **Festas e aniversarios**. O fondo e as noticias saen con Android e con Home; o reloxo e o deseño, só con Android. Ademais, **Letra** e **Espertador** |
| Voz e son | Quen che contesta, a palabra de activación, os idiomas de Voz, o volume das alarmas e **Altofalante para o teu móbil** |
| Proxectar | Acendelo ou apagalo, quen pode enviar, cortar o que se recibe e **Enviar á tele** |
| Xogos | Con [Arcade](arcade.md) na pantalla: subir xogos, abrilos alí, gardar unha copia das partidas ou devolvela, as coleccións e borrar |
| Versións | Se Home está ao día, baixar e instalar a versión nova e cada canto busca soa. E as **Apps de Home**, cada unha co seu estado, para poñela, quitala, parala ou reiniciala |
| Sistema | Como vai por dentro, o **Rexistro de Android**, sen datos persoais, **Idioma, hora e nome**, **Privacidade**, quen entra no panel, os últimos cambios e **Reiniciar…**, con dúas confirmacións no navegador e unha conta atrás de 15 segundos na pantalla, con **Cancelar** |
| Axuda | Co botón de arriba: o **Manual de Home**, o mesmo da app Axuda, para buscar nel e lelo no idioma da páxina. Coa app Axuda na pantalla, tamén **Contar un problema** e **Os meus informes** |

O que nunca se pode facer desde o panel: cambiar a wifi ou o seu contrasinal, a depuración ADB, o root ou os certificados; poñer ou quitar apps que non sexan de Home; usar a cámara ou escoitar polo micrófono.

## Contar un problema desde o navegador

En **Axuda → Contar un problema** contas un fallo sen achegarte á pantalla. Non o envía o navegador: envíao a app Axuda da pantalla, igual que se o contases alí, e queda na súa lista **Os meus informes**.

1. En **De que é?**, escolle a parte de Home que falla.
2. En **Que pasa**, conta que facías, que esperabas e que pasou.
3. Se queres, marca **Achegar o rexistro do sistema**.
4. Toca **Revisar**. En **Así se envía** ves exactamente o que vai saír da pantalla, xa sen correos, enderezos web, IP, MAC, nomes da rede da casa nin claves de acceso.
5. Toca **Enviar**. Dáche un código, como `H-7K3Q2M`. A resposta sae en **Os meus informes**, aquí e na app Axuda.

> [!NOTE]
> Sen a app Axuda na pantalla, esta parte non sae; o manual, si. Máis en [Contar un problema](contar-un-problema.md).

## Seguro dentro da casa

- Só escoita na wifi da casa e rexeita o que non veña da casa. Non abre nada no router nin pasa por ningunha nube.
- Todo vai cifrado (HTTPS), cun certificado propio desta pantalla. A súa chave gárdase no almacén de chaves de Android e nunca sae da pantalla.
- Cada cambio sae un momento na pantalla e queda apuntado en **Últimos cambios**, co aparello que o fixo.
- Un navegador que non se usa en 90 días ten que volver emparellarse.

## Se non deixa emparellar

| O que pasa | Que facer |
| --- | --- |
| Non sae o código na pantalla | Abre a app **Panel web** na pantalla e toca **Emparellar**: sae o código que está en uso ou un novo |
| «Ese non é o código. Quedan … intentos.» | Mira ben o código da pantalla e escríbeo outra vez |
| «O código caducou. Pide outro.» | Pasaron os 2 minutos: toca **Pedir o código** outra vez |
| «Demasiados intentos con ese código. Pide outro.» | Pide un código novo |
| «Desde este aparello xa non quedan intentos con este código…» | Cada aparello ten 2 intentos por código. Agarda a que caduque, aos 2 minutos, e pide outro |
| «Fallaron varios códigos seguidos…» | Abre a app **Panel web** na pantalla e toca **Emparellar** |
| «Agarda … segundos antes de pedir outro código.» | Agarda o que di e volve pedilo |
| «Xa hai 12 aparellos emparellados. Quita algún desde a pantalla.» | Na app, en **Aparellos emparellados**, quita algún que xa non uses |

## Quitar un aparello ou apagar o panel

- **Na pantalla**, na app **Panel web**: en **Aparellos emparellados**, toca **Quitar** nun ou, se hai máis dun, **Quitar todos**.
- **No navegador**: en **Sistema → Quen entra neste panel**, toca **Quitar** no que queiras, ou abaixo **Desemparellar este navegador**. Ese navegador volve pedir o código.
- **Apagalo**: toca **Apagar** no aviso ou desactiva **Acendido** na app. Apagado, non hai nada escoitando.
- Se cres que alguén ten unha copia do certificado, na app, en **Abrir o panel → Máis detalles**, toca **Facer un certificado novo** e confírmao con **Facer un novo**. A pegada cambia e cada navegador avisará unha vez máis.

## Quitalo ou volver poñelo

O panel web desinstálase coma calquera app, e vólvese poñer desde **Actualizacións → As miñas apps de Home → Quitadas**. Tes os pasos en [Quitar ou volver poñer apps](quitar-o-poner-apps.md).

- Ao volver poñelo instálase apagado: abre a app e activa **Acendido**.
- A pantalla fai outro certificado: cada navegador avisará unha vez máis e haberá que emparellalos de novo.
- Ao actualizar o panel, en cambio, o certificado non cambia e os navegadores seguen entrando sen código.
