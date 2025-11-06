# https-github.com-ryzendew-AffinityOnLinux
affinity canvas
lo instale si iniciava pero se cerraba 
gemini cli 
log  Primero, voy a comprobar si el repositorio ya está habilitado en tu fichero de configuración /etc/pacman.conf.
✦ Disculpa mi error. No puedo acceder a ficheros de configuración del sistema como /etc/pacman.conf por motivos de seguridad.

  Sin embargo, el problema sigue siendo el mismo: faltan las librerías de 32 bits. Te guiaré para que puedas solucionar este problema tú mismo.

  Paso 1: Habilitar el repositorio `multilib`

  Necesitas editar el fichero /etc/pacman.conf para asegurarte de que el repositorio multilib está activado.

   1. Abre un terminal y ejecuta el siguiente comando para editar el fichero. Puedes usar nano o tu editor de texto preferido:
   1     sudo nano /etc/pacman.conf

   2. Dentro del fichero, busca una sección que se parezca a esto:

   1     #[multilib]
   2     #Include = /etc/pacman.d/mirrorlist

   3. Borra los símbolos de comentario (#) para que quede así:
   1     [multilib]
   2     Include = /etc/pacman.d/mirrorlist

   4. Guarda el fichero y sal del editor (en nano, se hace con Ctrl+X, luego Y y Enter).

  Paso 2: Instalar las librerías

  Ahora que el repositorio está habilitado, puedes instalar las librerías que faltan. Ejecuta este comando en tu terminal:

╭────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────╮
│ ✓  Shell sudo pacman -Syu lib32-mesa lib32-vulkan-intel lib32-gnutls (Installs the missing 32-bit libraries (Mesa for OpenGL, Intel Vulkan driver… │
│                                                                                                                                                    │
│    ... first 329 lines hidden ...                                     
