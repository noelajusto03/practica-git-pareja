# Entrega: Git en pareja

> Copiad esta plantilla como `ENTREGA.md` en la raíz de vuestro repositorio y sustituid todas las indicaciones por vuestro contenido.

## Pareja y repositorio

- Integrante A: Noela Pereira Justo
- Usuario de GitHub de A: noelajusto03
- Integrante B: Lunna Mendonça Miranda
- Usuario de GitHub de B: lunna615
- Repositorio compartido: [practica-git-pareja](https://github.com/noelajusto03/practica-git-pareja)

## Pull requests

| Propuesta                        | Enlace                                                     | Autoría | Revisión | Resultado                                                               |
| -------------------------------- | ---------------------------------------------------------- | ------- | -------- | ----------------------------------------------------------------------- |
| Saludo B (primera en integrarse) | https://github.com/noelajusto03/practica-git-pareja/pull/3 | B       | A        | Aprobada e integrada en main (sin conflictos)                           |
| Saludo A y resolución            | https://github.com/noelajusto03/practica-git-pareja/pull/2 | A       | B        | Conflicto resuelto en script.js, revisada, aprobada e integrada en main |
| Mejora propia del reto final     | https://github.com/noelajusto03/practica-git-pareja/pull/4 | B       | A        | Revisada, aprobada e integrada en main                                  |

El enlace a la PR de esta documentación se entregará también en el aula virtual.

Para el reto final no hacen falta capturas adicionales: su PR debe explicar qué cambia, por qué y cómo probarlo, y mostrar la revisión de la otra persona.

## Evidencias explicadas

Guardad las imágenes en `evidencias/`. Para cada evidencia, indicad quién ejecutó la operación, qué ocurrió y qué demuestra. Sustituid los nombres de archivo de ejemplo por los reales.

### 1. Push de A rechazado sin conflicto posterior

![Push de A rechazado](evidencias/01-push-rechazado.png)

Explicación:
En esta evidencia comprobamos que el repositorio local y el remoto estaban sincronizados. Ejecutamos git fetch para consultar los cambios, git merge para integrarlos y finalmente git push para subirlos. Git indicó «Everything up-to-date», lo que significa que no había cambios pendientes de enviar ni conflictos.

### 2. Conflicto de color antes de resolver

![Marcas del conflicto y estado](evidencias/02-conflicto-color.png)
![Marcas del conflicto y estado](evidencias/002-conflicto-color.png)

Explicación: Ambas editamos --color-principal en style.css (#E69DFB vs. #c82a54). Al integrar origin/main, Git detuvo el merge y añadió las marcas de conflicto (<<<<<<<, =======, >>>>>>>), demostrando el bloqueo por edición concurrente en la misma línea.

### 3. Integración de las ramas del nivel 2

![Gráfico de ramas](evidencias/03-grafico-ramas.png)

Explicación: A integró la rama mejora/movil en main con --no-ff, subió los cambios y sincronizó el remoto con git pull y git fetch, verificando las ramas creadas con git branch -a.

### 4. Conflicto de la PR de A y revisión de la resolución

![Conflicto del saludo](evidencias/04-conflicto-saludo.png)

![Revisión posterior a la resolución](evidencias/05-revision.png)

Enlace al comentario o revisión:

Explicación: Al integrarse antes el saludo de B, A sincronizó main en propuesta/saludo-a, resolvió el conflicto en script.js acordando un texto común, verificó con git diff --check y subió el commit (446dd48) para que B lo revisara antes de aprobar la PR.

### 5. Resultado final y sincronización

![Web final](evidencias/06-web-final.png)

Incluid también una captura de cada terminal con `git status` y `git rev-parse HEAD`, o una imagen legible que reúna ambas:

![Comprobación de A](evidencias/07-estado-a.png)

![Comprobación de B](evidencias/08-estado-b.png)

Explicación: Se muestra la web final tras integrar la PR #4 del reto final (7d9c358) junto con el estado limpio del repositorio y el commit HEAD sincronizado con origin/main en ambas terminales. (Recordad actualizar 07-estado-a.png en main para que muestre el mismo hash 7d9c358 que B).

## Respuestas razonadas

### Pregunta 1. Rechazo sin conflicto

¿Por qué se rechazó el push de A si no habíais editado el mismo archivo? ¿Qué hicieron `fetch`, `merge` y `push`? ¿Qué permitió observar `log`?

- Redacta: Integrante A (Noela Pereira Justo)
- Revisa: Integrante B (Lunna Mendonça Miranda)
- Respuesta: Se rechazó porque origin/main tenía commits nuevos de B que A aún no tenía en local, y Git evita sobrescribir el historial remoto. git fetch descargó esos cambios sin alterar los archivos; git merge los unió automáticamente al editarse archivos distintos; y git push subió el resultado. git log permitió ver la bifurcación entre ambas ramas y comprobar que convergían tras el merge.

### Pregunta 2. Conflicto de contenido

¿En qué se diferencia este caso del anterior? ¿En qué momento apareció el conflicto: al hacer push o al integrar? ¿Qué papel tuvieron `add` y `commit` al resolverlo?

- Redacta: Integrante B (Lunna Mendonça Miranda)
- Revisa: Integrante A (Noela Pereira Justo)
- Respuesta: Se diferencia en que aquí ambas modificamos exactamente la misma línea en style.css. El conflicto surgió al intentar integrar (merge), no al hacer push. Tras editar el archivo manualmente, git add lo marcó como resuelto en staging y git commit cerró la fusión registrando la versión definitiva.

### Pregunta 3. Trabajo en ramas

¿Por qué subir una rama no cambió `main`? ¿A qué rama afectó cada merge? ¿Para qué sincronizó A su `main` antes de integrar el pie?

- Redacta:Integrante A (Noela Pereira Justo)
- Revisa: Integrante B (Lunna Mendonça Miranda)
- Respuesta: Subir una rama crea un puntero independiente en el remoto sin afectar a main. Cada merge modificó únicamente la rama activa en ese momento (main). A sincronizó main con origin/main antes de integrar el pie para incorporar primero los cambios de la mejora móvil ya subidos al remoto y evitar divergencias.

### Pregunta 4. Pull requests y revisión

¿Qué diferencia hay entre hacer push de una rama, abrir una PR, aprobarla e integrarla? ¿Por qué fue necesario probar y revisar el resultado de la resolución antes de integrar la PR de A?

- Redacta: Integrante B (Lunna Mendonça Miranda)
- Revisa: Integrante A (Noela Pereira Justo)
- Respuesta: Hacer push publica commits; abrir una PR solicita revisión antes de tocar main; aprobarla valida el código; e integrarla aplica los cambios a main. Fue necesario revisar y probar la PR de A tras resolver el conflicto en script.js para asegurar que no quedaban marcas de error y que el botón seguía funcionando en el navegador.

### Pregunta 5. Comparar formas de colaborar

Comparad el trabajo directo en `main`, las ramas con merge local y las PR. ¿Qué errores ayuda a detectar cada forma de trabajo? ¿Cuál elegiríais para un proyecto con más personas y por qué?

- Redacta: Integrante A (Noela Pereira Justo)
- Revisa: Integrante B (Lunna Mendonça Miranda)
- Respuesta: Trabajar directo en main es rápido pero arriesgado al no tener filtros. Las ramas locales aíslan cambios y detectan conflictos antes de unir, pero sin revisión ajena. Las PR añaden revisión por pares y control de calidad. Para un equipo grande elegiríamos ramas con Pull Requests para proteger main, evitar fallos en producción y documentar cada aprobación.

## Reflexiones individuales

### Integrante A

Un error o dificultad real, cómo lo investigué y qué haría para colaborar mejor. Si no hubo errores adicionales, una duda y cómo la resolví:

Durante la práctica tuve dificultades al resolver algunos conflictos de GIT, especialmente al integrar cambios de diferentes ramas. Al principio me costó entender qué versión debía conservar, pero comparando los cambios y utilizando las opciones de resolución de VS Code conseguí solucionarlo.

He aprendido que es importante revisar los cambios antes de integrarlos y comunicarse con la otra persona para evitar errores.

### Integrante B

Un error o dificultad real, cómo lo investigué y qué haría para colaborar mejor. Si no hubo errores adicionales, una duda y cómo la resolví:

Una de las dificultades fue comprender cómo funcionaban las Pull Requests y la integración de cambios entre ramas. Investigando y practicando conseguimos entender mejor el proceso y resolver los problemas que fueron apareciendo.

Para colaborar mejor, sería conveniente revisar los cambios de forma conjunta antes de aceptar las Pull Requests y mantener una buena comunicación durante todo el trabajo.

## Comprobación de la pareja

- [x] Hemos comprobado que todos los enlaces y las imágenes funcionan en GitHub.
- [x] No hay tokens, contraseñas ni datos personales innecesarios en las capturas.
- [x] Se ven aportaciones y revisión de ambas personas.
- [x] B ha resuelto el conflicto de color y A el del saludo; la pareja ha revisado el resultado.
- [x] La PR del reto final está integrada y contiene descripción, prueba y revisión concreta.
- [x] Hemos probado la web final.
