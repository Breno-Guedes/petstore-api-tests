# Testes de API: PetStore — módulo Pet

Projeto da atividade de fixação de testes de API. A collection foi criada no Postman e é executada pelo Newman contra a API pública Swagger Petstore (`https://petstore.swagger.io/v2`). O escopo principal deste repositório é o módulo **Pet**.

Alunos:
- Breno de Souza Guedes
- Marina Alves dos Santos
- Vinicius Vieira Romão

## Objetivos

- Validar operações de cadastro, consulta, atualização, envio de imagem e exclusão de pets.
- Cobrir cenários de sucesso, erro e limite com asserções de status HTTP, conteúdo, schema e dados retornados.
- Gerar um relatório HTML com os resultados da execução.

## Arquivos

| Arquivo | Descrição |
| --- | --- |
| `collection_petstore.json` | Collection Postman com os testes dos módulos Pet, Store e User. |
| `pet.png` | Imagem usada no caso CT05 (upload). |
| `comando_report_newman.md` | Comandos de instalação e execução do Newman. |
| `Documentação_Teste.pdf` | Material de documentação da atividade. |
| `newman/` | Relatórios HTML gerados pelas execuções. |

## Cobertura do módulo Pet

A pasta `pet` da collection contém 18 casos de teste, organizados em três grupos:

### Casos de sucesso

- **CT01:** cadastrar pet com dados válidos; valida status, schema, dados e tempo de resposta.
- **CT02:** buscar por ID e conferir que o pet retornado corresponde ao cadastrado.
- **CT03:** atualizar um pet existente com `PUT`.
- **CT04:** atualizar nome e status pelo endpoint de formulário.
- **CT05:** enviar uma imagem usando `pet.png`.
- **CT06:** buscar pets pelo status `pending` e validar os itens retornados.
- **CT07:** excluir o pet e validar a resposta.

### Casos de erro

- **CT08–CT10:** consultar pet excluído, excluir pet inexistente e consultar com ID inválido.
- **CT11:** enviar JSON malformado.
- **CT12:** buscar por um status sem resultados e validar lista vazia.
- **CT13:** enviar método HTTP não permitido.

### Casos de limite

- **CT14–CT16:** cadastrar, atualizar e excluir um lote de pets, verificando o último registro do fluxo.
- **CT17:** cadastrar pet com nome de 500 caracteres.
- **CT18:** cadastrar pet com ID zero e verificar o ID devolvido.

Os casos encadeados compartilham dados da collection e devem ser executados em sequência. As asserções e detalhes de cada requisição estão descritos dentro da própria collection.

## Requisitos

- Node.js e npm instalados.
- Newman e o reporter `newman-reporter-htmlextra`.
- Acesso à internet para alcançar a API pública.

Para instalar Newman e o reporter no projeto, abra o PowerShell nesta pasta e execute:

```powershell
npm install --save-dev newman newman-reporter-htmlextra
```

Também é possível instalá-los globalmente:

```powershell
npm install -g newman newman-reporter-htmlextra
```

## Executar os testes

Na pasta que contém `collection_petstore.json` e `pet.png`, execute somente o módulo Pet:

```powershell
npx newman run collection_petstore.json --folder pet --delay-request 500
```

Para gerar o relatório HTML:

```powershell
npx newman run collection_petstore.json --folder pet --delay-request 500 --reporters "cli,htmlextra"
```

O Newman exibe o resultado no terminal e o reporter HTML salva o relatório na pasta `newman/`. Para executar todos os módulos da collection:

```powershell
npx newman run collection_petstore.json --delay-request 500 --reporters "cli,htmlextra"
```

O intervalo de 500 ms entre requisições ajuda a API pública a processar operações encadeadas, como cadastrar um pet e consultá-lo logo depois. O arquivo `pet.png` precisa estar na pasta atual ao executar a collection, pois o CT05 o envia como arquivo local.

## Reporter HTML não encontrado

Se o Newman informar que não encontrou `htmlextra`, instale o pacote no mesmo contexto do Newman. A instalação local acima é a opção recomendada para este projeto. Depois, execute com `npx newman` a partir desta pasta. Confira as dependências locais com:

```powershell
npm list --depth=0
```

Se estiver usando instalações globais, confira-as com:

```powershell
npm list -g --depth=0
```

O aviso Node.js `[DEP0044]` sobre `util.isArray` é uma mensagem de depreciação e, por si só, não significa que a requisição ou o relatório falhou. Verifique o resultado dos testes e se o HTML foi atualizado na pasta `newman/`.

## Observações

- A API utilizada é pública e compartilhada; dados podem sofrer alterações externas, e sua disponibilidade pode variar.
- Alguns testes esperam códigos de erro definidos no cenário. Uma resposta diferente pode refletir comportamento ou instabilidade da API, não necessariamente um problema no Newman.
- Os relatórios existentes em `newman/` são artefatos de execuções anteriores; gere uma nova execução para obter resultados atuais.
