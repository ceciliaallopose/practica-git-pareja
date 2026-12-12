# Entrega: Git en pareja

## Pareja y repositorio

* **Integrante A:** Cecilia
* **Usuario de GitHub de A:** https://github.com/ceciliaallopose
* **Integrante B:** Rebecca
* **Usuario de GitHub de B:** https://github.com/rebeccacampos
* **Repositorio compartido:** https://github.com/ceciliaallopose/practica-git-pareja

&nbsp;

> **Nota sobre la rama principal:** En nuestro repositorio local y remoto la rama principal creada inicialmente fue `master` (equivalente a `main` en el enunciado de la práctica).

&nbsp;

## Pull requests

| Propuesta | Enlace | Autoría | Revisión | Resultado |
| :---- | :---- | :---- | :---- | :---- |
| Saludo B (primera en integrarse) | https://github.com/ceciliaallopose/practica-git-pareja/pull/1 | B (Rebecca) | A (Cecilia) | Integramos en `master` mediante **commit** de **merge** (`d167c56`).     Cambiamos el texto del saludo en `script.js` de `"¡Hola, equipo!"` a `"¡Bienvenidas y bienvenidos al encuentro de clase!"`. |
| Saludo A y resolución \*con añadido | [https\://github.com/ceciliaallopose/practica-git-pareja/pull/2](https://github.com/ceciliaallopose/practica-git-pareja/pull/2) | A (Cecilia) | A y B (ambas) | *&nbsp;\* Aquí nos adelantamos mediante **merge** (`08d2356`) antes de seguir el orden de resolución previsto, por lo que se revirtió **(revert)**  a continuación para realizar el flujo de conflicto y revisión cruzada correctamente.* |
| Revert Propuesta saludo A y resolución conjunta | [https\://github.com/ceciliaallopose/practica-git-pareja/pull/3](https://github.com/ceciliaallopose/practica-git-pareja/pull/3) | A (Cecilia) | B (Rebecca) | Después del **revert** la PR \#2 (`2eda75d`), generamos la rama `revert-2-propuesta/saludo-a`. A (Cecilia) terminal el conflicto con **`origin/master`** dejando el saludo conjunto acordado (`64b1e1c`), B (Rebecca) aprobó el cambio y lo integró en `master` con un **commit de merge** (`17a7f50`). |
| Mejora propia del reto final | [https\://github.com/ceciliaallopose/practica-git-pareja/pull/4](https://github.com/ceciliaallopose/practica-git-pareja/pull/4) | B (Rebecca) | A (Cecilia) | En este caso integramos en master mediante un  **commit de merge** (`6afc2b1`). Desde la rama `mejora/texto-boton`, B (Rebecca) cambia el texto del botón a `"Saluda a las creadoras"` y elimina el párrafo de prueba `<p> MODIFICACION </p>` en `index.html`. |

El enlace a la PR de esta documentación se encuentra en la rama (`docs/entrega`) de GitHub y se entrega en el aula virtual también.

&nbsp;

## Evidencias explicadas

> **Nota:** Todas las capturas de pantalla enlazadas en este documento se encuentran adjuntas dentro de la carpeta `evidencias/`. Asimismo, en dicha carpeta se incluyen de forma complementaria más capturas ilustrativas adicionales subidas por A (Cecilia) y B (Rebecca), junto con el documento PDF elaborado por B (Rebecca) con todas las capturas paso a paso tomadas a medida que se iba realizando la práctica.


### 1\. Push de A rechazado sin conflicto posterior

![Push de A rechazado](evidencias/01-push-rechazado.png)

> **Explicación:** &nbsp;

**Quién ejecutó la operación:** Cecilia (A) y Rebecca (B), sincronizando el trabajo sobre `master`.

**Qué ocurrió:**

Acciones realizadas por A (Cecilia):

* Accede a su directorio local `~/beccayceci`.  
* Modifica el archivo `index.html`.  
* Confirma los cambios mediante el commit `12e4363`.  
* Intenta subir los cambios con `git push origin master`.  
* Git rechaza el push porque la rama local estaba desactualizada respecto al repositorio remoto.  
* Ejecutó `git fetch origin` para obtener los últimos cambios del repositorio remoto.  
* Ejecutó `git merge origin/master` para integrar los cambios de B(Rebecca).  
* Se generó el commit de fusión `0a84b84`.  
* Finalmente, se realiza el push correctamente, sin conflictos.

Acciones realizadas por B (Rebecca):

* Modifica el archivo `style.css`.  
* Confirma sus cambios y los sube al repositorio remoto mediante un **push.**  
* Sus cambios quedan disponibles en el repositorio remoto para que A(Cecilia) pueda integrarlos.

&nbsp;

**Qué demuestra:** 

Aunque A(Cecilia) recibió un rechazo al intentar subir sus cambios, esto no significaba que existiera conflicto entre los archivos. Como A(Cecilia)  y B(Rebecca) hemos modificado archivos diferentes (`index.html` y `style.css`), Git pudo integrar ambos trabajos automáticamente, sin perder ningún cambio.

&nbsp;

### 2\. Conflicto de color antes de resolver
![Marcas del conflicto y estado](evidencias/02-conflicto-color.png)


> **Explicación:**&nbsp;

**Quién ejecutó la operación:** Rebecca (B), tras haber subido Cecilia (A) su cambio de color.

**Qué ocurrió:**

Acciones realizadas por A (Cecilia):

* Modifica la línea `--color-principal` del archivo `style.css`, con el color `#7c3aed`.  
* Confirma sus cambios mediante el **commit** `96722eb`.  
* Sube sus cambios al repositorio remoto antes que B.

Acciones realizadas por B (Rebecca):&nbsp;

* &nbsp;&nbsp;Accede a su repositorio local `~/practica-git-pareja`.&nbsp;  
* &nbsp;Modifica la misma línea `--color-principal` del archivo `style.css`, eligiendo  un color       diferente: `#059669`.&nbsp;  
* &nbsp;Confirma los cambios mediante el **commit** `61590e6`.  
* &nbsp;Intenta subirlos con `git push origin master`, pero Git rechaza la operación porque A ya había subido sus cambios al repositorio remoto.  
* &nbsp;Ejecuta `git pull --no-rebase origin master` para integrar los cambios de A.&nbsp;  
* &nbsp;Git detectó un conflicto de contenido en `style.css`, ya que ambas habían modificado la misma línea.&nbsp;  
* Consulta el estado del repositorio con `git status` y abrie el archivo con `nano` para localizar el conflicto.&nbsp;  
* Identifica las marcas de conflicto (`<<<<<<< HEAD`, `=======` y `>>>>>>>`), que muestran las dos versiones del color: la de B (`#059669`) y la de A (`#7c3aed`).&nbsp;  
* &nbsp;Tras hablarlo, ambas acordamos en  utilizar el color común: `#b45309`.&nbsp;  
* &nbsp;B modifica el archivo, elimina las marcas de conflicto y comprueba que no quedaran errores con `git diff --check`.  
* &nbsp;Finalmente, se hace la fusión creando el commit `713bb25`.

&nbsp;

**Qué demuestra:** 

En este caso a diferencia del anterior, vemos cómo sí se produce un conflicto al querer modificar la misma línea de un archivo con valores diferentes. Cuando se desea integrar los cambios remotos (no al hacer `push`), es cuando salta el aviso de conflicto. En este caso lo resolvemos manualmente llegando a acuerdo antes de fusionar el trabajo. 

&nbsp;

### 3\. Integración de las ramas del nivel 2
![Gráfico de ramas](evidencias/03-grafico-ramas.png)



> **Explicación:**

**Quién ejecutó la operación:** Rebecca (B) desarrolló e integró `mejora/movil`, Cecilia (A) desarrolló e integró `mejora/pie`, y ambas comprobaron el historial gráfico tras sincronizar.

**Qué ocurrió:**

Acciones realizadas por B (Rebecca):

* Crea la rama `mejora/movil` para hacer cambios  de la versión móvil sin modificar directamente `master`.  
* Realiza los cambios correspondientes y los confirma mediante el commit `493875e`.  
* Integra la rama `mejora/movil` en `master` utilizando `git merge --no-ff`, generando el commit de merge `c6789e0`.

Acciones realizadas por A (Cecilia):

* Actualiza su rama `master` para disponer de los últimos cambios del repositorio.  
* Integra la rama `mejora/pie`, porque ella había modificado el pié de página.  
* Confirmó los cambios mediante el commit `0b2f229`.  
* Realiza la integración en `master` utilizando `git merge --no-ff`, generando el commit de merge `04a87f2`.

Acciones realizadas finalmente por B (Rebecca):

* Sincroniza su repositorio local para obtener los últimos cambios de `master`.  
* Ejecutó `git log --oneline --graph --decorate --all` para visualizar el historial de commits y las distintas ramas.

&nbsp;

**Qué demuestra:** 

Se puede trabajar en diferentes partes del programa de forma aislada con diferentes ramas, sin llegar a modificar inicialmente master. Además, el uso de `--no-ff` permite conservar los commits de merge y visualizar claramente en el historial cuándo y en qué orden se integraron las distintas mejoras.

&nbsp;

### 4\. Conflicto de la PR de A y revisión de la resolución

![Conflicto del saludo](evidencias/04-conflicto-saludo.png)

![Revisión posterior a la resolución](evidencias/05-revision.png)

Enlace a la PR y revisión:

[https\://github.com/ceciliaallopose/practica-git-pareja/pull/3](https://github.com/ceciliaallopose/practica-git-pareja/pull/3)


&nbsp;

> **Explicación:**

**Quién ejecutó la operación:** Cecilia (A) resolvió el conflicto en terminal y Rebecca (B) probó y revisó el resultado antes de integrarlo.

**Qué ocurrió:**

Acciones realizadas por A (Cecilia):

* Partimos de que en este caso tanto Rebecca (B) como Cecilia (A) habían modificado la misma parte del saludo del documento. Tras haberse integrado previamente la PR \#1 de B (`propuesta/saludo-b`), nos encontramos  con un conflicto en el archivo `script.js.`  
* Debido a una confusión previa con la PR \#2, se realizó un revert (`2eda75d`), que creó la rama `revert-2-propuesta/saludo-a` (PR \#3).  
* Desde esa rama, ejecuta `git fetch origin` para obtener los últimos cambios del repositorio remoto.  
* A ejecuta `git merge origin/master` para integrar los cambios de `master`, pero Git detecta un conflicto en `script.js`.  
* Se identifican las dos versiones enfrentadas: `HEAD` (propuesta de A) y `origin/master` (propuesta de B).  
* Editamos desde A `script.js` para dejar únicamente el mensaje acordado por ambas: «¡Bienvenidas y bienvenidos\! Construimos esta web revisando en equipo».  
* Validamos el archivo y confirmamos la resolución mediante el commit `64b1e1c`.  
* Finalmente, desde A publicamos los cambios en su rama para que pudieran ser revisados.

Acciones realizadas por B (Rebecca):

* Cambia a la rama de resolución en modo de solo lectura mediante `git switch --detach origin/revert-2-propuesta/saludo-a`.  
* Comprueba el resultado en su máquina virtual.  
* Abre la web en el navegador para verificar que el saludo funcionaba correctamente.  
* Revisa los cambios de Cecilia y deja un comentario de aprobación en GitHub: «Me encanta la solución conjunta».  
* Finalmente, integra la PR \#3 en `master` mediante un commit de merge (`17a7f50`).

&nbsp;

**Qué demuestra:**

En este caso aprendemos cómo resolver un conflicto de una Pull Request desde la terminal, trabajando sobre una rama independiente y sin modificar directamente `master`. También buscamos  cómo utilizar `revert` para recuperar el flujo de trabajo sin perder todo lo realizado hasta el momento ( sin olvidar revisar y probar el código antes de integrar una Pull Request).

&nbsp;

### 5\. Resultado final y sincronización

![Web final](evidencias/06-web-final.png)

![Comprobación de A](evidencias/07-estado-a.png)

![Comprobación de B](evidencias/08-estado-b.png)

> *Nota: Las capturas `07-estado-a.png` y `08-estado-b.png` muestran la coincidencia exacta del hash de commit `17a7f50` en `master` tras completar el nivel 3. Tras integrar la PR #4 del reto final en `6afc2b1`, ambas verificamos también `git status` limpio y `git rev-parse HEAD` coincidente en nuestras máquinas virtuales.*

&nbsp;



>**Explicación:**

**Quién ejecutó la operación:** Cecilia (A) y Rebecca (B), cada una desde su máquina virtual Debian.

**Qué ocurrió:**

Acciones realizadas por A (Cecilia):

* Accede a su máquina virtual Debian.  
* Ejecuta `git switch master` para situarse en la rama principal.  
* Ejecuta `git pull --no-rebase origin master` para actualizar su repositorio local con los últimos cambios del repositorio remoto.  
* Ejecuta `git status` y comprueba que el directorio de trabajo estaba limpio, sin cambios pendientes de confirmar.  
* Ejecuta `git rev-parse HEAD` y comprueba que se encontraba en el commit final `6afc2b1`.  
* Abre la web en el navegador y comprueba que todos los cambios funcionan correctamente.


Acciones realizadas por B (Rebecca):

* Accede a su máquina virtual Debian.  
* Ejecuta `git switch master` para situarse en la rama principal.  
* Ejecuta `git pull --no-rebase origin master` para sincronizar su repositorio local con el remoto.  
* Ejecuta `git status` y verifica que el árbol de trabajo está limpio.  
* Ejecuta `git rev-parse HEAD` y comprueba que coincide con el mismo commit final que A: `6afc2b1`.  
* Abre la web en el navegador y verifica que todos los elementos se muestran y funcionan correctamente.


Comprobaciones realizadas por ambas:

* El pie de tarjeta aparecía correctamente.  
* La descripción estaba actualizada.  
* El color principal acordado era el correcto (`#b45309`).  
* El botón «Saluda a las creadoras» aparecía sin el párrafo sobrante.  
* Al pulsar el botón, se mostraba correctamente el saludo conjunto.

&nbsp;

**Qué demuestra:**  

Revisamos que el ejercicio finalmente ha sido realizado con éxito dado que ambos repositorios locales están sincronizados con el repositorio remoto y las dos podemos visualizar los mismos cambios realizados durante la práctica.

&nbsp;

## Respuestas razonadas

### Pregunta 1\. Rechazo sin conflicto

> ¿Por qué se rechazó el push de A si no habíais editado el mismo archivo? ¿Qué hicieron `fetch`, `merge` y `push`? ¿Qué permitió observar `log`?

- **Redacta**: Cecilia(A)  
- **Revisa**: Rebecca(B)  
- **Respuesta**: 
   - El push que deseaba realizar ha sido rechazado dado que la rama principal ya contaba con un commit que había realizado Rebecca que yo no tenía en mi historial local.

  - `git fetch origin` descarga los archivos  y actualiza las referencias remotas locales (`origin/master`) sin modificar los archivos del directorio de trabajo ni la rama local `master`.  

  - `git merge origin/master` combina los cambios del remoto con el commit local de A; como yo había modificado el archivo  `index.html` y Rebecca otro archivo, en este caso  `style.css`, Git realizó la fusión automáticamente creando un commit de merge (`0a84b84`).  
  - `git push origin master` publica en GitHub el nuevo historial ya unido.  

  - `git log --oneline --graph --decorate --all` permite visualizar de manera más clara visualmente (`8eb8dd3`), cómo había dos ramas diferentes que al final convergen en una.&nbsp;

&nbsp;

### Pregunta 2\. Conflicto de contenido

> ¿En qué se diferencia este caso del anterior? ¿En qué momento apareció el conflicto: al hacer push o al integrar? ¿Qué papel tuvieron `add` y `commit` al resolverlo?

- **Redacta**: Rebecca (B)  
- **Revisa**: Cecilia (A)  
- **Respuesta**: 
  - Se diferencia en que en este caso modificamos el exactamente la misma línea del mismo archivo (`--color-principal` en `style.css`) con valores distintos (`#7c3aed` frente a `#059669`) y Git no es capaz de resolver cuál tiene que quedarse de las dos opciones.&nbsp;  
  - El conflicto apareció en el momento de integrar los cambios remotos mediante `git pull --no-rebase origin master`, no al hacer `push`.&nbsp;  
  - Tras editar `style.css` con el color acordado (`#b45309`) y eliminar las marcas de conflicto (`<<<<<<<`, `=======`, `>>>>>>>`), `git add style.css` sirvió para informar a Git de que el conflicto en ese archivo ya estaba resuelto y pasarlo al área de preparación (*staging*), mientras que `git commit` cierra la fusión dejando huella en el historial de cambios realizados.

&nbsp;

### Pregunta 3\. Trabajo en ramas

> ¿Por qué subir una rama no cambió `main`? ¿A qué rama afectó cada merge? ¿Para qué sincronizó A su `main` antes de integrar el pie?

- **Redacta:** Cecilia (A)  
- **Revisa:** Rebecca (B)  
- **Respuesta:** 
  - Subir una rama con `git push -u origin mejora/pie` o `mejora/movil` no modificó `master` (equivalente a `main`) porque cada rama es una posición  independiente a una línea de commits, es decir, cuando creamos o modificamos  una rama nueva eso no altera la rama principal.  

  - Cada comando `git merge --no-ff` afecta exclusivamente a la rama en la que estábamos situadas en ese momento (`master`), incorporando en ella los commits de `mejora/movil` primero y de `mejora/pie` después.  

  - En primer lugar yo sincronicé la información de mi `master` local con `git pull --no-rebase origin master` antes de fusionar `mejora/pie` para incorporar primero la integración que acababa de subir Rebecca (`mejora/movil`), evitando un rechazo posterior al hacer `push` y asegurando que la integración del pie se realizara sobre el estado más reciente del proyecto.

&nbsp;

### Pregunta 4\. Pull requests y revisión

> ¿Qué diferencia hay entre hacer push de una rama, abrir una PR, aprobarla e integrarla? ¿Por qué fue necesario probar y revisar el resultado de la resolución antes de integrar la PR de A?

- **Redacta:** Rebecca (B)  
- **Revisa:** Cecilia (A)  
- **Respuesta:**  
  - Hacer `push` de una rama: publica los commits locales en una rama del repositorio remoto en GitHub, pero no propone ni aplica cambios en la rama principal `master`. Los cambios de las ramas son independientes y solo existen en esa rama específica.

  - Abrir una PR: esto crea en GitHub una propuesta para luego poder hacer una PR desde la rama de trabajo hacia la rama base, mostrando el *diff* (vemos las diferencias) y nos da la posibilidad de revisar el trabajo realizado antes de integrarlo todo.

  - Aprobar una PR: indica que la persona revisora ha comprobado los cambios y da su visto bueno, pero por sí solo no modifica la rama principal `master`.

  - Integrar una PR: ejecuta la fusión real de los commits de la PR dentro de la rama principal `master` en GitHub.
  - Fue necesario revisar y probar la PR de A después de resolver el conflicto para asegurarnos de que los cambios estaban bien hechos ya que tuvimos que modificar manualmente el código de `script.js` respecto a las versiones que teniamos cada una previamente. Comprobamos que no quedaran marcas del conflicto en el código, que la web siguiera funcionando correctamente y que, al pulsar el botón, apareciera el saludo conjunto que habíamos acordado.

&nbsp;


### Pregunta 5\. Comparar formas de colaborar

> Comparad el trabajo directo en `main`, las ramas con merge local y las PR. ¿Qué errores ayuda a detectar cada forma de trabajo? ¿Cuál elegiríais para un proyecto con más personas y por qué?

- **Redacta:** Cecilia y Rebecca 
- **Revisa:** Cecilia y Rebecca
- **Respuesta:**

  - Trabajo directo en `main`/`master`: es rápido para cambios pequeños, pero obliga a sincronizar constantemente y la rama principal  está pendiente constantemente de  commits sin revisar o resoluciones de conflictos que pueden estropear o corromper la aplicación compartida. Además  se detectan sólo diferencias básicas al hacer `push` o `pull`.

  - Ramas con merge local: permite aislar cada cambio  en su propia línea de trabajo sin afectar a la rama principal hasta que la tarea está terminada y probada localmente. Ayuda a detectar conflictos de integración antes de publicar en `master`, aunque el problema surge en que las otras personas no pueden revisarlo antes de la integración.

  - Ramas con Pull Requests: permite que exista comunicación antes de modificar la rama principal, permitiendo revisar el trabajo con las diff, probar las ramas de manera aislada, revisar los errores, poner comentarios y resolver conflictos antes de integrar todo en conjunto.

  - Para un proyecto con más personas elegiríamos sin duda el flujo de **ramas con Pull Requests y revisión cruzada**, porque mantiene la rama principal siempre limpia y en funcionamiento, garantiza que al menos otra persona revise y pruebe cada cambio antes de integrarlo y deja un rastro claro de quién propuso, revisó y aprobó cada modificación.

&nbsp;

## Reflexiones individuales

### Integrante A

> Un error o dificultad real, cómo lo investigué y qué haría para colaborar mejor. Si no hubo errores adicionales, una duda y cómo la resolví:

Metí la pata al adelantarme un paso en el 3.3 cuando era la gestión de los saludos, así que buscamos opciones para no comenzar de 0 el trabajo e hicimos la opción del revert y creamos otra rama de la que seguir los pasos principales del flujo de trabajo propuesto.

Lo investigamos revisando el estado de las Pull Requests en GitHub y el historial con `git log --oneline --graph --decorate --all`.

Puntualizar que estábamos conectadas en remoto y Rebecca revisaba conmigo lo sucedido también además de cada una mirando su terminal, a través de la plataforma de Github.&nbsp;

&nbsp;

### Integrante B

> Un error o dificultad real, cómo lo investigué y qué haría para colaborar mejor. Si no hubo errores adicionales, una duda y cómo la resolví:

Para mi fue un reto entender que es realmente una PR. 

Al principio pensaba que una Pull Request era simplemente el paso para meter mis cambios en la rama principal, pero en esta práctica entendí que su función real es proponer un cambio y abrir un espacio de revisión y prueba antes de integrarlo. 

Nos costó coger el ritmo a la hora de entender el flujo de trabajo. Al haber tenido que hacer un revert en las PRs de saludo, ahí aprendimos a mirar bien la dirección de la PR, revisar el diff, probar en la MV y entender que aprobar o comentar no es lo mismo que integrar. 

Lo que haría para colaborar mejor es revisar siempre las ramas de origen y destino antes de abrir o fusionar una PR, probar los cambios en el navegador antes de dar el visto bueno y escribir comentarios concretos sobre lo comprobado.   

&nbsp;

## Comprobación de la pareja

- [x] Hemos comprobado que todos los enlaces y las imágenes funcionan en GitHub.  
- [x] No hay credenciales, contraseñas ni datos personales innecesarios en las capturas.  
- [x] Se ven aportaciones y revisión de ambas personas.  
- [x] B ha resuelto el conflicto de color y A el del saludo; la pareja ha revisado el resultado.  
- [x] La PR del reto final está integrada y contiene descripción, prueba y revisión concreta.  
- [x] Hemos probado la web final.
