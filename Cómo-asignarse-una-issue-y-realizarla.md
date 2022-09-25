## Paso 0 - CREAR LA ISSUE

- Crear una issue de tipo BUG o EHANCMENT , con lo que se quiere arreglar o implementar
- Sed muy claros con lo que se quiere conseguir sin dar detalles técnicos profundos. Las capturas de pantalla y esquemas pueden ayudar mucho.
- Podéis interpelar a los compañero/as para pedir opinión, ejemplos, ayuda técnica, etc. Esto lo podéis hacer durante todo el proceso. Recordad que podéis nombrar a alguien con al '@': ejemplo: @omiras

## Paso 1 - LA ASIGNACIÓN

- Leer los requisitos establecidos por @omiras o algún compañero.
- Asignarsela a uno mismo, y pasarla a En Proceso

## Paso 2 - EL DESARROLLO

- Clone del proyecto
- Crear una rama: `git branch issue-X`, donde X es el nombre de la rama. Alternativamente, podéis crear la rama desde gitHub y dejar el nombre que le pone GitHub, es más cómodo:
![image](https://user-images.githubusercontent.com/3286458/192140284-39ebadc2-4ae1-4526-8395-943154add555.png)

- Implementar la issue. Haced push SOLAMENTE a vuestra rama, nunca la rama main, por favor. 
- Se puede pedir feedback a @omiras o compañeros durante todo el proceso

## Paso 3 - EL MERGE!

- Id a la rama main para traeros los cambios. `git switch main; git pull`
- Volver a la rama issue-X: `git switch issue-X`
- Mezclad las ramas: `git merge main`
- Aquí viene la parte delicada: intentad resolver los conflictos vosotros/as mismo. Es posible que tengáis que pedir ayuda a un compañero para resolverlos juntos. Yo eventualmente también podría si quedamos para ello
- Una vez resueltos, haced un pull request en GitHub y revisaré los cambios del código de nuevo antes de mezclarlos en la rama main remota.

