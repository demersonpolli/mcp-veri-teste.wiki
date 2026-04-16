# SR-060 | Emitir Duplicata Escritural – por comando do Sacador (Upload de arquivo e preenchimento manual)

**ID do Documento:** 20240612-1530

## 1. Resumo Executivo

Este documento detalha os requisitos e regras de negócio para a emissão de Duplicata Escritural pelo Sacador via interface web SPC Grafeno, permitindo tanto o preenchimento manual quanto o upload de arquivo CSV. São descritos os campos obrigatórios, fluxos de validação, restrições, critérios de aceite e casos de teste para garantir a conformidade do processo. O objetivo é formalizar transações mercantis a prazo, assegurando integridade, unicidade e rastreabilidade das duplicatas emitidas.

## 2. Pontos Principais

* **SR-060 | Emitir Duplicata Escritural – por comando do Sacador (Upload de arquivo e preenchimento manual)**
* **1) Descrição**
* **Como** Sacador **desejo** emitir uma Duplicata Escritural através da interface web SPC Grafeno podendo ser por:
* **2) Descrição das Funcionalidades / Regras de Negócio**
* **2.1) Preenchimento manual, em tela, dos campos obrigatórios de uma Duplicata Escritural**
* **2.2) Upload de um arquivo .CSV padronizado com os dados de uma ou mais Duplicatas**
* **3) Lista de campos para emissão a serem informados:**
* **4) Personas**
* **5) Critérios de Aceite (DoD)**
* **Funcionais:**
* **6) Casos de Testes Básicos**
* Importante: Para o MVP, os dados do Sacado serão únicos na base SPC Grafeno e reutilizável pelos Sacadores para suas emissões, quando necessário. Podendo ser atualizados, quando um dado novo e diferente for informado.

## 3. Metodologia e Fonte de Dados

### Estrutura Estatística

*Nenhum software ou distribuição estatística foi explicitamente mencionado no documento.*

## 4. Análise e Principais Resultados

### Resumo da Visualização de Dados

| Metric                                 | Value                | Status     |
|----------------------------------------|----------------------|------------|
| Identificador da Duplicata             | 45 posições (alfa)   | Opcional   |
| Identificação do Sacado                | 11 ou 14 caracteres  | Obrigatório|
| Nome/Razão Social                      | 100 caracteres       | Obrigatório|
| E-mail do Sacado                       | 100 caracteres       | Obrigatório|
| Telefone móvel                         | 11 caracteres        | Opcional   |
| Logradouro                             | 60 caracteres        | Obrigatório|
| Número                                 | 20 caracteres        | Obrigatório|
| Complemento                            | 100 caracteres       | Opcional   |
| Bairro                                 | 100 caracteres       | Obrigatório|
| CEP                                    | 8 caracteres         | Obrigatório|
| UF                                     | 2 caracteres         | Obrigatório|
| Município                              | 100 caracteres       | Obrigatório|
| Estado (Praça de Pagamento)            | 2 caracteres         | Obrigatório|
| Município (Praça de Pagamento)         | 100 caracteres       | Obrigatório|
| Fatura                                 | 60 caracteres        | Obrigatório|
| Valor Total da Fatura                  | 14,2 numérico        | Obrigatório|
| Valor do desconto                      | 14,2 numérico        | Opcional   |
| Tipo da Duplicata                      | 2 caracteres         | Obrigatório|
| Número da Parcela                      | 3 caracteres         | Obrigatório|
| Data de vencimento                     | AAAA-MM-DD           | Obrigatório|
| Valor da Duplicata                     | 14,2 numérico        | Obrigatório|
| Valor Desconto (Abatimento)            | Valor/Percentual     | Opcional   |
| Motivo do Abatimento                   | 1 caractere          | Opcional   |
| Juros de mora                          | 14,2 numérico        | Opcional   |
| Multa                                  | 14,2 numérico        | Opcional   |
| Cláusula Penal                         | 255 caracteres       | Opcional   |
| Encargos moratórios                    | 4,4 decimal          | Opcional   |
| Juros (Percentual)                     | 4,4 decimal          | Opcional   |
| Indexador                              | 1 caractere          | Opcional   |
| Descrição (Informações Complementares) | 255 caracteres       | Opcional   |
| Outros Encargos                        | 255 caracteres       | Opcional   |
| Tipo de documento fiscal               | 4 caracteres         | Opcional   |
| Chave de acesso                        | 44 caracteres        | Opcional   |
| Número do documento                    | 10 caracteres        | Opcional   |
| Série do documento                     | 3 caracteres         | Opcional   |
| Identificação do Avalista              | 11 ou 14 caracteres  | Opcional   |
| Nome do Avalista                       | 100 caracteres       | Opcional   |
| Estado civil                           | 1 caractere          | Obrigatório se avalista pessoa física |
| E-mail do Avalista                     | 100 caracteres       | Opcional   |
| Nome do Cônjuge                        | 255 caracteres       | Opcional   |
| CPF do Cônjuge                         | 11 caracteres        | Opcional   |
| Logradouro do Avalista                 | 60 caracteres        | Opcional   |
| Número do Avalista                     | 20 caracteres        | Opcional   |
| Complemento do Avalista                | 100 caracteres       | Opcional   |
| Bairro do Avalista                     | 100 caracteres       | Opcional   |
| CEP do Avalista                        | 8 caracteres         | Opcional   |
| UF do Avalista                         | 2 caracteres         | Opcional   |
| Município do Avalista                  | 100 caracteres       | Opcional   |
| Tipo de assinatura do Avalista         | 4 caracteres         | Opcional   |
| Conteúdo da Assinatura                 | 100 caracteres       | Opcional   |
| Tipo de informação de domicílio        | 2 caracteres         | Obrigatório|
| COMPE da Instituição de Domicílio      | 3 caracteres         | Opcional   |
| Agência domicílio                      | 4 caracteres         | Opcional   |
| Conta Corrente ou de Pagamento         | 20 caracteres        | Opcional   |
| Dígito da conta                        | 2 caracteres         | Opcional   |
| Tipo de chave PIX                      | 3 ou 4 caracteres    | Opcional   |
| Tipo de Instrumento                    | 4 caracteres         | Obrigatório|
| Linha Digitável do Boleto              | 48 caracteres        | Opcional   |
| Tipo de boleto                         | 2 caracteres         | Opcional   |
| ID do boleto                           | 48 caracteres        | Opcional   |
| Titular domicílio                      | 11 ou 14 caracteres  | Opcional   |
| Tipo de conta                          | 2 caracteres         | Opcional   |
| COMPE da Instituição de Domicílio      | 3 caracteres         | Opcional   |
| Agência domicílio                      | 4 caracteres         | Opcional   |
| Conta domicílio                        | 20 caracteres        | Opcional   |
| Dígito da conta                        | 2 caracteres         | Opcional   |
| Tipo de chave PIX                      | 3 ou 4 caracteres    | Opcional   |
| Chave PIX                              | 50 caracteres        | Opcional   |
| PIX Copia e Cola                       | 32 caracteres        | Opcional   |

