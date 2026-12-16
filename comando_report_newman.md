# 1. Instalar o Newman
npm install -g newman

# 2. Instalar o relatório HTMLExtra
npm install -g newman-reporter-htmlextra

# 3. Entrar na pasta dos arquivos
cd caminho\da\pasta\Testes_PetStore_Pet

# 4. Executar somente os testes do módulo Pet
newman run collection_petstore.json --folder pet --delay-request 500

# 5. Executar os testes do módulo Pet gerando relatório HTML
newman run collection_petstore.json --folder pet --delay-request 500 --reporters "cli,htmlextra"

# 6. Executar a Collection inteira (Pet, Store e User)
newman run collection_petstore.json --delay-request 500 --reporters "cli,htmlextra"

## Observações:
- O arquivo pet.png precisa estar na mesma pasta de onde o comando é executado (usado no CT05).
- O --delay-request 500 espera meio segundo entre as requisições, porque a API pública da PetStore às vezes demora para "enxergar" um pet recém-criado.