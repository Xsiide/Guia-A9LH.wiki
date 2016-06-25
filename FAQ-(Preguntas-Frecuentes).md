+ <a name="faq_latestfw" />**Q:** *Estoy en la última versión del firmware, ¿mi consola es hackable?*    
  **A:** Ve [esto](https://www.reddit.com/r/3dshacks/comments/4iry4s/).

+ <a name="faq_n3ds" />**Q:** *¿Tengo que hacer algo diferente para New 3DS, Old 3DS o 2DS?*    
  **A:** En todos los modelos de consolas se hace de la misma forma; OTPHelper autodetecta que modelo estás usando y realiza la acción correcta cuando seleccionas "One Click Setup", incluyendo el desbrickeo de la RedNAND en New 3DS.

+ <a name="faq_updatecfw" />**Q:** *¿Cómo actualizo Luma3DS?*    
  **A:** Utiliza Luma3DS Updater.

+ <a name="faq_rednand" />**Q:** *¿Cuál es la diferencia entre RedNAND y EmuNAND?*    
  **A:** RedNAND y EmuNAND son tipos distintos de [redirección NAND](http://3dbrew.org/wiki/NAND_Redirection) con pequeñas diferencias en la forma que son manejadas de manera interna. La principal ventaja de utilizar RedNAND en vez de EmuNAND es que RedNAND *siempre* usa el menor [tamaño de la NAND](https://github.com/Plailect/Guide/wiki/NAND-Size) que el dispositivo ofrece, independiente del tamaño del chip de la SysNAND. Por ejemplo, un usuario de New 3DS con un chip NAND de 1.8GB solo debe usar 1.2GB para todos los backups de RedNAND.

+ <a name="faq_gatewaysky" />**Q:** *He oído sobre algunas cosas que tengo que pagar (Gateway, Sky3DS, etc), ¿es algo que necesito?*    
  **A:** No. arm9loaderhax es un método superior de carga de hax que se ejecuta tempranamente en el boot y crea la oportunidad para cosas tales como un firmware personalizado real.

+ <a name="faq_gatewaysaves" />**Q:** *¿Cómo transfiero mis partidas guardadas desde una configuración Gateway a una consola con juegos instalados?*    
  **A:** Mira [esto](https://gbatemp.net/threads/425743/)

+ <a name="faq_need" />**Q:** *¿Qué necesito para realizar esta guía?*    
  **A:** Esta guía pueder realizarse completamente con software gratuito y un juego compatible **(si estás en 10.6.0 o 10.7.0)**  
    *Nota: Si estás utilizando un juego como hax, necesitarás usarlo para entrar al Homebrew Launcher en lugar de browserhax o menuhax. Después de completar el downgrade a 9.2.0, no es necesario el juego para completar el resto de la guía.*

+ <a name="faq_risky" />**Q:** *¿Qué tan riesgoso es hackear mi consola?*    
  **A:** Actualmente los bricks son *casi* imposibles a menos que ignores/evites todos los controles de seguridad.

+ <a name="faq_piracy" />**Q:** *¿Puedo piratear juegos con esto?*    
  **A:** [Si](https://github.com/Cruel/freeShop/releases). No me preguntes más sobre piratería de lo que se contesta aquí, hay muchos otros sitios para ello.

+ <a name="faq_piracy_online" />**Q:** *¿Puedo jugar en línea con juegos piratas sin ser baneado?*    
  **A:** Si instalas un archivo CIA, no serás baneado. Si utilizas una flashcard, puedes serlo.

+ <a name="faq_piracy_header" />**Q:** *¿Es necesario lo que se llama 'cabecera privada' (private header)?*    
  **A:** Aquello es solo necesario al usar flashcards, no para juegos instalados como CIA.

+ <a name="faq_homebrew" />**Q:** *¿Puedo ejecutar homebrew y emuladores con esto?*    
  **A:** ¡Sí! Un Firmware personalizado no sólo permite ejecutar el Homebrew Launcher, sino que también permite el hack en todas las versiones, lo que significa que se mantiene incluso con las actualizaciones.

+ <a name="faq_regionfree" />**Q:** *¿Puedo jugar juegos de otras regiones?*    
  **A:** Luma3DS soporta el parche Region Free, que permite instalar juegos de cualquier región sin ningún paso o modificación extra.

+ <a name="faq_updates" />**Q:** *¿Es seguro actualizar el CFW SysNAND?*    
  **A:** Si, pero si te preocupa, puedes esperar hasta que haya una confirmación de que funciona correctamente.

+ <a name="faq_support" />**Q:** *¿Dónde puedo solicitar soporte?*    
  **A:** Para soporte, contáctame o contacta a cualquier operador del canal [#3dshacks en Rizon IRC](https://qchat.rizon.net/?channels=3dshacks&uio=d4).

+ <a name="faq_le4gbsd" />**Q:** *¿Puedo realizar la guía con una tarjeta SD de 4GB (o más pequeña)?*    
  **A:** Puede hacerlo con 4 GB, pero es el tamaño justo, porque la propia emuNAND ocupa 1 GB de la tarjeta y los backups de la NAND son grandes. Puede que tengas que desmontar tu tarjeta SD para transferir los archivos hacia o desde el PC con mayor frecuencia que lo mencionado ne la guía. Hazlo bajo tu propio riesgo

+ <a name="faq_ge128gbsd" />**Q:** *¡Puedo usar una tarjeta SD de 128gb (o mayor)?*    
  **A:** Sí, pero algunos usuarios han reportado ralentizaciones cuando se utiliza este tipo de tarjetas. Ten en cuenta que no se puede formatear la tarjeta en exFAT; se debe formatear en FAT32.

+ <a name="faq_movesd" />**Q:** *¿Cómo cambio a una nueva tarjeta SD al final de la guía?*    
  **A:** Sólo copia todos los archivos a la tarjeta SD nueva.

+ <a name="faq_NNID" />**Q:** *¿puedo mantener mi NNID?*    
  **A:** Si comienzas la guía con un NNID y sigues cada paso, al final mantendrás tu NNID.

+ <a name="faq_systransfer" />**Q:** *¿Que hay sobre la Transferencia de Sistema?*    
  **A:** Una vez completada la guía, puedes transferir el sistema desde y hacia una 2DS/3DS con arm9loaderhax como si fuese una consola stock o con EmuNAND (en la transferencia se perderán los juegos / temas / DLC no legítimos; las partidas guardadas se mantendrán incluso para los juegos borrados).

+ <a name="faq_nopc" />**Q:** *¿Puedo realizar la guía sin un PC (ejm. un teléfono Android)?*    
  **A:** Puedes hacerlo hasta la parte 3 de la guía (configurar una emuNAND). Sin embargo, la parte 4 requiere un PC para inyectar la app "Salud y Seguridad".

+ <a name="faq_problem" />**Q:** *¡Ayuda! Algo malo sucedió y mi sistema no inicia...*    
  **A:** Por favor ve la sección [[Solución de problemas|Troubleshooting]].
