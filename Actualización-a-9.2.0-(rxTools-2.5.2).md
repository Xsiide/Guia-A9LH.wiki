La mayoría de las aplicaciones y software CFW están diseñados para funcionar en una versión de la SysNAND entre 9.0.0 y 9.2.0. Si estás en una versión menor a 9.0.0, tendrás que usar esta guía para actualizar tu 3DS sin tener que instalar el firmware más actual.

Si estás en entre la versión 9.0.0 y 10.7.0, puedes seguir [estas](https://github.com/Plailect/Guide/wiki/Get-Started) instrucciones.

Si ya tienes una RedNAND configurada, esta guía solo trata de SysNAND y todas las instrucciones se ejecutan o se aplican a la SysNAND.

Ten en cuenta que los términos EmuNAND y RedNAND se refieren a distintas implementaciones del [mismo concepto](http://3dbrew.org/wiki/NAND_Redirection).

Esta sección de la guía es solo una parte de la sección [Actualización a 9.2.0](https://github.com/Plailect/Guide/wiki/9.2.0-Update).


#### Lo necesario

* [slot0x25keyX.bin](https://mega.nz/#!BoFyzbzT!95N9tJXAi8BfPUzlbwuZC8r8S6Sq6oy-UfuAZz3LhHo) ([Mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDZ1VNUHpQd2owUlE/view?usp=sharing))
* [rxTools 2.5.2](https://github.com/roxas75/rxTools/releases/download/2.5.2/release.rar) ([Mirror](http://rxtools.net/php/downloads.php?dl=rxTools%20v2.5.2))
* [Decrypt9WIP 20160118](https://github.com/d0k3/Decrypt9WIP/releases/tag/20160118)
* La última versión de [sysUpdater](https://github.com/profi200/sysUpdater/releases/)
* La última versión de [FBI](https://github.com/Steveice10/FBI/releases/)
* La última versión de [Universal Inject Generator](https://github.com/d0k3/Universal-Inject-Generator/archive/master.zip)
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

2. Copia `slot0x25keyX.bin` en la raíz de tu tarjeta SD.
2. Copia `rxTools.dat` desde el zip de rxTools en la raíz de tu tarjeta SD.
3. Copia `Launcher.dat` y `Decrypt9WIP.dat` desde el zip de Decrypt9WIP en la raíz de tu tarjeta SD.
5. Elimina la carpeta `updates` de la tarjeta SD si existe una.
6. Copia la carpeta `updates` desde el archivo zip del firmware 9.2.0 en la raíz de tu tarjeta SD.
7. Copia sysUpdater.cia desde el zip de sysUpdater en la raíz de tu tarjeta SD.
8. Extrae tu tarjeta SD y colócala en tu 3DS.
9. Inicia el navegador y ve a una de las siguientes URL en tu 3DS:
    + `http://go.gateway-3ds.com/`
    + `http://www.reboot.ms/3ds/load.html?Launcher.dat`
    + `http://dukesrg.github.io/?Decrypt9WIP.dat`
10. Si el exploit es exitoso, se ejecutará Decrypt9.
11. Ve a "SysNAND File Options", luego selecciona la opción "Dump Health & Safety" para extraer la aplicación 'Salud y Seguridad' como `hs.app`.
12. Presiona Select para desmontar tu tarjeta SD card, luego insértala en tu PC.
13. Descomprime Universal Inject Generator, luego copia `hs.app` desde tu tarjeta SD y copia `FBI.cia` desde el zip de FBI en la carpeta `input`.
14. Ejecuta `go.bat`.
15. Copia `FBI_inject_with_banner.app` a la raíz de tu tarjeta SD y reinserta tu tarjeta SD en tu 3DS.
16. Presiona B en Decrypt9, luego ve a "SysNAND File Options" y selecciona la opción "Inject Health & Safety".
17. Presiona abajo una vez para seleccionar `FBI_inject_with_banner.app`, luego presiona A para injectar.
18. Regresa al menú "EmuNAND file options" en Decrypt9 *(Si tienes una configurada)*
19. Realiza un backup de la EmuNAND como `emuNAND.bin` *(Si tienes una configurada)*
19. Ve al menú "SysNAND file options" en el menú principal.
29. Realiza un backup de la SysNAND como `sysNAND.bin`
7. Presiona Select en el menú principal para desmontar tu tarjeta SD.
8. Inserta tu tarjeta SD en tu PC, luego renombra los archivos `sysNAND.bin` y `emuNAND.bin` *(Si tienes una)* como `sysNAND-OLD.bin` y `emuNAND-OLD.bin` *(Si tienes una)*
9. Copia `sysNAND-OLD.bin` y `emuNAND-OLD.bin` *(Si tienes una)* en una carpeta segura en tu PC en caso que quieras volver a esta versión.
10. Elimina `sysNAND-OLD.bin` y `emuNAND-OLD.bin` *(Si tienes una)* de tu tarjeta SD.
18. Reinserta tu tarjeta SD en tu 3DS, luego presiona Start para reiniciar tu 3DS.
19. Ejecuta el navegador y ve a `http://www.reboot.ms/3ds/load.html?rxTools.dat`
20. Si el exploit es exitoso, se ejecutará rxTools y te solicitará presionar el botón R, lo que debes hacer.
21. Permite que se instalen los archivos necesarios.
23. Selecciona `Devmode`
24. Tu 3DS se reiniciará en el home menu.
25. Ejecuta la aplicación Salud y Seguridad (que ahora es FBI).
26. Navega hasta el archivo `sysUpdater.cia` y presiona A para instalarlo.
28. Presiona el botón home para ir al home menu, luego ejecuta la aplicación sysUpdater y presiona A para instalar el FW.

Ahora puedes seguir el resto de la guía desde [aquí](https://github.com/Plailect/Guide/wiki/Get-Started).
