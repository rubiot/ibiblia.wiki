# iBiblia 1.1.0 - Instalação e atualização

O iBiblia 1.1.0 está sendo preparado como aplicativo portátil para **Windows 10/11 x64**. A versão permanece em rascunho até a publicação pública. Os downloads ficarão disponíveis em [GitHub Releases](https://github.com/rubiot/ibiblia/releases) após a publicação. [English](Installation-and-updating-(English)) · [Manual de utilização](Manual-de-utilização-(Português))

## Instalar

1. Baixe o ZIP para Windows x64 da versão 1.1.0 na página da versão.
2. Extraia o ZIP inteiro para uma pasta em que seu usuário possa gravar, por exemplo uma pasta própria em Documentos. Não execute o programa de dentro do ZIP.
3. Mantenha `iBiblia.exe` junto com todas as DLLs, catálogo de modelos, certificados, arquivos de idioma e avisos fornecidos. Mover apenas o executável pode impedir a inicialização ou as conexões de IA.
4. Execute `iBiblia.exe`, escolha idioma e preferências e abra um projeto `.bib` ou crie um novo.

Não é necessário instalador. O theWord é útil para conferir os módulos exportados e para sincronização; é possível editar e associar no iBiblia sem mantê-lo aberto. A IA é opcional e experimental: exige internet e uma chave de API própria de um provedor suportado. Edição, memória de associações e exportações não exigem chave de IA.

Registrar a extensão `.bib` no iBiblia é opcional. Outro aplicativo pode já utilizá-la; leia a confirmação antes de substituir essa associação.

## Atualizar de uma versão anterior

1. Salve seu trabalho e feche o iBiblia. Faça backup do projeto `.bib` fechado e mantenha a pasta da versão anterior. Se precisar de uma cópia durante o trabalho, use **Salvar como** antes.
2. Extraia a versão 1.1.0 para uma **pasta nova**, mantendo a pasta antiga. Use o pacote novo completo, sem misturar DLLs de versões diferentes.
3. Para manter preferências locais, copie o antigo `iBiblia.ini` para junto do novo executável. Se personalizou `iBiblia.models.json`, guarde uma cópia e incorpore seus modelos ao catálogo novo.
4. Abra uma cópia do projeto. Confira versículos representativos, associações, notas e estados; exporte para um destino novo e confira o resultado no aplicativo que o receberá.
5. Após a conferência, prossiga com o projeto de trabalho. Mantenha o backup intacto se precisar voltar à versão anterior.

O formato do projeto continua sendo `.bib`. Novas configurações e metadados podem ser gravados ao salvar; credenciais armazenadas por versões antigas podem ser migradas para armazenamento local seguro. Não presuma que uma versão antiga entenda todas as configurações ou edições da versão 1.1.0. Para retornar, utilize o projeto de backup preservado e a pasta antiga do programa.

Uma cópia em outro caminho absoluto possui histórico próprio de destinos de exportação. Confira o destino antes da primeira exportação dessa cópia.

## Configurações e chaves de API

| Dado | Local ou comportamento |
| --- | --- |
| Textos, associações, notas, comentários e estados | Projeto `.bib` |
| Layout, preferências e histórico de destinos de exportação | `iBiblia.ini` ao lado do executável |
| Catálogo editável de modelos | `iBiblia.models.json` ao lado do executável |
| Padrões locais de LLM | `%LOCALAPPDATA%\iBiblia\llm.ini` (com alternativa em `%APPDATA%`) |
| Segredos de API no Windows | Gerenciador de Credenciais do usuário atual |

Padrões locais valem para o usuário atual; projeto e fluxos podem usar valores próprios. O projeto referencia as chaves, em vez de transportar segredos em texto simples. Uma cópia pode reutilizar uma referência disponível para o mesmo usuário, mas outro computador ou usuário pode exigir nova configuração. Salvar ou copiar o projeto não exporta os segredos locais.

Mantenha backups antigos privados: migrar o arquivo atual não remove chaves de cópias anteriores. Ao trocar uma chave, entradas antigas do Gerenciador de Credenciais não são excluídas automaticamente.

## Formatos e compatibilidade

- Importação de Bíblias: módulos desbloqueados do theWord `.ont`, `.nt`, `.ot`, em UTF-8. Codificações antigas ou malformadas exigem confirmação; prefira convertê-las para UTF-8 antes de importar. Arquivos criptografados `.ontx`, `.ntx`, `.otx` não são suportados.
- Escopo: Antigo Testamento, Novo Testamento ou Bíblia completa, compatível com o módulo.
- Dicionários: `.dct.twm` do theWord não criptografados, não comprimidos e com conteúdo RTF.
- Exportação: módulos com dados gramaticais/interlineares do theWord, concordâncias de Strong e opções de saída MySword suportadas.
- A integração com theWord 7 está incluída. Confira formatação importada e saída gerada para seus módulos; o programa não interpreta toda extensão possível do formato theWord.

A exibição de hebraico/grego exige uma fonte com os caracteres correspondentes. Escolha fontes adequadas nas propriedades se houver letras ausentes.

## Solução de problemas

**DLL ausente ou erro na inicialização:** extraia novamente o ZIP completo para uma pasta limpa em que possa gravar. Não substitua DLLs por arquivos de sites avulsos. Consulte os avisos de terceiros do pacote para os componentes incluídos.

**Chave de IA indisponível:** abra a configuração de IA e informe a chave para o usuário/provedor atual. Confira se o projeto herda padrões locais ou usa valores próprios.

**Erro de conexão ou certificado na IA:** confira internet, data/hora do Windows e configurações de proxy ou software de segurança. Mantenha bibliotecas TLS e certificados fornecidos junto com o aplicativo; não desabilite a verificação de certificados.

**Destino da exportação bloqueado:** feche o programa que mantém um bloqueio conflitante ou escolha outro arquivo. Módulos abertos no theWord podem ser atualizados quando há permissão de escrita; recarregue o módulo se a exibição estiver em cache. Preserve qualquer `.export-backup-...` mencionado em um erro até conferir ou recuperar a saída.

**Edição não aplicada:** use **Salvar**/`Ctrl+S`; **Cancelar**/`Esc` descarta a edição ativa. Resolva mensagens de validação ou confirmação sobre impacto nas associações.

Para obter ajuda, informe versão do aplicativo e Windows, passos para reproduzir e erro visível em [GitHub Issues](https://github.com/rubiot/ibiblia/issues). Use um exemplo pequeno, sem conteúdo privado, e não inclua chaves de API.

A conexão TLS usa `libssl-3-x64.dll`, `libcrypto-3-x64.dll` e o `cacert.pem` fornecido, verificando certificado e nome do servidor contra esse conjunto. Repositórios de certificados do Windows ou de empresas não são usados implicitamente; um proxy com certificado de autoridade privada pode ser rejeitado.
