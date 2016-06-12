La mayoría de las aplicaciones y software CFW están diseñados para funcionar en una versión de la SysNAND entre 9.0.0 y 9.2.0. Si estás en una versión bajo 9.0.0, tendrás que usar esta guía para actualizar tu 3DS sin tener que ir hasta el firmware más actual.

Si estás en entre la versión 9.0.0 y 10.7.0, puedes seguir [estas](https://github.com/Plailect/Guide/wiki/Get-Started) instrucciones.

Si ya tienes una RedNAND configurada, esta guía solo trata de SysNAND y todas las instrucciones se ejecutan o se aplican a la SysNAND.

Ten en cuenta que los términos EmuNAND y RedNAND se refieren a distintas implementaciones del [mismo concepto](http://3dbrew.org/wiki/NAND_Redirection).

Esta sección de la guía es solo una parte de la sección [Actualización a 9.2.0](https://github.com/Plailect/Guide/wiki/9.2.0-Update).

#### Lo necesario

* La última versión de [OTPHelper](https://github.com/d0k3/OTPHelper/releases/)

#### Instrucciones
1. Copia `arm11.bin` y `arm9.bin` del zip de OTPHelper a la raíz de la tarjeta SD.
2. Ve a http://dukesrg.github.io/2xrsa.html?arm11.bin en tu 3DS.
3. Se ejecutará OTPHelper, luego selecciona la opción "Dump otp.bin (0x100)".
4. Presiona Select en el menú principal para desmontar tu tarjeta SD.
5. Inserta tu tarjeta SD card en tu PC, luego copia `otp.bin` en un lugar seguro en tu PC.
6. Asegurate que `otp.bin` pese 256 bytes.
7. Copia `otp.bin` en múltiples lugares (tal como almacenamiento online).

Ahora puede hacer lo siguiente **en orden**:
+ Actualiza a 9.2.0 con uno de los métodos en la sección correspondiente de la tabla de actualización a 9.2.0 [aquí](https://github.com/Plailect/Guide/wiki/9.2.0-Update) 
+ Realiza la [Parte 5 - arm9loaderhax](https://github.com/Plailect/Guide/wiki/Part-5-(arm9loaderhax)) 
    + Copia la carpeta 3ds de SafeA9LHInstaller en lugar de los archivos bin arm9 y arm11.
    + Ejecuta SafeA9LHInstaller desde Homebrew menu en vez que desde el navegador.
    + Omite los pasos relacionados con "archivos de emergencia".
    + Omite los pasos relacionados con "RedNAND".
    + Omite la Sección IV y Sección V.
    + Actualiza a la última versión del sistema después de completar la Sección VI.
