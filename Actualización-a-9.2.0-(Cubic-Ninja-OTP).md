La mayoría de las aplicaciones y software CFW están diseñados para funcionar en una versión de la SysNAND entre 9.0.0 y 9.2.0. Si estás en una versión menor a 9.0.0, tendrás que usar esta guía para actualizar tu 3DS sin tener que instalar el firmware más actual.

Si estás en entre la versión 9.0.0 y 10.7.0, puedes seguir [estas](https://github.com/Plailect/Guide/wiki/Get-Started) instrucciones.

Si ya tienes una RedNAND configurada, esta guía solo trata de SysNAND y todas las instrucciones se ejecutan o se aplican a la SysNAND.

Ten en cuenta que los términos EmuNAND y RedNAND se refieren a distintas implementaciones del [mismo concepto](http://3dbrew.org/wiki/NAND_Redirection).

Esta sección de la guía es solo una parte de la sección [Actualización a 9.2.0](https://github.com/Plailect/Guide/wiki/9.2.0-Update).


#### Lo necesario

* [Cubic Ninja](http://www.amazon.com//dp/B004SG211I)
* [code.bin](https://mega.nz/#!90ExEJBa!_w5KYJIEM4NX0C5YwjCNSkt0nR2Bj-wc9C58fB3dFu0) ([mirror](https://drive.google.com/open?id=0BzPfvjeuhqoDdjBMRGV5TW85aVk))
* [load.bin](https://mega.nz/#!lss0VQwY!eDBMwrbpw3wapA82cNOYCJOAxYQPoHZz0AuW-dMOIqo) ([mirror](https://drive.google.com/open?id=0BzPfvjeuhqoDeF9NbVZOTjdKRlU))
* Código QR:

![QR Code](https://i.imgur.com/7Q35Tuy.png)


#### Instrucciones

1. Copia `code.bin` en la raíz de tu tarjeta SD.
2. Copia `load.bin` en la raíz de tu tarjeta SD.
3. Inicia Cubic Ninja.
4. Selecciona "Create", luego "QR Code", y por último "Scan QR Code".
5. Escanea el Código QR de la sección "Lo necesario".
6. Inserta la tarjeta SD en tu PC, luego copia `otp.bin` en un lugar seguro en tu PC.
7. Asegúrate que `otp.bin` pese 256 bytes.
8. Respalda `otp.bin` en múltiples lugares (tal como almacenamiento online).


Ahora puedes hacer lo siguiente **en orden**:
+ Actualiza a 9.2.0 con uno de los métodos en la sección correspondiente de la tabla de actualización a 9.2.0 [aquí](https://github.com/Plailect/Guide/wiki/9.2.0-Update) 
+ Realiza la [Parte 5 - arm9loaderhax](https://github.com/Plailect/Guide/wiki/Part-5-(arm9loaderhax)) 
    + Copia la carpeta 3ds de SafeA9LHInstaller en lugar de los archivos bin arm9 y arm11.
    + Ejecuta SafeA9LHInstaller desde Homebrew menu en vez que desde el navegador.
    + Omite los pasos relacionados con "archivos de emergencia".
    + Omite los pasos relacionados con "RedNAND".
    + Omite la Sección IV y Sección V.
    + Actualiza a la última versión del sistema después de completar la Sección VI.