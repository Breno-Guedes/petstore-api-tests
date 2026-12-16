# Documentação de Testes de API — Swagger PetStore

| Campo | Valor |
| --- | --- |
| Projeto | Testes_PetStore_Pet |
| Tipo | Testes funcionais de API REST |
| Ferramentas | Postman Collection e Newman |
| Versão do documento | 1.0 |
| Data | 16/12/2026 |

## 1. Objetivo

Este documento descreve os testes automatizados preparados para a atividade de fixação de testes de API. A collection `collection_petstore.json` cobre o recurso **Pet** da API pública Swagger PetStore, verificando operações funcionais, respostas HTTP, estrutura dos dados e regras observáveis nos cenários.

O escopo detalhado neste documento é a pasta `pet` da collection, composta por 18 casos de teste. A collection também contém pastas para os módulos Store e User, que não fazem parte da cobertura detalhada aqui.

## 2. Sistema sob teste

| Item | Descrição |
| --- | --- |
| Serviço | Swagger PetStore, API REST de exemplo |
| URL base | `https://petstore.swagger.io/v2` |
| Recurso | `/pet` |
| Formatos utilizados | JSON, formulário URL-encoded e multipart/form-data |
| Ferramentas | Postman Collection, Newman e reporter HTMLExtra |

> **Ambiente:** a API é pública e compartilhada. Sua disponibilidade, latência e dados podem variar entre execuções. Os testes acessam o serviço remoto, não um ambiente isolado.

## 3. Estratégia e critérios de validação

Os casos estão organizados por intenção: sucesso, erro e limite. As requisições encadeadas usam variáveis da collection para reaproveitar identificadores e dados criados durante a execução.

As asserções verificam, conforme cada cenário:

- código HTTP esperado para sucesso ou falha;
- schema e tipo do corpo da resposta;
- correspondência entre os dados enviados e os dados devolvidos;
- mensagens de operação, existência ou exclusão;
- condições de limite, como lote de registros, nome extenso e ID zero;
- tempo de resposta inferior a três segundos no cadastro CT01.

Um caso é considerado aprovado quando suas asserções passam. A execução completa deve ser avaliada pelo resumo do Newman e pelo relatório HTML recém-gerado. Respostas variáveis da API pública devem ser registradas e analisadas antes de atribuir falha ao cliente ou à collection.

## 4. Casos de teste

### 4.1 Cenários de sucesso

| ID | Operação | Verificações principais |
| --- | --- | --- |
| CT01 | `POST /pet` — cadastrar pet válido | HTTP 200, schema de Pet, dados retornados iguais aos enviados e resposta abaixo de 3 s. |
| CT02 | `GET /pet/{petId}` — buscar pet existente | HTTP 200, schema de Pet e identificação/nome do pet cadastrado. |
| CT03 | `PUT /pet` — atualizar pet existente | HTTP 200, schema e confirmação de nome e status atualizados. |
| CT04 | `POST /pet/{petId}` — atualizar via formulário | HTTP 200, schema padrão da resposta e mensagem contendo o ID. |
| CT05 | `POST /pet/{petId}/uploadImage` — enviar imagem | HTTP 200, schema padrão e mensagem confirmando o envio. |
| CT06 | `GET /pet/findByStatus?status=pending` | HTTP 200, corpo em lista e todos os resultados com status `pending`. |
| CT07 | `DELETE /pet/{petId}` — excluir pet existente | HTTP 200, schema padrão e mensagem contendo o ID excluído. |

### 4.2 Cenários de erro e validação

| ID | Cenário | Expectativa principal |
| --- | --- | --- |
| CT08 | Buscar pet após exclusão | HTTP 404 e mensagem de pet não encontrado. |
| CT09 | Excluir pet inexistente | HTTP 404. |
| CT10 | Buscar pet com ID em formato inválido | Resposta de erro do cliente (4xx). |
| CT11 | Cadastrar pet com JSON malformado | Requisição rejeitada (status 400 ou superior). |
| CT12 | Buscar status sem resultados | HTTP 200 e lista vazia. |
| CT13 | Usar método HTTP não permitido | HTTP 405. |

### 4.3 Cenários de limite

