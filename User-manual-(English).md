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

A associação dos textos é feita usando-se o mouse/rato e teclado, selecionando-se as palavras equivalentes em ambos os textos (origem e destino).

Para selecionar uma palavra clique sobre ela com o botão esquerdo do mouse/rato. Para selecionar várias palavras, selecione a primeira e mantenha a tecla Ctrl pressionada ao clicar nas demais. Para remover uma palavra da seleção, ainda com o Ctrl pressionado, clique nela novamente.

Uma vez selecionadas as palavras do primeiro texto, pressione a tecla Shift e selecione a(s) palavra(s) equivalente(s) no outro texto. Para selecionar várias palavras no segundo texto, utilize a mesma tecla de antes – Ctrl. Note que será necessário manter Shift e Ctrl pressionados simultaneamente. Para desfazer associações, ainda com Ctrl e Shift pressionados, clique nas palavras que deseja desassociar.

As palavras ainda sem associação são apresentadas em cor cinza. Depois de associadas, são mostradas em preto. Ao clicar numa palavra que tem associação, todas as demais palavras associadas são destacadas. Palavras adicionadas pelo tradutor (itálicos no theWord) são apresentadas entre colchetes.

Use o botão ![](https://github.com/rubiot/ibiblia/blob/master/imagens/32x32/Edit-Document-icon.png)_Salvar_ ou o atalho Ctrl+S para salvar as alterações. Antes de salvar, é possível reverter todas as associações do versículo atual com o botão ![](https://github.com/rubiot/ibiblia/blob/master/imagens/32x32/File-Open-icon.png)_Recarregar_ ou com o atalho F5. Para descartar todas as alterações feitas desde o último salvamento, feche o projeto sem salvá-lo. O botão ![](https://github.com/rubiot/ibiblia/blob/master/imagens/32x32/Eraser-icon.png)_Limpar_ limpa todas as associações do versículo.

No campo texto do canto inferior esquerdo da janela podem ser inseridos comentários para o versículo, que aparecerão como notas no theWord. O propósito do grupo de seleção do canto inferior direito é uma indicar o andamento da associação do versículo atual. Os valores atribuídos aqui refletirão na árvore de navegação, com uma cor diferente para cada situação (ver a seção navegação para mais detalhes sobre isto).

## Configurando dicionários e fontes

![](https://github.com/rubiot/ibiblia/blob/master/imagens/screenshots/properties.png)

É recomendável configurar ao menos um dicionário de Strong e um de morfologia, para possibilitar a consulta do significado e morfologia das palavras do texto original.

Para fazê-lo, vá ao menu **Projeto->Propriedades**. Aqui você poderá selecionar dicionários diferentes para cada texto. São aceitos dicionários não-criptografados do theWord.
Para utilizar caminhos relativos, edite manualmente as caixas de texto e clique no botão “Atribuir”. Assim é possível utilizar o mesmo projeto em outros computadores sem a necessidade de reconfigurar os dicionários.

No mesmo diálogo, também é possível escolher as fontes para cada texto.

Uma vez configurados os dicionários, será possível ver as definições usando o mouse/rato e o teclado. Por padrão, é preciso segurar a tecla Ctrl e apontar para a palavra com o mouse/rato. Este comportamento pode ser modificado pelo menu Opções, na opção, “Exibir definições com CTRL pressionado”. Para ocultar a janela de definição, afaste o ponteiro de sobre a palavra sem pressionar a tecla Ctrl, pois enquanto ela estiver pressionada a janela permanecerá visível.

Para modificar o tamanho do texto na janela de definição, ative-a com um clique e use a roda do mouse/rato com a tecla Ctrl pressionada. O nível de zoom selecionado e o tamanho da janela serão mantidos mesmo após o programa ser fechado.

## Editando textos base

É possível modificar os textos que foram importados na criação do projeto durante a associação. As modificações não afetam os módulos originais do theWord utilizados na importação. Para editar o texto de um versículo, dê um clique duplo em uma área livre do versículo; o texto será apresentado no formato original do theWord. Para detalhes sobre o formato de módulos do theWord, consultar o manual de criação de módulos de Bíblia, disponível no sítio oficial. Uma vez concluída a edição pressione a tecla Esc. Será apresentado um diálogo pedindo confirmação da alteração.
Modificar o texto base do versículo usando este método fará com que toda associação do versículo editado seja perdida.

![](https://github.com/rubiot/ibiblia/blob/master/imagens/screenshots/verse-editing.png)

Outra opção é editar somente uma palavra. A vantagem deste método é que as associações já feitas ao versículo não serão perdidas. Para fazê-lo, dê um duplo-clique na palavra, edite-a e pressione Enter para manter as alterações, e Esc para descartá-las.

![](https://github.com/rubiot/ibiblia/blob/master/imagens/screenshots/word-editing.png)

Em ambos os métodos, é possível quebrar uma palavra em partes distintas, possibilitando a associação de somente parte dela, ou associar cada parte a uma palavra distinta do outro idioma. Insira uma barra vertical (caractere “|”) no ponto em que deseja que a palavra seja quebrada.

![](https://github.com/rubiot/ibiblia/blob/master/imagens/screenshots/partial-word-association.png)

## Navegação

O principal método de navegação é a árvore de navegação, onde todos os livros, capítulos e versículos estão prontamente acessíveis pelo mouse/rato.

A árvore de navegação também oferece uma visão geral do andamento do trabalho, utilizando cores diferentes para sinalizar os vários estágios de associação. Estas informações são extraídas dos valores atribuídos ao campo Situação de cada versículo, portanto há grande vantagem em manter este campo sempre atualizado. As cores utilizadas nos nós da árvore são:

* **Cinza**: Sem associação;
* **Amarelo**: Associação em andamento;
* **Vermelho**: Rever associação;
* **Verde**: Associado.

Para navegar de versículo em versículo, pode-se utilizar os botões ![](https://github.com/rubiot/ibiblia/blob/master/imagens/32x32/Actions-arrow-left-icon.png)![](https://github.com/rubiot/ibiblia/blob/master/imagens/32x32/Actions-arrow-right-icon.png)_Anterior/Próximo_ da barra de ferramentas ou os atalhos PgUp e PgDn.

## Sugeridor de associações

O iBiblia pode sugerir associações para as palavras de um versículo com base nas associações feitas anteriormente. Isso acelera o processo de associação, mas o processo não é 100% confiável. É enfaticamente recomendável validar todas as associações sugeridas, principalmente no caso de artigos e pronomes.

Para fazer a associação automática de um versículo, use o botão ![](https://github.com/rubiot/ibiblia/blob/master/imagens/32x32/Document-Help-icon.png)_Sugerir_ ou o atalho F3. Marque a opção **“Sugerir associações automaticamente”** do menu Opções para que o iBiblia sugira a associação automaticamente a cada novo versículo.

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
