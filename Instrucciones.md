# Proyecto

El proyecto consiste en un *framework* para jugar juegos de mesa en `Java`, se tiene un código base, el cual se encuentra en este repositorio.
En este momento el proyecto es "funcional", pero faltan muchos elementos para poder considerarlo completo, la ausencia de muchas *features* merman la experiencia.

## Five Field Kono

Además de lo visto en clases, se agregó el juego [Five Field Kono](https://en.wikipedia.org/wiki/Five_Field_Kono), que está relacionado con algunas *features* que deben implementarse:

:movie_camera: [Five Field Kono en acción](https://www.youtube.com/watch?v=T1lBtF1Pilk)

## Interfaz `Evaluable` y clase `PlayerCPUEval`

Además de lo visto en clases, se implementó la clase Evaluable, con la intención de que los juegos (que heredan de `Game`) tengan una función de evaluación por defecto que IAs puedan utilizar para estimar su desempeño a partir de un estado; y por lo tanto, puedan tomar decisiones en base a esta función. Algunas features dependen de esto.

Como ejemplo `Evaluable` se implementó para `FoxAndHounds`.


## ¿Qué hay que hacer?

Usted como estudiante de lenguajes de programación ha sido elegido para completar el desarrollo del proyecto, para esto debera:
- Revisar las features faltantes
- Elegir una feature a desarrollar
- Enviar su feature programada a GitHub por medio de una Pull Request a este repositorio.

## ¿Cómo hacerlo?

- Clonar el repositorio del proyecto
- Entrar a la sección `Issues` del proyecto
![](https://i.imgur.com/Tnbgjqx.png)
- Revisar las features propuestas
- Elegir una feature y comentar su interés en la `Issue` correspondiente
- Los profesores le asignaran la `Issue` en la cual haya comentado
- **Si quiere cambiar la feature a la cual está asignado, haga un comentario en la nueva `Issue`, comente en Discord su usuario de GitHub, la `Issue` asignada y la que nueva `Issue` que desea que se le asigne**
- Hacer una *pull request* en GitHub una vez haya programado la feature
- **Recuerde colocar su Nombre y ROL en la descripción de la pull request**.

## Nota

La nota se calcula de la siguiente manera:

`min( nota * (1.0+0.25*0.7^(n-1)) - atraso, 110)*multiplicador_issue`

Donde `n` es el número de personas que entregó la misma feature.
Donde `multiplicador_issue` es un multiplicador que es mayor que `1.0` para las issues más complejas.

**NOTA**: Una consideración importante es que usted debe modificar lo mínimo posible, y al menos que sea señalado en la issue respectiva, el código original en del repositorio. Se espera que usted extienda las funcionalidades presentadas principalmente mediante herencia.

## FAQ

* ¿Puedo cambiar el código base?

   **No**, a menos que se indique en la feature, no debe cambiar el código base, pues debe extenderlo utilizando los conceptos de POO. En caso de que considere tener una buena razón, puede consultarle al profesor.

* ¿Debo programar todas las features?

   No, solo debe programar una.

* ¿Es posible sacar nota mayor a 100?

   Sí, la nota se calcula con la fórmula que está más arriba.

* ¿Debo entregar el código en moodle?

   No, la entrega es por GitHub mediante una Pull Request.

* ¿Puedo cambiar de feature?

   Sí, recuerde hacer los cambios necesarios en los *issues* de GitHub.

* ¿Debo programar en `Java`?

   Naturalmente.

* ¿Cuál es la fecha de entrega?

   20 de junio, en caso de haber colchón, la entrega se corre al primer día en que se puedan hacer evaluaciones y entregas.