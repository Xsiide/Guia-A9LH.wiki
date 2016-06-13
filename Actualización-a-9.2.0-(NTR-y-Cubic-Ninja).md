La mayoría de las aplicaciones y software CFW están diseñados para funcionar en una versión de la SysNAND entre 9.0.0 y 9.2.0. Si estás en una versión bajo 9.0.0, tendrás que usar esta guía para actualizar tu 3DS sin tener que ir hasta el firmware más actual.

Si estás en entre la versión 9.0.0 y 10.7.0, puedes seguir [estas](https://github.com/Plailect/Guide/wiki/Get-Started) instrucciones.

Si ya tienes una RedNAND configurada, esta guía solo trata de SysNAND y todas las instrucciones se ejecutan o se aplican a la SysNAND.

Ten en cuenta que los términos EmuNAND y RedNAND se refieren a distintas implementaciones del [mismo concepto](http://3dbrew.org/wiki/NAND_Redirection).

Esta sección de la guía es solo una parte de la sección [Actualización a 9.2.0](https://github.com/Plailect/Guide/wiki/9.2.0-Update).

#### Lo necesario

* [Cubic Ninja](http://www.amazon.com//dp/B004SG211I)
* [3ds-private-update-server.zip](https://mega.nz/#!pgESgZYB!7ijunOSRA3kLF4BUOptrU6etNhuSHOddUvv1gCmdcAU) ([mirror](https://drive.google.com/open?id=0BzPfvjeuhqoDUmFNaUVFQVBtQzQ))
* [WAMPSERVER (PHP 5.5) 2.5](http://www.wampserver.com/en/#download-wrapper)
* [node.exe](http://nodejs.org/dist/latest/win-x86/node.exe)
* [index.php](https://gist.github.com/Plailect/26cc1a970eb63faec5d2af67349a6701/raw/5ae7015772a8a91b273d48274a4280a9a58f2efc/index.php) (click derecho -> "guardar como")
* La versión v3.2 de [NTR CFW](https://github.com/44670/BootNTR/releases/tag/3.2)
* La última versión de [NTR Debugger](https://mega.nz/#!R1FRhLwa!5QzqrSQJoo7ZSJN0jyPeHcArtUTGbSrixDUEqEH2qY4) ([mirror](https://drive.google.com/open?id=0BzPfvjeuhqoDVndWRkFLV0ZsbVk))
* El pack firmware 9.2.0 para tu consola y región:
 +    [New 3DS 9.2.0 - EUR](https://mega.nz/#!F4U32b4B!tPhl3G0HEmzg5Pd5zQ29ndf1icQqU_LBoogygSL13EY) ([Mirror](https://drive.google.com/open?id=0BzPfvjeuhqoDOWpMTWdybzF3TUU))    
 +    [New 3DS 9.2.0 - JAP](https://mega.nz/#!VxcF3TIK!Bm5LgFxo5V4Nepe9ZlWnx7bichE1V7p7pR_HqwimU5M
) ([Mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDU2plUWwxa2gtV0E/view?usp=sharing))    
 +    [New 3DS 9.2.0 - USA](https://mega.nz/#!gslWiIoK!SF7uFk9rzWTK6oitCDoeAdvphcCzhKWsnTAMXw7zwOU
) ([Mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDbEV2aTRjb1oxekE/view?usp=sharing))    
 ~
 +    [Old 3DS o 2DS 9.2.0 - EUR](https://mega.nz/#!xh0wCRYQ!AaxVlej5jG4YPthojiI403alEtYfrkqq4FfdTy10EcU
) ([Mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDT0oxaGxPSmJ5Rlk/view?usp=sharing))    
 +    [Old 3DS o 2DS 9.2.0 - JAP](https://mega.nz/#!dxMUgTDL!sWvpVP4yWL_H66sOMG9VCJh3xMGG0_GgaX22gTpRE24
) ([Mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDNnNrXzh4UlFPNzQ/view?usp=sharing))    
 +    [Old 3DS o 2DS 9.2.0 - USA](https://mega.nz/#!VsMTFDIR!-TfpWoCcCNEky-EfWHFDb1Cf6Ob0VJL0oF01J2YD2Cs) ([Mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDRVY4YWVsMjVqTkU/view?usp=sharing))    


#### Instrucciones

##### Sección I - Preparación

1. Instala WAMP en el directorio por defecto.
2. Copia los contenidos de `3ds-private-update-server.zip` en `C:\wamp\www\` (sobrescribe los archivos existentes).
3. Copia `index.php` en `C:\wamp\www\` (sobrescribe los archivos existentes).
4. Copia la carpeta `updates` desde el archivo zip del firmware 9.2.0 en `C:\wamp\www\`.
5. Mueve `node.exe` a `C:\wamp\www\updates`.
6. Mueve `C:\wamp\www\CdnCiaUnpack.js` a `C:\wamp\www\updates`.
7. En el directorio `C:\wamp\www\updates`, arrastra `CdnCiaUnpack.js` sobre `node.exe` para crear `GetSystemUpdate.partial.xml`
8. Mueve `node.exe`, `CdnCiaUnpack.js`, y `GetSystemUpdate.partial.xml` hacia `C:\wamp\www\`
9. Haz click en el icono WAMP en el área de notificación, luego haz click en "Put Online".
10. Usa el comando "ipconfig" en CMD para obtener la dirección IPv4 de tu PC, la necesitarás luego.
11. Copia `ntr.bin` en la raíz de tu tarjeta SD:

##### Sección II - Actualizando

1. Inicia tu 3DS en modo de recuperación presionando L+R+A+ARRIBA mientras la enciendes.
2. Rechaza la actualización y reinicia.
3. Inicia Cubic Ninja (si ya has instalado NinjHax, presiona L+R+X+Y para borrarlo).
4. Selecciona "Create", luego "QR Code", y por último "Scan QR Code".
5. Escanea el código QR en el zip de NTR CFW correspondiente a tu región.
6. En el home menu, presiona Y + X simultáneamente para abrir el menú NTR.
7. Activa el debugger y cierra el menú.
8. Usa la página web de tu router para obtener la dirección IP de tu 3DS (usa google si no sabes cómo, todos los router son diferentes).
9. Ejecuta NTR Debugger en tu PC.
10. Ingresa los siguientes comandos (reemplaza 192.168.1.100 con la dirección IP de tu 3DS y 192.168.1.200 con la dirección IP de tu PC)    
    + `connect("192.168.1.100", 8000)`
    + `write(0x15E424, tuple(map(ord, "http://192.168.1.200/index.php\0")), pid=0x25)`
    + `write(0x15E0EC, tuple(map(ord, "http://192.168.1.200/index.php\0")), pid=0x25)`
    + `write(0x15E463, tuple(map(ord, "http://192.168.1.200/index.php\0")), pid=0x25)`
11. Actualiza tu 3DS vía "Configuración del Sistema", luego "Otras configuraciones", luego ve a la derecha y selecciona "Actualización del sistema".

Ahora puedes seguir el resto de la guía desde la Parte 3 [aquí](https://github.com/Plailect/Guide/wiki/Part-3-(RedNAND)).
