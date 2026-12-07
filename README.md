Emergen QR
Tu información vital, disponible cuando más importa. Sin cuentas, sin login, sin servidor.
¿Qué es?
Emergen QR es una aplicación web de un solo archivo que genera insignias con código QR con los datos de emergencia de una persona: grupo sanguíneo, alergias, medicamentos, condiciones importantes y contactos. Quien escanea el QR ve al instante una ficha de rescate y puede llamar o avisar por WhatsApp con su ubicación.
Puedes crear un código por persona: niños, adultos o mayores. Todos los perfiles se guardan en el navegador del dispositivo.
Cómo funciona
Los datos del perfil se comprimen y viajan dentro del propio enlace del QR. No hay base de datos ni servidor: la página lee los datos del enlace y muestra la ficha.
Importante: si cambias un perfil, los QR ya impresos siguen mostrando los datos anteriores. Imprime el QR nuevo. La ficha muestra la fecha de actualización y avisa si tiene más de un año.
Funciones
• Varios perfiles, cada uno con su propia insignia imprimible.
• Descarga de la insignia como imagen PNG, impresión y copia del enlace.
• Vista previa de lo que ve quien escanea.
• Botones de llamada y de WhatsApp con ubicación, si la persona da permiso.
• PIN opcional: cifra medicamentos, condiciones, observaciones y tutor. Nombre, sangre, alergias, aviso y contactos siempre son visibles.
• Aviso del tamaño del QR: bueno, medio o muy denso.
• Exportar e importar un respaldo de todos los perfiles.
• Código de país por defecto para los teléfonos.
• Funciona sin internet después de la primera visita, gracias al service worker.
Archivos
• index.html: la aplicación completa.
• sw.js: service worker para uso sin conexión.
• qrcode.min.js: librería generadora de QR (qrcode-generator 1.4.4), que debes descargar y colocar junto a index.html.
Cómo publicarlo en GitHub Pages
1.  Crea un repositorio nuevo en GitHub.
2.  Sube los tres archivos a la raíz del repositorio.
3.  Entra en Settings, luego Pages.
4.  En Source elige la rama main y la carpeta root, y guarda.
5.  Espera un minuto y GitHub te dará una dirección como https://tuusuario.github.io/emergen-qr/.
6.  Abre esa dirección, ve a «Ajustes y respaldo» y pégala en «Dirección pública de la app».
7.  Crea tus perfiles e imprime las insignias después de guardar esa dirección.
Privacidad y límites
• Cualquiera que fotografíe el QR puede ver los datos visibles. No escribas documento de identidad ni dirección.
• El PIN no se guarda en ningún sitio. Si lo olvidas, los datos protegidos no se pueden recuperar.
• Un PIN corto frena a curiosos, pero no a un atacante decidido.
• Los perfiles viven en el navegador. Exporta un respaldo con frecuencia, porque si se borran los datos del navegador se pierden.
• Un QR muy denso es difícil de leer. Si el aviso sale en rojo, imprímelo más grande o reduce el texto.
Aviso
Emergen QR es un sistema de identificación, no un servicio médico. La información la proporciona el usuario y puede no estar al día. En una emergencia, llama a tu número local de emergencias.