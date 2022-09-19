# How to request a new level

1. Create a new issue. For example, issue-new-level-method-name 
2. Create a new level at js/levels.js. 
3. Modify js/translations.js for at least the English language
```
 { 
      helpTitle: "Add an element at the end of the array, ", 
      selectorName: "Push() method",
      doThis: "Insert the 'ladybug' at the end of the array",
      selector: ".dance",
      syntax: "push();",
      regExp: "myGrass\.push.*ladybug",
      //add link in the help page
      help: "The push() method adds new items to the end of an array. It changes the length of the original array. ",
      examples: [
        '<strong>1</strong>const fruits = ["Banana", "Orange", "Apple"]; <br> <strong>2</strong> fruits.push("Kiwi"); <br> <strong>3</strong> console.log(fruits);',
        '<strong>TERMINAL</strong><br>  <div class="console-wrapper"> ["Banana", "Orange", "Apple", "Kiwi"] </div>',
      ],
      solutionIsArray: true, // indicar si la solución es un array
      variableToCheck: "myGrass", // la variable que vamos a evaluar y que debe llenar el usuario para saber si el ejercicio es correcto
      myGrass :"var myGrass = ['ladybug','ladybug','ladybug','ladybug'];\n\nmyGrass.push();",
      myGrassSolution : ['ladybug','ladybug','ladybug','ladybug','ladybug'], // si es un array, colocal sus elementos separados por comas
      completed: false,
      userSolution: "",
      boardMarkup: `
        <bracket>
          <grass>
            <ladybug>
          </grass>
          <grass>
            <ladybug>
          </grass>
          <grass>
            <ladybug>
          </grass>
          <grass>
            <ladybug>
          </grass>
        </bracket>
  
        <grass>
          <ladybug class="dance">
        </grass>
      `,
      boardMarkupSolution: ` 
        <bracket>
          <grass>
            <ladybug class="dance">
          </grass>
          <grass>
            <ladybug class="dance">
          </grass> 
          <grass>
            <ladybug class="dance">
          </grass>
          <grass>
            <ladybug class="dance">
          </grass>
          <grass>
            <ladybug class="dance">
          </grass>
        </bracket>
    `,
    instructions: "<div>To pass this level you need to use <strong>push()</strong> <i>method</i> to add a new <strong>'ladybug'</strong>at the end of the <i>array</i> <strong>'myGrass'</strong>.<br><br><i>Example:</i>&nbsp<strong>myGrass.push('ladybug');</strong></div>"
    ,
    contextInstructions: "<div>Welcome to BeetlePush, a game where you learn how to code array methods in Javascript!</div>"
  },
```

## Fields

**helpTitle**: Brief description of the level  

**selectorName**: Method() method

**doThis**: Concise and short statement about WHAT the user must achieve in this level.

**selector**: CSS selector. Will make the bugs dance.

**syntax**: This string would be displayed in Level Selection

**regExp**: User's input will be tested against this regex. 

**help**: Concise statement about WHAT this array method does.  

**examples**: An example about how to use the array method. Please follow guidelines about structure.  

**solutionIsArray**: deprecated, don't use it  

**variableToCheck**: What variable of initial code (myGrass) would be evaluated to check if it is equal to MyGrassSoltuion  

**myGrass**: All the initial code to be loaded for this level, it will be placed into JavaScript Editor.  

**myGrassSolution**: What's result is expected after evaluating the variable in the field **variableToCheck**.   

**completed**: Set it to false  

**userSolution**: Set it to empty string  

**boardMarkup**: How bugs will be displayed when level is loaded  

**boardMarkupSolution**: How the bugs will be displayed after the level is solved 
 
**instructions**: Be clear and concise. What has to do the user to pass the level?  

**contextInstructions**: Here you may give some lore about bugs or whatever you feel it's worth to know  