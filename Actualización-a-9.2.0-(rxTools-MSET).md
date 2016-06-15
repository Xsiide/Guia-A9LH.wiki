La mayoría de las aplicaciones y software CFW están diseñados para funcionar en una versión de la SysNAND entre 9.0.0 y 9.2.0. Si estás en una versión menor a 9.0.0, tendrás que usar esta guía para actualizar tu 3DS sin tener que instalar el firmware más actual.

Si estás en entre la versión 9.0.0 y 10.7.0, puedes seguir [estas](https://github.com/Plailect/Guide/wiki/Get-Started) instrucciones.

Si ya tienes una RedNAND configurada, esta guía solo trata de SysNAND y todas las instrucciones se ejecutan o se aplican a la SysNAND.

Ten en cuenta que los términos EmuNAND y RedNAND se refieren a distintas implementaciones del [mismo concepto](http://3dbrew.org/wiki/NAND_Redirection).

Esta sección de la guía es solo una parte de la sección [Actualización a 9.2.0](https://github.com/Plailect/Guide/wiki/9.2.0-Update).


#### Lo necesario

* Una DS flashcard que funcione en tu 3DS
* [RxTools-3.0-beta_2.zip](https://github.com/roxas75/rxTools/releases/download/3.0-beta_2/RxTools-3.0-beta_2.zip)
* [firm.zip](https://mega.nz/#!0tsBlDRa!h-Q1fODAUVWPlptA0hCh_C7fC6KI5KyuPbN2jPDxBU4) ([mirror](https://drive.google.com/open?id=0BzPfvjeuhqoDajMtZ1BxbjFCVEk))
* [slot0x25keyX.bin](https://mega.nz/#!BoFyzbzT!95N9tJXAi8BfPUzlbwuZC8r8S6Sq6oy-UfuAZz3LhHo) ([Mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDZ1VNUHpQd2owUlE/view?usp=sharing))
* La última versión de [Decrypt9WIP](https://github.com/d0k3/Decrypt9WIP/releases/)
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
 +    [Old 3DS or 2DS 9.2.0 - EUR](https://mega.nz/#!xh0wCRYQ!AaxVlej5jG4YPthojiI403alEtYfrkqq4FfdTy10EcU
) ([Mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDT0oxaGxPSmJ5Rlk/view?usp=sharing))    
 +    [Old 3DS or 2DS 9.2.0 - JAP](https://mega.nz/#!dxMUgTDL!sWvpVP4yWL_H66sOMG9VCJh3xMGG0_GgaX22gTpRE24
) ([Mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDNnNrXzh4UlFPNzQ/view?usp=sharing))    
 +    [Old 3DS or 2DS 9.2.0 - USA](https://mega.nz/#!VsMTFDIR!-TfpWoCcCNEky-EfWHFDb1Cf6Ob0VJL0oF01J2YD2Cs) ([Mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDRVY4YWVsMjVqTkU/view?usp=sharing))    


#### Instrucciones

1. Copia la carpeta `rxTools` desde el archivo `RxTools-3.0-beta_2.zip` a la raíz de tu tarjeta SD.
2. Copia la carpeta `firm` desde el archivo `firm.zip` a la carpeta `/rxTools/` en tu tarjeta SD.
2. Copia `slot0x25keyX.bin` en la raíz de tu tarjeta SD.
3. Elimina la carpeta `updates` de la tarjeta SD si existe una.
4. Copia la carpeta `updates` desde el archivo zip del firmware 9.2.0 a la raíz de tu tarjeta SD.
5. Copia sysUpdater.cia desde el zip de sysUpdater en la raíz de tu tarjeta SD.
6. Extrae tu tarjeta SD y colócala en tu 3DS.
8. Copia `Decrypt9.nds` desde el zip de Decrypt9 en tu DS flashcard.
9. Inicia la DS flashcard en tu 3DS.
10. Ejecuta Decrypt9 desde la DS flashcard.
10. Ve a "SysNAND File Options", luego selecciona la opción "Dump Health & Safety" para extraer la aplicación 'Salud y Seguridad' como `hs.app`.
12. Presiona Select para desmontar tu tarjeta SD, luego insértala en tu PC.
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
8. Inserta tu tarjeta SD en tu PC, luego renombra los archivos `sysNAND.bin` y `emuNAND.bin` *(Si tienes uno)* como `sysNAND-OLD.bin` y `emuNAND-OLD.bin` *(Si tienes uno)*
9. Copia `sysNAND-OLD.bin` y `emuNAND-OLD.bin` *(Si tienes un)* en una carpeta segura en tu PC en caso que quieras volver a esta versión.
10. Elimina `sysNAND-OLD.bin` y `emuNAND-OLD.bin` *(Si tienes uno)* de tu tarjeta SD.
18. Reinserta tu tarjeta SD en tu 3DS, luego presiona Start para reiniciar tu 3DS.
7. Copia `rxinstaller.nds` desde la carpeta `mset` del archivo `RxTools-3.0-beta_2.zip` en tu DS flashcard.
9. Inicia la DS flashcard en tu 3DS.
10. Ejecuta RxInstaller desde la DS flashcard.
10. Selecciona la opción correcta para tu versión de sistema:
    + 4.X.X -> "4.x rxTools"
    + 6.X.X -> "6.x rxTools"
11. Ve a Configuración del Sistema, luego "Otras configuraciones", luego "Perfil", luego "Perfil de Nintendo DS" y mantén presionado L mientras inicia rxTools (presiona L nuevamente si aparece un error).
12. Ve a la derecha hasta que aparezca "Advanced Options".
13. Selecciona "Devmode" o "Pasta Mode"
14. Tu 3DS se reiniciará en el home menu.
25. Ejecuta la aplicación Salud y Seguridad (que ahora es FBI).
26. Navega hasta el archivo `sysUpdater.cia` y presiona A para instalarlo.
28. Presiona el botón home para ir al home menu, luego ejecuta la aplicación sysUpdater y presiona A para instalar el FW.

Ahora puedes seguir el resto de la guía desde la Parte 3 [aquí](https://github.com/Plailect/Guide/wiki/Part-3-(RedNAND)).