Creo que no se puede aprovechar al 100% la estructura de levels.

**boardMarkup** : determina cómo se dibuja el ejercicio
**selector**: Indica el selector válido, hace que "bailen" las verduras y platos.

``` {
    `helpTitle: "Select elements by their type",`
    `selectorName: "Type Selector",`
    `doThis: "Select the plates",`
    `selector: "plate",`
    `syntax: "A",`
    `help: "Selects all elements of type <strong>A</strong>. Type refers to the type of tag, so <tag>div</tag>, <tag>p</tag> and <tag>ul</tag> are all different element types.",`
    `examples: [`
      `'<strong>div</strong> selects all <tag>div</tag> elements.',`
      `'<strong>p</strong> selects all <tag>p</tag> elements.',`
    `],`
    `boardMarkup: ``
    `<plate/>`
    `<plate/>`
    ```
  },```

Creo que sería más adecuado algó asi:

```
selector: "const grass_solution = ["ladybug", "ladybug", "ladybug"]
boardMarkup": ` const grass = ["ladybug", "ladybug"]
doThis: "Use <b>push</b> to add a ladybug at the end of the array"
```

```
selector: "const grass_solution = ["ant"]
boardMarkup": ` const grass = ["ladybug", "beetle", "ant"]
doThis: "Use <b>filter</b> to filter all the ladybug"
```

Luego, en restaurantjs, después de que el usuario escriba la solución y le de al ENTER:

0. Pintar tantas posiciones de césped como elementos hay en el array. Además, el elemento del array ya es la imagen que debe pintarse. 
1. Usar eval() sobre lo que ha escrito el usuario
2. Comprobar si los array grass_solution y grasss son idénticos: https://masteringjs.io/tutorials/fundamentals/compare-arrays
3. En el caso que sean idénticos, dar el ejercicio por bueno. En caso contrario, no.


