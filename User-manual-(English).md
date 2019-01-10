# iBiblia – User manual

## Main window

![](https://github.com/rubiot/ibiblia/blob/master/imagens/screenshots/main_window.png)

The main window is composed of the following elements:

1. **Toolbar**: buttons to navigate and edit a project;
1. **Navigation tree**: used to navigate through books, chapters and verses;
1. **Texts**: this is where the two texts that are going to be associated are shown, along with two optional reference-only texts;
1. **Comments**: allow you to enter verse specific comments that can be exported as translator notes (<RF><Rf> tags);
1. **Status**: used to indicate/control the verse association status.

## Creating a new association project

![](https://github.com/rubiot/ibiblia/blob/master/imagens/screenshots/new-project.png)

Choose **Project->New...**, or click the button ![](https://github.com/rubiot/ibiblia/blob/master/imagens/32x32/Document-Blank-icon2.png)_New_, or the keyboard shortcut Ctrl+N. The above windows will be displayed, in which you must several parameters.

Enter a name for you project in the box **Name**. Then you'll have to choose the biblical texts that will be used in the project. At least two texts are required - (1) a _source/original language text_ containing the strong and/or morphology tags and (2) a _destination language text_, which will be associated to the first text to borrow its strong/morphology tags. Is it possible to add two more optional texts to be used as reference. These can have strong and/or morphology markings as well.

iBiblia only accepts unencrypted theWord bible modules. For now a project can work with only one testament, so you'll have to choose one. Only the chosen testament will be imported even when the module contains both of them.

Once you've chosen all the desired texts, click the OK button. Choose a folder and a filename when prompted. After some time your new project will be loaded on the main window.

## Supported module formats

Only **UTF-8** unencrypted theWord (www.theword.net) bible modules are accepted. iBiblia offers limited support to formating tags, but safely ignores the ones it doesn't know.

There's only rudimentar support for _verse rules_. You will be presented a dialog in which you can choose which rules to apply and which ones to ignore. These are run once at project creation time. If you have trouble applying the correct verse rules, you can manually apply them beforehand using a text editor that supports regexes (SublimeText, UltraEdit, Notepad++, JEdit, etc.).

## Text association

![](https://github.com/rubiot/ibiblia/blob/master/imagens/screenshots/associating.png)

You associate equivalent words/expressions in both texts selecting them using the mouse. To select a word left-click it. To add a word to the selection, hold Ctrl key and left-click the new word. To remove a word from the selection, keep Ctrl pressed and left-click it.

Once you've selected the word(s) on the first text, hold Shift and select the equivalent word(s) on the other text. To select multiple words on the second text, hold Ctrl along with Shift using the same method described before. To undo associations use the same logic - hold Shift + Ctrl and click the words you want to unassociate.

If you're associating single words you can use a faster alternative method - left-click the first word and the right-click the equivalent word. Both will be associated.

Unassociated words are displayed in gray font. Once associated they are displayed in black font. If you left-click a word that has been associated all the associated words are highlighted. Add words (italics in theWord) are shown in brackets.

Use the button ![](https://github.com/rubiot/ibiblia/blob/master/imagens/32x32/Edit-Document-icon.png)_Save_ or the Ctrl+S shortcut to save your changes. You can rollback all unsaved changes to the current verse clicking the button ![](https://github.com/rubiot/ibiblia/blob/master/imagens/32x32/File-Open-icon.png)_Rollback_ or pressing the F5 key. To discard all changes mades since your last save you can close the project without saving it. Use the button ![](https://github.com/rubiot/ibiblia/blob/master/imagens/32x32/Eraser-icon.png)_Clear_ to clear all associations of the current verse.

You can add comments concerning the current verse using the text box on the bottom left of the window. These can be exported as theWord notes (<RF><Rf> tags). The status box on the right can be used to indicate the status of the verse association. The values selected here you'll be displayed on the navigation tree as different colors, one for each status.

## Setting up dictionaries and fonts

![](https://github.com/rubiot/ibiblia/blob/master/imagens/screenshots/properties.png)

You can set up different Strong's and morphology dictionaries for each text to display definitions in a popup just like in theWord. You can do this in the window **Project->Settings**. iBiblia supports unencrypted theWord RTF dictionary modules.

If you edit the path fields directly you can set up relative paths to allow your project to work on different machines. Press "Set" button to save the relative path.

In this window you can also set up the fonts used for each text.

Once you've set up a dictionary for a text, you'll be able to hold Ctrl **and** hover you mouse pointer over a word to see its definition. Uncheck the option "Options->Show dictionary popup when CTRL is pressed" to show the popup without the need to hold Ctrl key. To hide the popup move the mouse pointer away from the word. If you move the mouse pointer holding the Ctrl key the popup will stay visible.

You can change the popup zoom level holding Ctrl and using the mouse wheel. iBiblia will remember the last selected zoom level.

iBiblia also is able to sync theWord dictionaries to the current clicked word Strong number.

## Editing a verse text

It is possible to edit a verse text at any time. This won't affect the original theWord modules, only iBiblia project. To enter edit mode double-click any empty area of the verse textbox. You'll see the verse in the original theWord bible module format. Refer to theWord docs if you need details about this format. To exit edit mode press Esc and choose if you want to keep or discard your changes. **Remember**: Edit an associated verse will likely loose some associations.

![](https://github.com/rubiot/ibiblia/blob/master/imagens/screenshots/verse-editing.png)

It is possible to split a word into any number of parts to allow partial word associations. Use pipe character ("|") to mark the split points.

![](https://github.com/rubiot/ibiblia/blob/master/imagens/screenshots/partial-word-association.png)

## Navigation

The most obvious way to navigate to a specific verse is to use the navigation tree using the mouse. The navigation tree also gives you an overview of the association progress using a color code based on the Status you've set to each verse. The colors you'll see are:

* **Gray**: No associations done yey;
* **Yellow**: Association in progress;
* **Red**: Review association;
* **Green**: Association done.

The toolbar buttons ![](https://github.com/rubiot/ibiblia/blob/master/imagens/32x32/Actions-arrow-left-icon.png)![](https://github.com/rubiot/ibiblia/blob/master/imagens/32x32/Actions-arrow-right-icon.png)_Previous/Next_ or the shorcuts PgUp and PgDn also can be use to navigate.

And lastly, you can synchronize iBiblia to theWord and vice-versa: keep iBiblia sync'd to the current theWord verse or keep theWord sync'd to the current iBiblia verse. There are two options to do so in **Options** menu.

## Association memory

iBiblia keeps a record of all the associations you do and is able to suggest associations based on this data. This accelerates the association process but all suggestions should be checked for accuracy.

Use the button ![](https://github.com/rubiot/ibiblia/blob/master/imagens/32x32/Document-Help-icon.png)_Auto-associate_ or the F3 shortcut to auto-associate a verse. Check the option **Options->Automatically auto-associate verses** to instruct iBiblia to do this automatically whenever you navigate to a new verse.

## Exportando módulos para o theWord

Uma vez que dois textos estejam associados, o iBiblia é capaz de gerar vários tipos de módulos do theWord, por meio do menu **Projeto->Exportar**:

* **Idioma destino com dados gramaticais**: módulo com o texto do idioma destino enriquecido com as informações de números de Strong e morfologia emprestadas do idioma origem. É possível configurar o theWord para ocultar estas informações, mostrando-as apenas quando as palavras são apontadas com o mouse/rato (ver manual do theWord).
![](https://github.com/rubiot/ibiblia/blob/master/imagens/screenshots/export-module-strongs.png)
 
* **Texto interlinear**: módulo do texto do idioma origem, acrescido da tradução de cada vocábulo. Todas as informações de Strong e morfologia são preservadas.
![](https://github.com/rubiot/ibiblia/blob/master/imagens/screenshots/export-module-interlinear.png)
 
* **Concordância analítica**: módulo de concordância, indexado pelos números de Strong, em que é possível ver todas as traduções de uma determinada forma do grego, inclusive para cada flexão/conjugação.
![](https://github.com/rubiot/ibiblia/blob/master/imagens/screenshots/export-module-analytical-concordance.png)
 
* **Concordância sintética**: módulo de concordância, indexado pelos números de Strong, em que é possível ver todas as traduções de um determinado vocábulo do grego. Aqui não há abertura por declinação/conjugação.
![](https://github.com/rubiot/ibiblia/blob/master/imagens/screenshots/export-module-syntactical-concordance.png) 
