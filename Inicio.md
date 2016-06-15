##[AGE (a9lh guide enhancement)](http://bob.me.tz/age/)

[**Guía original en inglés por Plailect**](https://github.com/Plailect/Guide/wiki)


#### Lee todas las páginas introductorias antes de empezar.

**Antes de empezar con la guía, debes saber los riesgos del hacking de 3DS: CADA VEZ que modificas tu sistema, hay un riesgo potencial de un brick NO RECUPERABLE. Son raros, pero existiendo la posibilidad asegúrate de seguir EXACTAMENTE TODAS las instrucciones de la guía.**

Esta guía está diseñanda para ayudar al usuario a llevar una 3DS completamnete no modificada desde el firmware original a un firmware personalizado (CFW: Custom Firmware) potenciado por arm9loaderhax (el cual permite control total del dispositivo para cosas tales como instalar software en el home menu).

**Hay confusión entre los usuarios acerca de los dispositivos que poseen y sus nombres. Mira [esta](https://github.com/Plailect/Guide/wiki/Device-Info) página para ver imágenes de cada tipo de 3DS.**

Esta guía funciona con New 3DS, Old 3DS, y 2DS en las regiones EUR, JPN, o USA con firmware 11.0.0 o menor.

Esta guía usa arm9loaderhax, el método más nuevo y mejor de Custom Firmware que nos da control total del sistema en milisegundos durante el boot, similar al efecto de BootMii para la Wii. Los beneficios de esto son numerosos, y como tal, se recomienda utilizar esta guía sobre cualquier otra que se base en software obsoleto (tal como menuhax o rxTools). (Usamos rxTools en la guía de actualización a 9.2.0 porque ningún otro soporta versiones de firmware tan antiguas).

Esta guía te llevará por los pasos para conseguir un punto de entrada al Homebrew Launcher, realizar el downgrade a 9.2.0 para habilitar exploits ARM9-kernel que fueron bloqueados, el downgrade a 2.1.0 para obtener el OTP-único, y después, la instalación de arm9loaderhax + Luma3DS para tener homebrew permanente en SysNAND y un verdadero firmware personalizado.

**Si todo va según lo previsto, no se perderá ningún dato y terminarás con todo lo que comenzaste (se preservarán juegos, NNID, partidas guardadas, etc.).**

Las regiones China, Korea, y Taiwan se lanzaron con versiones 4.X lo cual es posterior al bloqueo del OTP, y como tal *no permite* el downgrade para obtener el OTP o utilizar arm9loaderhax.

Una gran parte de esta guía es demorosa debido a las extracciones de la NAND y downgrades, por lo que todo el proceso puede tomar *varias* horas gracias a la lentitud del procesador de la 3DS.

Las regiones C, K, y T son capaces de cambiar temporalmente a T, E o J, pero esto está fuera del alcance de esta guía.

Esta guía fue escrita por Plailect con un proceso de perfeccionamiento y el software desarrollado por la buena gente de [#Cakey en Freenode](http://webchat.freenode.net/?channels=%23Cakey). Ve la página de créditos para los créditos completos, esta guía no existiría sin ellos.

Sha256Sum | Archivo Zip
:---: | :---:
<sub>5736ec8d40303b549f11c06b3811817531e17646a91ee2bb0d94afff69cf3a4e</sub> | <sub>2.1.0E(Full).zip</sub>
<sub>95520c64f3b42a13b8bf266b86edbef9e3ec5e32643ebb6c97f846c2a2647980</sub> | <sub>2.1.0J(Full).zip</sub>
<sub>919e4423a45e019b1984ca7da341ac39282e7992fae62ea37d385b37a8ac621f</sub> | <sub>2.1.0U(Full).zip</sub>
<sub>e7fbaf4ee01b81a3c2297028ef3fddc002f6933bfd20c2453bc6137bda89e5fd</sub> | <sub>9.2.0-20E(Full)_n3DS.zip</sub>
<sub>79407686741732f90db30cd591254f1c591df2dbd9787be78a03b1aceef9f2fe</sub> | <sub>9.2.0-20E(Full).zip</sub>
<sub>9ba7bc4eeab39b484e710d7ad05bfeae3b143812d85bbe128f283a79aa1ba80b</sub> | <sub>9.2.0-20J(Full)_n3DS.zip</sub>
<sub>14c74b462f2db9ba0bdcf1060bfd89345ac9cf863a35092baadd503d6040b837</sub> | <sub>9.2.0-20J(Full).zip</sub>
<sub>38ea53d81763408178d796492d6397cfc1eae422a8a2a4b1270678e1ab30043c</sub> | <sub>9.2.0-20U(Full)_n3DS.zip</sub>
<sub>ff6e7ced330120cdc34cba4536e4ec6609653234d5414f2a727263dfabfe46a3</sub> | <sub>9.2.0-20U(Full).zip</sub>
