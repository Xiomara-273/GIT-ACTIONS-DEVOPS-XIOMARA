Guía para los compañeros de equipo

¿Para qué sirve? Este archivo establece las reglas del juego para programar. Le dice a tus compañeros exactamente qué comandos usar, cómo nombrar sus comentarios (commits) y cómo evitar borrar accidentalmente el trabajo de los demás al usar Git.

🤝 Guía de Contribución al Proyecto
Para mantener el código limpio, ordenado y evitar conflictos destructivos al fusionar ramas en Git (Merge Conflicts), todos los integrantes del equipo debemos seguir de manera obligatoria los siguientes lineamientos técnicos.

🌿 Flujo de Trabajo en Git (Git Flow)
Para subir tus tareas asignadas o adelantos del código, sigue rigurosamente este protocolo en tu terminal de comandos:

Asegúrate de estar en la rama principal y tener lo último del código:
git checkout main
git pull origin main
Crea una nueva rama local para tu tarea (usa nombres claros y descriptivos):
git checkout -b feature/pantalla-login

Realiza tus avances en Visual Studio Code y comprueba que no tengan errores.
Prepara y guarda tus archivos modificados localmente:
git add .
git commit -m "feat: implementar validaciones en el formulario de login"
Sube tu rama al repositorio remoto en GitHub:
git push origin feature/pantalla-login

✍️ Reglas para Mensajes de Commit (Conventional Commits)
No uses mensajes genéricos como "cambios completos" o "arreglo de código". Los prefijos aceptados para los mensajes de confirmación son:

feat: Cuando agregas una nueva funcionalidad o pantalla al sistema (Ej: feat: agregar vista de perfiles).
fix: Cuando corriges un error o un bug que hacía caer la página (Ej: fix: corregir ruta de redirección al fallar contraseña).
docs: Cuando modificas o creas archivos .md de documentación (Ej: docs: actualizar manual de base de datos).
style: Modificaciones visuales que no alteran la lógica del código (Ej: style: ajustar colores del botón según diseño de Figma).
🛑 Antes de hacer una exposición o entrega:
Asegúrate de que todo el código compile correctamente ejecutando el servidor en modo local. Si tu código causa errores de compilación, repórtalo en el grupo antes de subirlo para que "los chicos" puedan ayudarte a solucionarlo en conjunto.