| ID | Cenário | Verificação principal |
| --- | --- | --- |
| CT14 | Cadastrar múltiplos pets | Último pet do lote localizado e nome validado. |
| CT15 | Atualizar múltiplos pets | Último pet do lote localizado com status atualizado. |
| CT16 | Excluir múltiplos pets | Último pet do lote não é mais encontrado (HTTP 404). |
| CT17 | Cadastrar nome de 500 caracteres | HTTP 200 e nome devolvido completo. |
| CT18 | Cadastrar pet com ID zero | HTTP 200 e ID devolvido diferente de zero. |

As descrições completas das requisições e asserções estão dentro da collection. Os casos devem ser executados na ordem definida, pois alguns dependem de dados preparados por requisições anteriores.

## 5. Dados, pré-condições e dependências

- Node.js e npm instalados e disponíveis no terminal.
- Newman e `newman-reporter-htmlextra` instalados no mesmo contexto, local ou global.
- Acesso à internet e disponibilidade do host `petstore.swagger.io`.
- Execução a partir da pasta do projeto, onde estão `collection_petstore.json` e `pet.png`.
- O arquivo `pet.png` precisa estar na pasta atual; o CT05 usa esse arquivo no upload.
- Execução dos casos na ordem da collection para respeitar as dependências entre dados.

O intervalo de 500 ms entre requisições dá tempo à API remota para refletir alterações antes das operações seguintes. Esse intervalo não garante consistência do serviço.

## 6. Instalação e execução

Abra o PowerShell na pasta do projeto. Para instalar as dependências localmente:

```powershell
npm install --save-dev newman newman-reporter-htmlextra
```

Execute apenas o módulo Pet e gere o relatório HTML:

```powershell
npx newman run collection_petstore.json --folder pet --delay-request 500 --reporters "cli,htmlextra"
```

Para executar todos os módulos presentes na collection:

```powershell
npx newman run collection_petstore.json --delay-request 500 --reporters "cli,htmlextra"
```

O resumo da execução aparece no terminal. O reporter HTMLExtra grava um arquivo HTML na pasta `newman/`. Os relatórios que já estão nessa pasta são artefatos de execuções anteriores; execute novamente para obter resultados atuais.

### 6.1 Diagnóstico: reporter HTML não encontrado

Se o Newman informar que não encontrou o reporter, confira se os pacotes estão instalados no mesmo contexto:

```powershell
npm list --depth=0
npm list -g --depth=0
```

Uma instalação local no projeto e a execução via `npx newman` evitam divergências entre instalações globais do Node/npm. O aviso Node.js `[DEP0044]` sobre `util.isArray` é uma depreciação e, isoladamente, não indica falha da requisição ou do relatório.

## 7. Evidências e resultados

O resultado de cada execução deve ser conferido no resumo do Newman e no HTML criado em `newman/`. O relatório detalha requisições, tempos, respostas e asserções aprovadas ou reprovadas.

Durante o desenvolvimento, CT05 retornou HTTP 200 e passou as três asserções implementadas para status, formato da resposta e mensagem de upload. Esse registro confirma aquele envio específico; não representa uma execução integral dos 18 casos.

Para manter evidência rastreável, registre junto ao relatório a data, as versões do Node e Newman, o comando utilizado, o total de aprovações e falhas e eventuais instabilidades observadas na API pública.

## 8. Limitações e manutenção

- A API é compartilhada e pode apresentar lentidão, indisponibilidade ou alterações causadas por outros usuários.
- Os testes interagem com dados remotos; identificadores e resultados podem variar entre execuções.
- Os casos de limite e erro refletem as expectativas codificadas na collection e devem ser revistos se a especificação do serviço mudar.
- Ao alterar a collection, atualize este catálogo e gere um novo relatório para registrar a validação.

## 9. Estrutura do projeto

| Arquivo ou pasta | Finalidade |
| --- | --- |
| `collection_petstore.json` | Casos automatizados dos módulos Pet, Store e User. |
| `pet.png` | Arquivo de imagem utilizado pelo CT05. |
| `newman/` | Relatórios HTML gerados pelo Newman. |
| `README.md` | Apresentação e instruções resumidas do projeto. |
| `comando_report_newman.md` | Referência de comandos Newman mantida no projeto. |
| `Documentação_Teste.md` | Versão em markdown desta documentação. |
