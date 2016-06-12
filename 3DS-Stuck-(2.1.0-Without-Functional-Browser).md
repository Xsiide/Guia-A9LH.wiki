**SI TIENES UNA NEW 3DS Y DE ALGUNA MANERA ESTAS EN  2.1 SIN UN BACKUP DE LA NAND O CON UN NAVEGADOR NO FUNCIONAL, NO ACTUALICES LA CONSOLA. SI ACTUALIZAS DESDE UNA NEW 3DS 2.1 A UNA VERSION SOBRE 6.X, OBTENDRÁS UN BRICK. POR AHORA, DEBES RESTAURAR UN BACKUP DE LA NAND DE ALGUNA CLASE.**

Si realizaste un downgrade a 2.1.0 **en Old 3DS, 2DS o New 3DS** pero por algún motivo tienes un **navegador no funcional**, esta guía es para tí.

Si realizaste un downgrade a 2.1.0 **en Old 3DS o 2DS** pero por algún motivo tienes un **backup de la NAND inservible**, (con o sin un navegador funcional), puedes actualizar a 9.2.0, actualizando vía cartucho a 4.x, y luego siguiendo [esta](https://github.com/Plailect/Guide/wiki/9.2.0-Update) sección.

Si realizaste un downgrade a 2.1.0 **en New 3DS** pero por algún motivo tienes un **backup de la NAND inservible**, (con o sin un navegador funcional), tenemos una solución que implica un truco con la EmuNAND + NCSD / Crypto. Un tutorial de cómo se hace esto se encuentra [aquí](https://gbatemp.net/threads/424476/).

Si realizaste un downgrade a 2.1.0 **en 2DS o New 3DS** y **dejaste apagada la Comunicación Inalámbrica** (con o sin un navegador funcional), puedes restablecer el Wi-Fi removiendo la batería algunos segundos y luego prender la consola.


#### Lo necesario

* Un [cartucho de juego](http://www.3dsdb.com/) que contenga una actualización a 4.X.
* [Decrypt9WIP 20160118](https://github.com/d0k3/Decrypt9WIP/releases/tag/20160118)
* Un backup de la NAND válido de alguna clase.

#### Instrucciones

1. Copia el archivo `Launcher.dat` desde el zip de Decrypt9WIP a la raíz de tu tarjeta SD.
2. Copia tu backup de la NAND a tu tarjeta SD.
3. Ejecuta el cartucho del juego que contiene la actualización a **4.X**.
4. Acepta la actualización cuando se te solicite.
5. Espere a que se reinicie.
6. Abre el navegador y ve a `http://www.reboot.ms/3ds/load.html?Launcher.dat`.
7. Si el exploit es exitoso, se ejecutará Decrypt9.
8. Ve a 'SysNAND File Options', y selecciona 'NAND Restore'.
9. Restaura tu `sysNAND_original.bin`.
