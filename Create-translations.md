# How to contribute to the project by translating it into other languages?

In order to add and/or improve the languages and translations of the project, you will need to modify a number of files. Here you will learn how to do it (Developer version at the end of the document).

## Improve translations
If you simply saw an error in the text, or you think there is a better expression and you want to improve a translation, you will need to modify the "**public/js/translations.js**" file. You will notice that this file is an object, which contains several **properties**.
Each language has its property in [ISO-639-1](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) format; such as: *en-US*, *es-ES*, etc. You must look for the property of the language you want to modify.
You will find that within each language there is a property called *translation*, and inside it you will find all the translations of all the texts you see in the project.
The translations work with **keys** and **values**.
The left part is an **identifier**, which you should **NOT** modify. The text you want to modify is the **value**, which is on the right.

Example:

    'es-ES':
        	{
        	    translation:
	        	{
	        		 'car':  'coche'
		        }
     }
In this example, **car** is the identifier that you should not modify. The translation is done on the right side.

Modify the text as you see fit, and make a [pull request](https://github.com/FOAP-NetMind-2022/beetlepush/pulls) so we can include your changes in the project.

## Add a new language
If, on the other hand, you want to add a new language, you will have to modify a number of files.

 - The first thing you need to do is to open the file "**public/js/translations.js**". Copy the entire '***en-US***' property, and add it as a new property of the *resources* object. Rename it with the [ISO 639-1](https://es.wikipedia.org/wiki/ISO_639-1) code of the language you want to add.

Example with Japanese:
```
'en-US':
{
	translation:
	{
		'car':  'coche'
	}
},
'ja-JP':
{
	translation:
	{
		'car':  '車'
}
```
Now you can start adding all the translations for the texts. Go to the ``Improve translations'' section to understand how to do it.
<hr>

After doing this, there is only one step left: You have to add the new language to the language selector. To do this, open the "**public/index.html**" file. Find the selector with ID "**languageSelector**", and add your language, again, following the format of the others:
```
<option value="en-US">English</option>
<option value="es-ES">Español</option>
<option value="xx-XX">YourLanguage</option> //In ISO 639-1 format.
```
The ***value*** attribute must be equal to the value of the property you modified in the translations.js file. The second value (**YourLanguage**) is the one that will be displayed on the screen.

With this you have added a new language! Now you just need to make a [pull request](https://github.com/FOAP-NetMind-2022/beetlepush/pulls) so we can add it to the project.

## Developer version
### Improve a translation

 - Open the file "**public/js/translations.js**".
 - Find the language you want to change (they are in [ISO 639-1](https://es.wikipedia.org/wiki/ISO_639-1) format.
 - Modify the corresponding values and then make a [pull request](https://github.com/FOAP-NetMind-2022/beetlepush/pulls).
<hr>

### Add a new language
 - Open the file "**public/js/translations.js**".
	 - Copy the entire "***en-US***" property, and add it as an additional property at the end of the *resources* object. Rename it to your language following the [ISO 639-1](https://es.wikipedia.org/wiki/ISO_639-1) format.
	 - Modify all the values with the translations to your language.
 - Open the file "**public/index.html**".
	 - Modify the selector with ID "languageSelector" and add your language to the list.
		 - **NOTE**: The value must be the same as the value of the language added in **translations.js**.
<hr>