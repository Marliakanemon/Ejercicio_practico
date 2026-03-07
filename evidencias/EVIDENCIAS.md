¿Qué opciones de protección has configurado?:

1.	Ir al repositorio en GitHub.
2.	Hacer click en la pestaña Settings (Configuración) con el icono de engranaje.
3.	En el menú lateral izquierdo, buscar la sección Code and automation y hacer clic en Branches (Ramas).
4.	Hacer clic en el botón Add branch protection rule (Añadir regla de protección de rama).
5.	En Branch name pattern (Patrón del nombre), escribir exactamente: main
6.	Marcar la casilla que dice Require a pull request before merging (Requerir un pull request antes de fusionar).
o	Nota: Como el PDF dice que no se necesita revisores ni colaboradores, desmarcar la sub-opción "Require approvals" si está marcada.
7.	Paso Clave (Modo Estricto): Busca y marca "Do not allow bypassing the above settings".
8.	Baja al final de la página y haz clic en Create. (Te pedirá tu contraseña de GitHub para confirmar).

¿Por qué es recomendable proteger la rama principal en un proyecto real?

Para evitar que código con errores, bugs o sin revisar llegue directamente a producción, asegurando la calidad del software.

Justificación del .gitignore:

*.log: Se ignoran para evitar subir archivos de registro de ejecución que cambian constantemente, ensucian el historial y solo son útiles en la máquina local.

__pycache__/: Se ignora porque contiene bytecode precompilado generado automáticamente por Python. No es código fuente y cada desarrollador lo generará automáticamente al ejecutar el proyecto en su propio entorno.

# Evidencias finales y documentación

* **Enlace al repositorio de GitHub:** https://github.com/Marliakanemon/Ejercicio_practico

* **Flujo de trabajo seguido:** Se ha utilizado un flujo de trabajo basado en ramas de características (*Feature Branch Workflow*). Ningún cambio se ha subido directamente a `main`, la cual fue protegida con reglas de GitHub. Todo el código se ha desarrollado en ramas paralelas (`feature/*`) y se ha integrado a través de Pull Requests.

* **Resolución del conflicto:** El conflicto se produjo porque dos ramas distintas (`feature/suma` y `feature/resta`) modificaron simultáneamente el mismo archivo (`operations.py`). Git no supo qué versión priorizar. Se resolvió actualizando `main` en local, haciendo un `merge` hacia la rama de resta, editando el archivo manualmente para mantener ambas funciones, y creando un nuevo commit de integración.

* **Funcionamiento del workflow (GitHub Actions):** Se creó un archivo YAML (`demo.yml`) configurado con el disparador `workflow_dispatch`, lo que permite ejecutarlo manualmente desde la interfaz de GitHub. El workflow pide un parámetro de entrada (nombre y apellidos) y lanza un *job* en una máquina virtual Ubuntu que imprime dicho nombre usando un comando `echo` en la consola.
