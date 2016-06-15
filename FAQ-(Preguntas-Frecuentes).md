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
  **A:** You might be able to make do with 4GB, but any smaller is pushing it, because the emuNAND itself will take up about 1GB of your card and NAND backups are large. You may have to unmount your SD to transfer files to or from your computer more frequently than the guide instructs. Do so at your own risk.

+ <a name="faq_ge128gbsd" />**Q:** *Can I use a 128 GB (or larger) SD card?*    
  **A:** Yes, but some users have reported slowdowns when using such large sizes. Note that you cannot format the card with exFAT; you need to format it with FAT32.

+ <a name="faq_movesd" />**Q:** *How do I move to a new SD card at the end of this?*    
  **A:** Just copy all the files to the new SD card.

+ <a name="faq_NNID" />**Q:** *Can I keep my NNID?*    
  **A:** If you start with an NNID and follow every step, you will end up keeping your NNID at the end.

+ <a name="faq_systransfer" />**Q:** *What about System Transfers?*    
  **A:** Once you have completed the guide, you can system transfer to and from an arm9loaderhax'd 3DS or 2DS exactly like you would a regular stock console or EmuNAND (you will lose any non-legitimate games/themes/DLC in the transfer; saves will stay even for games that are lost).

+ <a name="faq_nopc" />**Q:** *Can I do this without a computer (e.g. an Android phone)?*    
  **A:** You may be able to complete up to part 3 of the guide (getting emuNAND running). However, part 4 as of now requires a computer to inject FBI into Health & Safety.

+ <a name="faq_problem" />**Q:** *Help! Something bad happened and now I cannot boot...*    
  **A:** Please look at the [[troubleshooting guide|Troubleshooting]].
