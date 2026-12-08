OXTAR ARENA — PROTOTIPO 0.1
===========================

PLATAFORMA OBJETIVO: Android (pantalla horizontal recomendada)
CÁMARA: tercera persona
MOTOR VISUAL: Three.js 3D en navegador

QUÉ INCLUYE ESTA PRIMERA VERSIÓN
- Escena 3D estilizada con isla, vegetación, casas explorables y torre.
- Personaje OXTAR modelado en 3D con geometría suave.
- Cámara de tercera persona.
- Joystick táctil, giro de cámara por deslizamiento y disparo continuo manteniendo pulsado.
- Recarga, salto y mira central.
- Bots enemigos de prueba.
- Cofres interactivos con monedas, salud o munición.
- Zona azul circular que se cierra y causa daño fuera de ella.
- Menú, selección visual de personajes, tienda y saldo persistente.
- Cofre de personajes (500 monedas) y cofre de armas (300 monedas).
- Imágenes originales proporcionadas para los retratos de personajes.

IMPORTANTE — ESTADO REAL DEL PROYECTO
Esta es una primera versión jugable de prueba, no el juego online completo.
Los modos 4 vs 4 y Zombies, el multijugador por internet, las copas/rangos, skins/emotes, audio final, optimización avanzada y APK nativo todavía no están implementados.
Los enemigos actuales son bots locales. El saldo se guarda en el almacenamiento del navegador.

CÓMO PROBAR EN ANDROID
1. Extrae OXTAR_ARENA.zip.
2. Sube la carpeta OXTAR_ARENA a un repositorio de GitHub.
3. Activa GitHub Pages en Settings > Pages > Deploy from a branch > main > /root.
4. Abre la URL HTTPS que GitHub Pages te entregue desde Chrome en Android.
5. Pon el teléfono en horizontal y pulsa JUGAR BATTLE ROYALE.

También puedes ejecutar el proyecto desde cualquier servidor web estático. No abras index.html como archivo local si el navegador bloquea la carga del motor 3D externo.

CONTROLES
- Joystick inferior izquierdo: caminar.
- Deslizar en la parte derecha de la pantalla: girar cámara.
- DISPARAR: mantener presionado para disparo continuo.
- RECARGAR: recarga el cargador.
- SALTAR: salto.
- ABRIR: abrir un cofre cuando estás cerca.

PRÓXIMAS ETAPAS PROPUESTAS
1. Pulir el movimiento, colisiones, animaciones y rendimiento en Android.
2. Añadir selector real de personajes y modelos 3D propios para Gorilla, Playnex, Pats y Moss.
3. Añadir inventario, armas recogibles, curación y botín de suelo.
4. Crear el modo Zombies y el modo 4 vs 4.
5. Integrar backend, cuentas, matchmaking, multijugador, copas y rangos.
6. Empaquetar y probar una APK Android.

PREPARAR UNA APK NATIVA (REQUIERE PC)
El paquete incluye una configuración inicial de Capacitor. Para generar una APK se necesita una computadora con Node.js, Android Studio y Android SDK:
1. Descomprime el proyecto.
2. Abre una terminal dentro de la carpeta OXTAR_ARENA.
3. Ejecuta: npm install
4. Ejecuta: npx cap add android
5. Ejecuta: npx cap sync android
6. Ejecuta: npx cap open android
7. En Android Studio, compila y ejecuta en un teléfono conectado o genera el APK.
Esta configuración prepara el contenedor Android, pero no contiene una APK compilada.
