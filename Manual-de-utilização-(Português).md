# iBiblia 1.1.0 - Manual de utilização

O iBiblia prepara módulos bíblicos anotados para o [theWord](https://www.theword.net/). O fluxo central associa **sintagmas** do texto origem a sintagmas do texto destino. A partir dessas **associações**, o programa exporta números de Strong, morfologia, interlineares e concordâncias. Um sintagma é uma unidade selecionável do texto; o par de versículos reúne os versículos de origem e destino vinculados.

Este manual descreve o **iBiblia 1.1.0 para Windows 10/11 x64**. Consulte [Instalação e atualização](Instalação-e-atualização-(Português)) antes de instalar ou abrir um projeto existente. [English](User-manual-(English)) também está disponível.

## Janela principal

![Janela principal do iBiblia 1.1.0](images/1.1.0/pt/main-window.png)

A área de trabalho contém barra de ferramentas, árvore de livros/capítulos/versículos, textos de origem e destino, até dois textos de referência, comentários do versículo, filtros por estado e visualização do capítulo. O cabeçalho mostra referência atual, estado, cobertura de associações, seleção de sintagmas, mecanismo de sugestão e indicação de alterações salvas ou pendentes. Ative o guia contextual para receber orientação sobre a próxima etapa.

O painel do capítulo pode mostrar origem, destino, referências, interlinear ou **Memória de tradução**. Arraste os divisores para redimensionar os painéis; use **Restaurar layout** se um painel ficar difícil de localizar.

## Criando um projeto

![Assistente de novo projeto](images/1.1.0/pt/new-project.png)

Escolha **Projeto -> Novo...** (`Ctrl+N`). O assistente apresenta as seguintes etapas:

1. **Cenário**: escolha um projeto de associação quando já possuir origem e destino, ou um projeto de tradução para escrever o destino dentro do iBiblia. No projeto de tradução, apenas a origem é obrigatória.
2. **Projeto**: escolha nome, arquivo `.bib` e escopo: Antigo Testamento, Novo Testamento ou Bíblia completa.
3. **Textos**: selecione origem, destino e referências opcionais; confira as prévias.
4. **Dicionários**: selecione, se desejar, dicionários de Strong e morfologia para cada texto.
5. **Tokenizador**: escolha como o projeto divide o texto em sintagmas.
6. **Estados**: mantenha o catálogo padrão ou personalize nomes, cores e ordem.
7. **Revisão**: resolva os problemas indicados antes de criar o projeto.

Projetos de associação possuem estados para ausência de associação, trabalho em andamento, necessidade de revisão e conclusão. Projetos de tradução incluem estados para aguardar tradução, traduzir, revisar, indicar pendências e concluir a revisão. Os catálogos podem ser personalizados posteriormente.

### Módulos suportados

A importação utiliza módulos desbloqueados do theWord nos formatos `.ont`, `.nt` e `.ot`. UTF-8 é a codificação suportada; o programa pede confirmação antes de importar uma codificação antiga ou malformada. Quando possível, converta primeiro o módulo para UTF-8. Módulos criptografados `.ontx`, `.ntx` e `.otx` não são suportados. Escolha um escopo compatível com o módulo. O iBiblia possui integração com o theWord 7.

Dicionários devem ser arquivos `.dct.twm` não criptografados, não comprimidos e com conteúdo RTF. Corrija ou remova um dicionário inválido antes de concluir o assistente. Regras de versículo podem ser escolhidas na importação; confira a prévia e o texto importado após aplicá-las.

## Associando textos

Clique em um sintagma de origem para selecioná-lo. Use `Ctrl+clique` para acrescentar ou remover sintagmas da seleção. Mantenha `Shift` pressionado e selecione o sintagma equivalente no destino para criar a associação. Use `Ctrl+Shift+clique` para selecionar vários sintagmas no destino ou ajustar uma associação existente.

Para uma associação simples, selecione o sintagma de origem com o botão esquerdo e clique com o botão direito no equivalente do destino. O programa associa os dois e seleciona o próximo sintagma de origem ainda não associado.

Sintagmas sem associação aparecem em cinza; associados aparecem em preto. Ao clicar em um sintagma associado, os sintagmas vinculados são destacados. Palavras adicionadas, marcadas com itálico do theWord, aparecem entre colchetes no modo de associação.

- **Salvar** (`Ctrl+S`) grava as alterações do projeto.
- **Reverter versículo atual** (`F5`) recarrega o versículo a partir do projeto salvo.
- **Limpar associações do versículo atual** (`F2`) remove apenas as associações desse versículo.

Leia a confirmação antes de limpar ou substituir conteúdo: operações nas propriedades podem afetar um texto inteiro, enquanto os comandos do versículo atual afetam somente um versículo.

## Escrevendo e formatando versículos

![Editor visual de versículos](images/1.1.0/pt/visual-editor.png)

Dê duplo clique em uma área livre do painel de texto para editar o versículo. A alteração afeta o projeto `.bib`, não o módulo importado. Escolha o modo padrão de versículo nas preferências se seu trabalho principal for traduzir.

No editor **Visual**, selecione texto para aplicar itálico de palavras adicionadas, palavras de Jesus, citação do Antigo Testamento, sublinhado, tachado, sobrescrito/subscrito, negrito/itálico/sublinhado HTML, cor e tamanho relativo de fonte. O menu de títulos permite transformar uma seleção em título, mudar o nível ou remover a marcação de título. Há desfazer/refazer e copiar/colar Unicode.

`Enter` insere uma marca de parágrafo; `Shift+Enter` insere uma quebra de linha suave. Essas estruturas são gravadas como marcações do theWord. Não insira quebras de linha literais no registro bruto do versículo. A renderização bidirecional e a seleção Unicode permitem trabalhar com hebraico, grego e texto traduzido misturados.

Use **Salvar** ou `Ctrl+S` para aplicar e fechar a edição. **Cancelar** ou `Esc` descarta as alterações do editor ativo. Depois salve o projeto se o salvamento automático estiver desativado. Ao navegar para outro versículo, confira qualquer mensagem de validação ou salvamento antes de continuar.

### Edição Raw e associações existentes

Alterne para **Raw** quando precisar editar diretamente as marcações do theWord. Esse modo inclui cores e completamento de tags. Objetos desconhecidos ou protegidos podem estar disponíveis apenas no modo Raw; evite alterar marcações cujo significado desconhece. Para dividir uma palavra em partes associáveis, insira `|` nos pontos de divisão.

Ao alterar texto, o programa preserva as associações não afetadas quando consegue identificar os sintagmas originais. Se a edição remover membros associados, pede confirmação antes de aplicá-la. Revise o par de versículos, principalmente após trocar palavras, dividir sintagmas, substituir origem/destino ou mudar o tokenizador. Alterações apenas de formatação mantêm as associações. Dados de Strong e morfologia podem ser corrigidos deliberadamente no modo Raw; confira o efeito antes de exportar.

## Notas do tradutor e comentários

![Editor de nota do tradutor](images/1.1.0/pt/translator-note.png)

Use o comando de nota do tradutor no editor visual para inserir uma nota na posição do cursor. Abra uma nota existente para editar o conteúdo ou marcador, ou para excluí-la. O editor da nota possui formatação visual e modo Raw. Marcadores automáticos são numerados no contexto; marcadores personalizados podem ser informados quando necessário. Aponte para um marcador para visualizar a nota nos modos de edição ou associação.

Comentários do versículo são separados das notas inseridas no próprio texto. Eles também podem ser exportados como notas do tradutor quando a opção correspondente estiver habilitada. Confira texto e comentários na prévia para evitar duplicação involuntária.

## Memória de tradução

![Memória de tradução e ocorrências](images/1.1.0/pt/translation-memory.png)

Abra a aba **Memória** no painel do capítulo para comparar escolhas já feitas no projeto. As entradas agrupam formas, lemas e números de Strong da origem com alternativas de tradução e suas contagens. A tradução atual é identificada na lista. Ordene pela sequência do versículo ou mostre primeiro as entradas menos frequentes; selecione um sintagma na origem para focalizar sua entrada.

Abra a contagem de uma alternativa para ver os versículos em que a associação foi usada, com destaque no trecho exato da tradução associada. Clique em uma referência para navegar, use o link de retorno para voltar à lista ou carregue mais ocorrências. Aponte para a contagem para abrir uma prévia curta; ajuste sua fonte com `Ctrl+roda do mouse`.

A memória é construída a partir das associações do projeto. Revise as sugestões: a alternativa mais frequente pode não ser adequada a todos os contextos. Reconstrua a memória pelo menu de manutenção quando solicitado pelo programa ou ao investigar alguma inconsistência.

## Navegação, estados e revisão

![Filtros de revisão por estado](images/1.1.0/pt/status-filters.png)

Use a árvore ou os comandos **Anterior/Próximo** (`PgUp`/`PgDn`). O histórico permite voltar e avançar nas referências visitadas. Referências no capítulo e nas ocorrências da memória também são links de navegação.

Cada versículo recebe um estado do catálogo do projeto. Personalize nomes, cores e ordem nas propriedades do projeto. Os primeiros nove estados visíveis podem ser escolhidos com teclas `1` a `9` quando o editor não estiver recebendo texto. O painel **Revisão por estado** filtra a árvore; **Todos** restaura a visualização completa. O estado registra sua decisão de revisão e não substitui a conferência das associações.

## Sugestões estatísticas e por IA

O menu do mecanismo de associação alterna entre **Estatístico** e **Assistido por IA (experimental)**. O mecanismo estatístico utiliza as associações registradas no projeto. `F3` sugere associações para o versículo atual. Também é possível habilitar sugestões automáticas ao navegar para versículos ainda sem associação.

A IA exige internet e uma chave de API própria de um provedor suportado. As solicitações enviam os textos pertinentes, instruções e exemplos selecionados ao provedor, que pode cobrar pelo uso. Confira escopo e configurações antes de iniciar. Evite compartilhar cópias de projeto ou registros de diagnóstico que contenham texto privado ou credenciais.

### Padrões locais e configurações do projeto

![Configuração de IA](images/1.1.0/pt/ai-configuration.png)

Abra a **Configuração de IA** em **Ferramentas**. A aba de padrões da máquina guarda valores para este usuário do Windows e pode ser configurada sem projeto aberto. A aba do projeto permite herdar cada valor comum ou usar um valor próprio. **Associação** e **Tradução** possuem instruções, exemplos e opções de conexão específicas. Salve o projeto para persistir suas configurações; os padrões locais são salvos ao confirmar o diálogo.

As chaves de API ficam no Gerenciador de Credenciais do usuário do Windows. O projeto armazena referências, não segredos portáteis. Ao copiar o projeto para outro computador ou usuário, talvez seja necessário informar a chave novamente. Veja [Instalação e atualização](Instalação-e-atualização-(Português)#configurações-e-chaves-de-api).

Escolha modelo, limite de chamadas simultâneas e tentativas antes de executar um lote grande. O fluxo de tradução pode preencher destinos vazios, sobrescrever traduções existentes quando essa opção estiver habilitada, retornar associações com a tradução e marcar palavras adicionadas. Confira essas opções antes de processar conteúdo revisado.

O arquivo `iBiblia.models.json`, ao lado do executável, permite acrescentar modelos dos provedores OpenAI, DeepSeek e Google já implementados. Ele não adiciona provedores novos. Se estiver ausente ou inválido, o programa usa o catálogo interno.

### Revisão em lote e exemplos

![Exemplos de IA salvos](images/1.1.0/pt/ai-examples.png)

Clique com o botão direito em livro, capítulo ou versículo e escolha um fluxo de IA. A janela de processamento mostra progresso, estimativa de tempo, tokens quando disponíveis, erros e prévias. Compare as sugestões com o conteúdo atual, aceite/rejeite resultados, tente novamente os que falharam e escolha como combinar comentários de IA com os existentes. **Somente resultados aceitos do lote são aplicados.**

Cancelar impede o recebimento de novos resultados pelo lote. Uma solicitação HTTP em andamento pode precisar terminar ou atingir o limite de tempo antes do fechamento da janela. Resultados concluídos continuam disponíveis para revisão.

Use **Usar versículo como exemplo** para salvar um versículo revisado para associação ou tradução; gerencie os exemplos na configuração de IA. Exemplos de associação exigem associações existentes; exemplos de tradução exigem texto destino. Eles serão incluídos nas solicitações ao provedor selecionado.

## Propriedades, salvamento e cópias

As **Propriedades do projeto** (`Ctrl+P`) permitem alterar nome, textos, descrições, fontes, dicionários, tokenizador e catálogo de estados. Confira o resumo antes de aplicar. Substituir origem ou destino pode migrar ou remover associações; alterações nos textos de referência não limpam as associações de origem/destino.

**Salvar como** cria uma cópia `.bib` com as alterações atuais e abre a cópia quando a operação termina com sucesso. Use para outra edição ou uma cópia de trabalho independente. Mantenha backups separados. O histórico local de destinos de exportação usa o caminho absoluto do projeto: uma cópia em outro caminho possui histórico próprio. Salvar como não transfere chaves de API para outro computador.

## Dicionários e sincronização com theWord

Configure dicionários nas propriedades. O gatilho do popup pode ser apontar com o mouse, `Alt` ou `Ctrl`, conforme as preferências. `Ctrl+roda do mouse` altera o zoom do popup.

No Windows, a sincronização pode manter o theWord na referência atual do iBiblia ou fazer o iBiblia acompanhar o theWord. Clicar em um sintagma também pode sincronizar consultas de Strong, morfologia e lema. Escolha a direção desejada e confira o resultado na referência atual.

## Exportando módulos e concordâncias

![Exportação de projeto](images/1.1.0/pt/project-export.png)

Abra **Exportar projeto** (`Ctrl+E`) e escolha:

- **Texto destino com dados gramaticais**: texto destino com Strong e morfologia opcional da origem. Há opções para exportar comentários como notas, palavras adicionadas e indicadores de Strong reutilizados/não utilizados.
- **Texto interlinear**: origem com glossas do destino e marcações originais. Regras interlineares adaptam a saída para theWord ou MySword.
- **Concordância de Strong**: dicionário `.dct.twm` do theWord. Agrupar por formas flexionadas produz uma concordância analítica; desabilitar o agrupamento produz uma sintética.

![Exportação de concordância](images/1.1.0/pt/concordance.png)

As opções da concordância incluem contexto e apresentação de ocorrências. Confira a prévia e o resultado no aplicativo de destino. O histórico local é lembrado separadamente para texto destino, interlinear e os dois tipos de concordância do theWord.

A exportação é preparada antes da publicação. Um módulo aberto no theWord pode ser atualizado quando o Windows permite gravar; bloqueios conflitantes ainda produzem erro. Recarregue o módulo no theWord quando necessário para atualizar sua exibição. Se o programa informar que reteve um arquivo `.export-backup-...`, mantenha-o até conferir o destino e recuperar qualquer exportação interrompida. Leia o resultado e o relatório de avisos mesmo quando a exportação terminar com sucesso.

## Patches e manutenção

**Exportar patch** cria um `.ibpatch` com os versículos selecionados, incluindo textos, associações, comentários e estados. **Aplicar patch** permite revisar um patch para um projeto compatível. Mapeie os estados quando os catálogos forem diferentes e selecione os versículos desejados. Uma seleção explícita vazia não aplica nenhum versículo.

A manutenção inclui compactação do banco, reconstrução da memória de associações e registro opcional da extensão `.bib` no Windows. Esse registro pode substituir a associação usada por outro aplicativo; não é necessário para abrir projetos pelo iBiblia.

## Preferências e atalhos

As preferências incluem idioma da interface em português/inglês, família de ícones, modo padrão de versículo, comportamento do popup de dicionário e outras opções locais. Elas se aplicam a todos os projetos neste computador.

| Atalho | Ação |
| --- | --- |
| `Ctrl+N` / `Ctrl+O` | Novo / abrir projeto |
| `Ctrl+S` | Salvar projeto; no editor, aplicar a edição |
| `Ctrl+F4` | Fechar projeto |
| `Ctrl+P` / `Ctrl+E` | Propriedades / exportar |
| `PgUp` / `PgDn` | Versículo anterior / próximo |
| `F2` / `F3` / `F5` | Limpar associações atuais / sugerir / reverter versículo |
| `F8` | Mostrar ou ocultar tags de Strong/morfologia |
| `Esc` | Cancelar a edição ativa do versículo |
| `F1` | Referência de atalhos |

Consulte a referência de atalhos no aplicativo para a lista completa e os comandos específicos do editor.