## 5. Implicações de Negócios

*Não foram encontrados termos como 'cost', 'revenue', 'Paraguay' ou 'expansion' no documento original.*

## 6. Apêndice Técnico

*Não há trechos de código ou fórmulas presentes no documento original.*

---

### Estrutura Original (Seções e Conteúdo)

## Descrição

Como Sacador desejo emitir uma Duplicata Escritural através da interface web SPC Grafeno podendo ser por:
- Preenchimento manual, em tela, dos campos obrigatórios de uma Duplicata Escritural; ou
- Upload de um arquivo .CSV padronizado com os dados de uma ou mais Duplicatas.

Para formalizar uma transação mercantil, cujo pagamento é definido “a prazo” com uma fatura relativa à venda efetiva de bens e/ou prestação de serviços.

## Descrição das Funcionalidades / Regras de Negócio

### Preenchimento manual, em tela, dos campos obrigatórios de uma Duplicata Escritural

O Sacador preenche manualmente os campos com as informações da Duplicata Escritural a ser emitida. Após o preenchimento, o sistema apresenta tela resumo para validação, inclui informações complementares, valida dados, emite a Duplicata, associa IUD a UD, verifica e cadastra Sacado, atualiza status, notifica partes envolvidas e mantém histórico detalhado. Restrições incluem validação de status do Sacador, unicidade da Duplicata, obrigatoriedade de campos, notificações em SLA, e regras para dados do Sacado, Avalista e documentos fiscais.

### Upload de um arquivo .CSV padronizado com os dados de uma ou mais Duplicatas

O Sacador realiza upload de arquivo .CSV com informações de uma ou mais Duplicatas. O sistema processa o arquivo, apresenta tela de acompanhamento, exibe status e motivos de falha, permite consulta individual das Duplicatas, e aplica as mesmas regras e validações do preenchimento manual. Restrições incluem formato do arquivo, tamanho, processamento assíncrono, tratamento de erros e logging de ações.

## Lista de campos para emissão a serem informados

(Tabela de campos conforme apresentado acima)

## Personas

- Sacador (ex: Fábrica de Farinha) – Preenche os campos da Duplicata Escritural e comanda a emissão.
- Escrituradora SPC Grafeno - Executa a ação no sistema de Escrituração SPC Grafeno.
- Registradora SPC Grafeno – Registra a Duplicata no sistema de Registro SPC Grafeno.

## Critérios de Aceite (DoD)

- Funcionais:
    - Validação de Sacador (ativo, sem restrições).
    - Campos obrigatórios preenchidos.
    - Tela de resumo com revisão do Sacador, quando preenchimento manual.
    - Geração de IUD e vinculação a UD.
    - Status correto da Duplicata (LIVR/BLOQ/Pendente).
    - Tratamento automático do Sacado (cadastro/atualização na base de Cadastro de Sacado SPC Grafeno e Base de Controle da PLAT), respeitando os SLAs previstos.
    - Unicidade da Duplicata garantida.
    - Registro de histórico com timestamps e hashes.
    - Arquivo CSV é o único formato aceito.
    - Processamento do arquivo CSV disponível para consulta.
    - O sistema deve validar se o arquivo CSV contém dados de ao menos Duplicata para que possa ser realizado processamento.
    - Quando upload de arquivo CSV, os campos obrigatórios das Duplicatas devem estar preenchidos e caso não estejam a Duplicata deve constar com status “Pendente” no Sistema para atualização manual do Sacador.
    - Quando upload de arquivo CSV, o Sistema deve aplicar as mesmas validações da emissão individual (item 2.1).
    - Quando upload de arquivo CSV, erros/inconsistências devem ser detalhados por linha/registro do CSV, onde o usuário deve poder baixar um log de erros após o processamento.
    - A estrutura dos dados deve seguir o dicionário de dados da PLAT (Catálogo).

## Casos de Testes Básicos

(Tabela de casos de teste conforme apresentado acima)
