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
9. Inicia el navegador y ve a una de las siguentes URL en tu 3DS
    + `http://go.gateway-3ds.com/`
    + `http://www.reboot.ms/3ds/load.html?Launcher.dat`
    + `http://dukesrg.github.io/?Decrypt9WIP.dat`
10. If the exploit was successful, you will have booted into Decrypt9
11. Go to SysNAND File Options, then select the Dump Health & Safety option to dump Health & Safety to `hs.app`
12. Press Select to eject your SD card, then put it in your computer
13. Extract Universal Inject Generater, then copy both `hs.app` from your SD card and `FBI.cia` from the FBI zip to the `input` folder
14. Double click `go.bat`
15. Copy `FBI_inject_with_banner.app` to the root of your SD card and reinsert your SD card into your 3DS
16. Press B on Decrypt9, then go to SysNAND File Options and select the Inject Health & Safety option
17. Press down once to select `FBI_inject_with_banner.app`, then press A to inject
18. Go back to the EmuNAND file options menu in Decrypt9 *(If you have one)*
19. Backup EmuNAND to `emuNAND.bin` *(If you have one)*
19. Go to the SysNAND file options menu on the main menu
29. Backup SysNAND to `sysNAND.bin`
7. Press Select on the main menu to eject your SD card
8. Put your SD card in your computer, then rename `sysNAND.bin` and `emuNAND.bin` *(If you have one)* to `sysNAND-OLD.bin` and `emuNAND-OLD.bin` *(If you have one)*
9. Copy over `sysNAND-OLD.bin` and `emuNAND-OLD.bin` *(If you have one)* to a safe folder on your computer in case you ever want to revert to this version
10. Delete `sysNAND-OLD.bin` and `emuNAND-OLD.bin` *(If you have one)* from your SD card
18. Reinsert your SD card into your 3DS, then press Start to restart your 3DS
19. Open the browser and go to `http://www.reboot.ms/3ds/load.html?rxTools.dat`
20. If the exploit was successful, you will have booted into rxTools and it will prompt you to press the R button, which you should do
21. Let it install any files it needs to
23. Select `Devmode`
24. Your 3DS will reboot back into the home menu
25. Launch the Health and Safety Application (which is now FBI)
26. Navigate to `sysUpdater.cia` and press A to install
28. Press the home button to go to the home menu, then open the sysUpdater application and press the A button to install

You can now follow the rest of this guide from [here](https://github.com/Plailect/Guide/wiki/Get-Started).
