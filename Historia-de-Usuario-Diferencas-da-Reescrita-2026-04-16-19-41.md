# Relatório de Diff — Reescrita da História

**Página original:** `História-de-Usuário`  
**Data:** 2026-04-16 19-41

| Métrica | Valor |
|---|---|
| Linhas adicionadas | +119 |
| Linhas removidas | -121 |
| Linhas originais | 268 |
| Linhas reescritas | 266 |

## Diff

```diff
@3
- **1) Descrição**
+ **1) Introdução e Descrição**
@9
- Para formalizar uma transação mercantil, cujo pagamento é definido “a prazo” com uma fatura relativa à venda efetiva de bens e/ou prestação de serviços.
+ Para formalizar uma transação mercantil, cujo pagamento é definido “a prazo” com uma fatura relativa à venda efetiva de bens ou prestação de serviços, podendo envolver ambos os casos.
@11
- **2) Descrição das Funcionalidades / Regras de Negócio**
+ **2) Funcionalidades e Regras de Negócio para Emissão de Duplicata Escritural**
@17
- - Após o preenchimento dos campos, o Sistema de Escrituração deve apresentar tela resumo com todos os dados para visualização e validação do Sacador.
- - Na tela resumo deve ser incluídas as informações não preenchidas pelo Sacador, mas que fazem parte da Duplicata e constam na base de dados SPC Grafeno, tais quais:
+ - Após o preenchimento dos campos, o Sistema de Escrituração deverá apresentar tela resumo com todos os dados para visualização e validação do Sacador.
+ - Na tela resumo deverão ser incluídas as informações não preenchidas pelo Sacador, mas que fazem parte da Duplicata e constam na base de dados SPC Grafeno, tais quais:
+   - Data da Emissão (corresponde a data da emissão/escrituração);
+   - Identificação do Sacador (CPF/CNPJ);
+   - Endereço do Sacador (Logradouro, Número, Complemento, Bairro, CEP, UF, Município);
+   - Tipo de assinatura (Sacador) (preencher com “Tácita”);
@20
-     - Data da Emissão (corresponde a data da emissão/escrituração);
-     - Identificação do Sacador (CPF/CNPJ);
-     - Endereço do Sacador (Logradouro, Número, Complemento, Bairro, CEP, UF, Município);
-     - Tipo de assinatura (Sacador) (preencher com “Tácita”);
- 
@27
-     - Se OK:
-         - Emitir/escriturar a Duplicata e atribuir o IUD (Identificador Único da Duplicata);
-         - Associar a IUD a uma UD;
-         - UD (Unidade de Duplicata) = mesmo Sacador, Sacado e Data de Vencimento da Duplicata.
-         - Verificar se Sacado já existe na base SPC Grafeno. Caso não exista, incluir na Base SPC Grafeno “Cadastro de Sacado” e na Base de Controle da PLAT (através da mensagem da PLAT ctrl.007), informando a situação do Sacado (“Duplicatas não liquidadas”). Caso exista e sua situação seja “Duplicatas liquidadas” ou “Não há Duplicatas para Sacado” alterar para “Duplicatas não liquidadas” na Base SPC Grafeno e na Base de Controle da PLAT (através da mensagem ctrl.011).
-             - SLA: A inclusão do vínculo com o Sacado na Base de Controle da PLAT deve ser realizada em até 10 minutos da emissão da primeira Duplicata contra o Sacado.
-         - O status da Duplicata no sistema deve ser:
-             - “Livre” (LIVR), se não houver um contrato de extensão automática (conforme definições da história AF-070 | AF-075); ou
-             - “Comprometida” (BLOQ), se a UD já estiver negociada ou houver um contrato de extensão automática (conforme definições da história AF-070 | AF-075);
-                 i. Os mesmos Efeitos de Negociação deverão ser aplicados à Duplicata recém-emitida.
-                 ii. O Sistema de Registro SPC Grafeno deve enviar notificação para o Agente Financiador caso esteja na borda SPC Grafeno ou via PLAT (mensagem ntfc.001) para o Sistema de Registro do titular ou beneficiário da Duplicata (conforme definições da história Notificar Registradora do Titular ou Beneficiário da DE).
-                 iii. O Sistema de Registro SPC Grafeno deve enviar notificação de efeito de negociação para o Sacado, conforme dados de contatos cadastrados no Sistema SPC Grafeno (conforme definições da história SO-025-Notificação ao Sacado).
-         - O Sistema de Escrituração deve notificar o Sacado sobre a emissão da Duplicata dentro do SLA previsto de até 5 minutos (conforme definições da história SO-025-Notificação ao Sacado).
-     - Se NÃO OK:
-         - Apresentar em tela as consistências realizadas para correção ou adequação pelo Sacador;
-         - O status da Duplicata no sistema deve ser “Pendente”.
- - A Duplicata deve ser exibida na tela de consulta de Duplicatas para visualização pelo Sacador.
- - O Sistema de Escrituração deve notificar o Sacado sobre a emissão da eneDuplicata em até 5 minutos (SLA).
- - O sistema de Escrituração deve manter no histórico da Duplicata a data, hora (timestamp) que identifique a escrituração (momento da emissão) como evidência do processo, e permitir a sua consulta. Exemplo:
- “[dd/mm/aaaa - hh:mm] Duplicata Emitida por (nome do usuário) com sucesso. (IUD: (número da IUD)).”
- - No mesmo dia em que a Duplicata foi emitida/escriturada o sistema de Escrituração deve enviar para registro no Sistema de Registro SPC Grafeno, e manter no histórico da Duplicata a data, hora (timestamp) que identifique o registro (momento do registro) como evidência do processo e permitir a sua consulta. Exemplo:t
- “[dd/mm/aaaa - hh:mm] Duplicata Registrada por SPC Grafeno com sucesso.”
- - Serão conciliadas pelo Sacador (conforme definições da história SR-155 – Conciliação de Sacador) entre outras informações, as seguintes relacionadas a emissão de Duplicatas:
-     - As Duplicatas Escriturais emitidas com as constantes nos sistemas de controle de operações mercantis dos Sacadores;
-     - Os documentos fiscais correspondentes às Duplicatas Escriturais emitidas e que a elas estejam associadas;
-     - Os instrumentos de pagamento correspondentes às Duplicatas Escriturais emitidas e que a elas estejam associados.
+ - Se OK:
+   - Emitir/escriturar a Duplicata e atribuir o IUD (Identificador Único da Duplicata);
+   - Associar a IUD a uma UD;
+   - UD (Unidade de Duplicata) = mesmo Sacador, Sacado e Data de Vencimento da Duplicata.
+   - Verificar se Sacado já existe na base SPC Grafeno. Caso não exista, incluir na Base SPC Grafeno “Cadastro de Sacado” e na Base de Controle da PLAT (através da mensagem da PLAT ctrl.007), informando a situação do Sacado (“Duplicatas não liquidadas”). Caso exista e sua situação seja “Duplicatas liquidadas” ou “Não há Duplicatas para Sacado” alterar para “Duplicatas não liquidadas” na Base SPC Grafeno e na Base de Controle da PLAT (através da mensagem ctrl.011).
+   - SLA: A inclusão do vínculo com o Sacado na Base de Controle da PLAT deverá ser realizada em até 10 minutos da emissão da primeira Duplicata contra o Sacado, considerando o tempo decorrido entre a data/hora de emissão da Duplicata e a data/hora de confirmação da inclusão do vínculo na Base de Controle da PLAT, conforme registro de log do sistema.
+   - O status da Duplicata no sistema deverá ser:
+     - “Livre” (LIVR), se não houver um contrato de extensão automática (conforme definições da história AF-070 | AF-075); ou
+     - “Comprometida” (BLOQ), se a UD já estiver negociada ou houver um contrato de extensão automática (conforme definições da história AF-070 | AF-075);
+       i. Os efeitos de negociação previstos para a UD deverão ser aplicados à Duplicata recém-emitida, conforme regras estabelecidas para negociação de UD.
+       ii. O Sistema de Registro SPC Grafeno deverá enviar notificação para o Agente Financiador quando a Duplicata estiver registrada no ambiente SPC Grafeno, ou via PLAT (mensagem ntfc.001) para o Sistema de Registro do titular ou beneficiário da Duplicata, conforme regras definidas na história Notificar Registradora do Titular ou Beneficiário da DE.
+       iii. O Sistema de Registro SPC Grafeno deverá enviar notificação de efeito de negociação para o Sacado, utilizando os dados de contato cadastrados no Sistema SPC Grafeno, conforme regras da história SO-025-Notificação ao Sacado.
+   - O Sistema de Escrituração deverá notificar o Sacado sobre a emissão da Duplicata no prazo máximo de 5 minutos a partir da confirmação da emissão, conforme regras estabelecidas na história SO-025-Notificação ao Sacado. O tempo será medido entre o timestamp de emissão e o timestamp de envio da notificação, conforme registro de log do sistema.
@54
- Restrições/Situações Especiais:
+ - Se NÃO OK:
+   - Apresentar em tela as consistências realizadas para correção ou adequação pelo Sacador;
+   - O status da Duplicata no sistema deverá ser “Pendente”.
+   - A Duplicata deverá ser exibida na tela de consulta de Duplicatas para visualização pelo Sacador.
+   - O Sistema de Escrituração deverá notificar o Sacado sobre a emissão da Duplicata em até 5 minutos (SLA).
+   - O sistema de Escrituração deverá manter no histórico da Duplicata a data, hora (timestamp) que identifique a escrituração (momento da emissão) como evidência do processo, e permitir a sua consulta.
+     Exemplo: “[dd/mm/aaaa - hh:mm] Duplicata Emitida por (nome do usuário) com sucesso. (IUD: (número da IUD)).”
+   - O sistema de Escrituração deverá, no mesmo dia em que a Duplicata foi emitida/escriturada, enviar para registro no Sistema de Registro SPC Grafeno. O sistema de Escrituração deverá manter no histórico da Duplicata a data, hora (timestamp) que identifique o registro (momento do registro) como evidência do processo e permitir a sua consulta.
+     Exemplo: “[dd/mm/aaaa - hh:mm] Duplicata Registrada por SPC Grafeno com sucesso.”
@56
+ - Serão conciliadas pelo Sacador (conforme definições da história SR-155 – Conciliação de Sacador) entre outras informações, as seguintes relacionadas à emissão de Duplicatas:
+   - As Duplicatas Escriturais emitidas com as constantes nos sistemas de controle de operações mercantis dos Sacadores;
+   - Os documentos fiscais correspondentes às Duplicatas Escriturais emitidas e que a elas estejam associadas;
+   - Os instrumentos de pagamento correspondentes às Duplicatas Escriturais emitidas e que a elas estejam associados.
+ 
+ **Restrições e Situações Específicas:**
+ 
@57
- - Caso seja emitida uma Duplicata para um Sacador que esteja com status “Inativo” (Base SPC Grafeno e Base de Controle da PLAT), o Sistema de Escrituração deve atualizar o status na Base SPC Grafeno e comandar uma atualização de status para “Ativo” através da mensagem ctrl.005.
- - Todos os dados obrigatórios devem ser preenchidos para que a emissão da Duplicata ocorra.
- - A IUD apenas pode ser gerada se todos os obrigatórios forem informados e válidos.
- - A Duplicata deve ser única e o sistema de Escrituração deverá validar sua unicidade, conforme:
-     - Sacador (CPF/CNPJ);
-     - Sacado (CPF/CNPJ);
-     - Número da Duplicata (número da fatura + sequencial da parcela (3));
-     - Valor da Duplicata;
-     - Data de Vencimento da Duplicata;
- - O Sacado deve ser notificado em até 5 minutos (SLA) da emissão da Duplicata.
- - Os dados do Sacado, quando informados na emissão da Duplicata, devem ser automaticamente cadastrados na base SPC Grafeno de “Cadastro de Sacado”. Os dados a serem armazenados são:
-     - Nome Completo/Razão Social;
-     - CPF/CNPJ;
-     - Logradouro;
-     - Número;
-     - Complemento;
-     - Bairro/Distrito;
-     - Município;
-     - CEP;
-     - UF;
-     - Telefone;
-     - E-mail.
- - Os dados do Sacado, quando não informados pelo Sacador na emissão, podem ser obtidos pelo Sistema de Escrituração na base de “Cadastro de Sacado”, quando existentes;
- Importante: Para o MVP, os dados do Sacado serão únicos na base SPC Grafeno e reutilizável pelos Sacadores para suas emissões, quando necessário. Podendo ser atualizados, quando um dado novo e diferente for informado.
- - A Duplicata, após emitida/escriturada, não deve ter os dados do Sacado alterado, caso estes dados sejam posteriormente atualizados na base de “Cadastro de Sacado”.
- - Os dados de Documento Fiscal, quando informados no momento da emissão/escrituração da Duplicata, devem ser validados conforme regras contidas na história “SR-080/SR-100/SR-110 - Atualizar Informações de
- Duplicata Escritural (pelo Sacador) -> item 2.2”, e considerar para a emissão que:
-     - O documento fiscal associado no momento da emissão da Duplicata deve possuir data de vencimento e valor de parcela da Duplicata.
- - Os dados de Avalista, quando informados no momento da emissão/escrituração da Duplicata, devem observar:
-     - Se Avalista for igual ao Sacador, o sistema deve indicar na tela resumo que o tipo de assinatura é “Tácita” e permitir a emissão/escrituração da Duplicata, caso as demais validações estiverem OK;
-     - Se Avalista for diferente do Sacador, o sistema deve disponibilizar mecanismo para assinatura eletrônica (a ser definido pelo time de desenvolvimento) do Avalista. Neste caso, a Duplicata deve permanecer com status “Pendente” até que a assinatura seja realizada e a partir disto a Duplicata possa ser emitida.
- - As validações dos dados da(s) Duplicata(s) devem ser as mesmas para as APIs interna e externa de emissão de Duplicatas.
+ - Caso seja emitida uma Duplicata para um Sacador que esteja com status “Inativo” (Base SPC Grafeno e Base de Controle da PLAT), o Sistema de Escrituração deverá atualizar o status na Base SPC Grafeno e comandar uma atualização de status para “Ativo” através da mensagem ctrl.005.
+ - Todos os dados obrigatórios deverão ser preenchidos para que a emissão da Duplicata ocorra.
+ - A IUD apenas pode ser gerada se todos os campos obrigatórios forem informados e válidos.
+ - A Duplicata deverá ser única e o sistema de Escrituração deverá validar sua unicidade, conforme:
+   - Sacador (CPF/CNPJ);
+   - Sacado (CPF/CNPJ);
+   - Número da Duplicata (número da fatura + sequencial da parcela (3));
+   - Valor da Duplicata;
+   - Data de Vencimento da Duplicata;
+ - O Sacado deverá ser notificado em até 5 minutos (SLA) da emissão da Duplicata.
+ - Os dados do Sacado, quando informados na emissão da Duplicata, deverão ser automaticamente cadastrados na base SPC Grafeno de “Cadastro de Sacado”. Os dados a serem armazenados são:
+   - Nome Completo/Razão Social;
+   - CPF/CNPJ;
+   - Logradouro;
+   - Número;
+   - Complemento;
+   - Bairro/Distrito;
+   - Município;
+   - CEP;
+   - UF;
+   - Telefone;
+   - E-mail.
+ - Os dados do Sacado, quando não informados pelo Sacador na emissão, deverão ser buscados pelo Sistema de Escrituração na base de “Cadastro de Sacado”, caso existam registros para o CPF/CNPJ informado. Caso não existam, o sistema deverá solicitar o preenchimento manual dos dados obrigatórios pelo Sacador.
+   Importante: Para o MVP, os dados do Sacado serão únicos na base SPC Grafeno e reutilizáveis pelos Sacadores para suas emissões, quando necessário. Os dados do Sacado deverão ser atualizados sempre que um novo dado diferente for informado pelo Sacador na emissão da Duplicata.
+ - A Duplicata, após emitida/escriturada, não deverá ter os dados do Sacado alterados em função de atualizações posteriores realizadas na base de “Cadastro de Sacado”. Ou seja, alterações futuras no cadastro do Sacado não impactam os dados já registrados na Duplicata emitida.
+ - Os dados de Documento Fiscal, quando informados no momento da emissão/escrituração da Duplicata, deverão ser validados conforme regras contidas na história “SR-080/SR-100/SR-110 - Atualizar Informações de Duplicata Escritural (pelo Sacador) -> item 2.2”, e considerar para a emissão que:
+   - O documento fiscal associado no momento da emissão da Duplicata deverá possuir data de vencimento e valor de parcela da Duplicata.
+ - Os dados de Avalista, quando informados no momento da emissão/escrituração da Duplicata, deverão observar:
+   - Se Avalista for igual ao Sacador, o sistema deverá indicar na tela resumo que o tipo de assinatura é “Tácita” e permitir a emissão/escrituração da Duplicata, caso as demais validações estejam OK;
+   - Se Avalista for diferente do Sacador, o sistema deverá disponibilizar mecanismo para assinatura eletrônica (a ser definido pelo time de desenvolvimento) do Avalista. Neste caso, a Duplicata deverá permanecer com status “Pendente” até que a assinatura seja realizada e a partir disto a Duplicata possa ser emitida.
+ - As validações dos dados da(s) Duplicata(s) deverão ser as mesmas para as APIs interna e externa de emissão de Duplicatas.
@94
- - O arquivo .CSV deve ser padronizado e permitir informar os dados para a emissão da Duplicata.
- - O Sistema de Escrituração deve apresentar tela (ver protótipo Jornada Sacador, menu “Gestão de Remessas”) para visualização do processamento do arquivo .CSV, contendo:
-     - Data/hora do Upload;
-     - Usuário responsável pelo Upload;
-     - Quantidade de Duplicatas (Total);
-     - Quantidade de Duplicatas (Emitidas);
-     - Quantidade de Duplicatas (Pendentes);
-     - Status do processamento do arquivo (a iniciar, em andamento, processado e erro);
-     - Motivos de Falhas (quando houver erro no processamento de alguma Duplicata);
- - A Duplicata deve ser exibida individualmente na tela de consulta de Duplicatas para visualização pelo Sacador.
- - As Duplicatas que não tiverem seus dados válidos devem ser apresentadas com o status “Pendente” para atualização posterior do Sacador.
- - A emissão/escrituração de Duplicatas a partir de upload de arquivo .CSV deve atender as mesmas regras e validações definidas no item 2.1 deste documento.
+ - O arquivo .CSV deverá ser padronizado e permitir informar os dados para a emissão da Duplicata.
+ - O Sistema de Escrituração deverá apresentar tela (ver protótipo Jornada Sacador, menu “Gestão de Remessas”) para visualização do processamento do arquivo .CSV, contendo:
+   - Data/hora do Upload;
+   - Usuário responsável pelo Upload;
+   - Quantidade de Duplicatas (Total);
+   - Quantidade de Duplicatas (Emitidas);
+   - Quantidade de Duplicatas (Pendentes);
+   - Status do processamento do arquivo (a iniciar, em andamento, processado e erro);
+   - Motivos de Falhas (quando houver erro no processamento de alguma Duplicata);
+ - A Duplicata deverá ser exibida individualmente na tela de consulta de Duplicatas para visualização pelo Sacador.
+ - As Duplicatas que não tiverem seus dados válidos deverão ser apresentadas com o status “Pendente” para atualização posterior do Sacador.
+ - A emissão/escrituração de Duplicatas a partir de upload de arquivo .CSV deverá atender as mesmas regras e validações definidas no item 2.1 deste documento.
+ 
@107
- - O arquivo para upload deve ser no formato .CSV com padrão de colunas definido pelo Sistema de Escrituração.
- - O Sistema deve suportar upload de arquivo conforme tamanho definido pelo time técnico.
- - O processamento do arquivo deve ser assíncrono e seu progresso apresentado em tela para acompanhamento do Sacador.
- - Duplicatas com erro/inconsistência no CSV não devem bloquear o processamento das demais.
- - Todas as ações (upload, erros, emissões) devem ser logadas pelo Sistema.
+ - O arquivo para upload deverá ser no formato .CSV com padrão de colunas definido pelo Sistema de Escrituração.
+ - O Sistema deverá suportar upload de arquivo com tamanho máximo de 10 MB.
+ - O processamento do arquivo deverá ser realizado de forma assíncrona, permitindo que o usuário acompanhe o progresso em tela, e o tempo de processamento para arquivos de até 10 MB não deverá exceder 3 minutos.
+ - Duplicatas com erro/inconsistência no CSV não deverão bloquear o processamento das demais.
+ - Todas as ações (upload, erros, emissões) deverão ser registradas em log pelo Sistema, incluindo data/hora, usuário responsável, tipo de ação, status e detalhes do evento, em formato estruturado conforme padrão de logs do sistema.
@125
- | Responsável pela confirmação ou manifestação | Alfa (100) | Opcional | O preenchimento deste campo deve ser obrigatório quando Sacado for CNPJ.
+ | Responsável pela confirmação ou manifestação | Alfa (100) | Opcional | O preenchimento deste campo deve ser obrigatório quando Sacado for CNPJ. |
@136
- | Município | Alfa (100) | Obrigatório | Indicação do Município como Praça de Pagamento da Duplicata Escritural.
+ | Município | Alfa (100) | Obrigatório | Indicação do Município como Praça de Pagamento da Duplicata Escritural. |
@143
- | Número da Parcela | Alfa (3) | Obrigatório | Número da parcela da Duplicata Escritural. | 
+ | Número da Parcela | Alfa (3) | Obrigatório | Número da parcela da Duplicata Escritural. |
@157
- | Descrição | Alfa (255) | Opcional | Cláusulas contratuais e outras informações importantes da operação. |
- | Outros Encargos | Alfa (255) | Opcional | Demais comissões e encargos |
+ | Descrição | Alfa (255) | Opcional | Cláusulas contratuais e informações detalhadas sobre condições, obrigações e direitos das partes envolvidas na operação. |
+ | Outros Encargos | Alfa (255) | Opcional | Informar taxas, tarifas, comissões e encargos financeiros adicionais previstos contratualmente e não contemplados nos campos anteriores. |
@173
- | 6.3. Endereço do Avalista (opcional, porém obrigatório se preenchido Avalista) | 
+ | 6.3. Endereço do Avalista (opcional, porém obrigatório se preenchido Avalista) |
@180
- | Município | Alfa (100) | Opcional |Município do endereço do avalista. |
+ | Município | Alfa (100) | Opcional | Município do endereço do avalista. |
@186
- | Tipo de informação de domicílio | Alfa (2) | Obrigatório | Tipo de informação de domicílio onde o pagamento será liquidado: Conta Corrente; Conta de Pagamento; boleto ou PIX ou PIX Copia e Cola |
+ | Tipo de informação de domicílio | Alfa (2) | Obrigatório | Tipo de informação de domicílio onde o pagamento será liquidado: Conta Corrente; Conta de Pagamento; boleto; PIX; ou PIX Copia e Cola |
@188
- | COMPE da Instituição de Domícilio para cobrança | Alfa (3) | Opcional | Código COMPE da Instituição de Domicílio. Complementar com 0 à esquerda. Utilizar tabela BCB para seleção pelo usuário (incluir referência no anexo). |
+ | COMPE da Instituição de Domicílio para cobrança | Alfa (3) | Opcional | Código COMPE da Instituição de Domicílio. Complementar com 0 à esquerda. Utilizar tabela BCB para seleção pelo usuário (referência: Catálogo de Códigos de Instituições do Banco Central do Brasil, disponível em https://www.bcb.gov.br/estabilidadefinanceira/compe). |
@196
- | Tipo de Instrumento | Alfa (4) | Obrigatório | Tipo de operação correspondente à entrada, sendo: Boleto, Transferência Bancária, PIX ou PIX Copia e Cola | 
+ | Tipo de Instrumento | Alfa (4) | Obrigatório | Tipo de operação correspondente à entrada, sendo: Boleto, Transferência Bancária, PIX ou PIX Copia e Cola |
@199
- | Tipo de boleto | Alfa (2) | Opcional | Boleto simples ou boleto dinâmico |
+ | Tipo de boleto | Alfa (2) | Opcional | Indicar: "01" para boleto simples (pagamento em qualquer banco até o vencimento, sem registro de alterações dinâmicas) ou "02" para boleto dinâmico (boleto com possibilidade de alteração de valor, vencimento ou beneficiário após emissão, conforme padrão Febraban). |
@204
- | COMPE da Instituição de Domicílio | Alfa (3) | Opcional | Código COMPE da Instituição de Domicílio para cobrança. Utilizar tabela BCB para seleção pelo usuário (incluir referência no anexo). |
+ | COMPE da Instituição de Domicílio | Alfa (3) | Opcional | Código COMPE da Instituição de Domicílio para cobrança. Utilizar tabela BCB para seleção pelo usuário (referência: Catálogo de Códigos de Instituições do Banco Central do Brasil, disponível em https://www.bcb.gov.br/estabilidadefinanceira/compe). |
@212
- | PIX Copia e Cola | Alfa (32) | Opcional | Chave de pagamento de uso único, devendo incluir em seu conteúdo informacional o número da Duplicata Escritural. |
+ | PIX Copia e Cola | Alfa (32) | Opcional | Chave de pagamento gerada exclusivamente para a transação da Duplicata Escritural, válida para uso único e contendo obrigatoriamente o número da Duplicata Escritural no conteúdo informacional, conforme padrão do Banco Central do Brasil para Pix Copia e Cola. |
@215
- 
@221
- 
@223
+   - Validação de Sacador (ativo, sem restrições).
+   - Campos obrigatórios preenchidos.
+   - Tela de resumo com revisão do Sacador, quando preenchimento manual.
+   - Geração de IUD e vinculação a UD.
+   - Status correto da Duplicata (LIVR/BLOQ/Pendente).
+   - Tratamento automático do Sacado (cadastro/atualização na base de Cadastro de Sacado SPC Grafeno e Base de Controle da PLAT), respeitando os SLAs previstos.
+   - Unicidade da Duplicata garantida.
+   - Registro de histórico com timestamps e hashes.
+   - Arquivo CSV é o único formato aceito.
+   - Processamento do arquivo CSV disponível para consulta.
+   - O sistema deverá validar se o arquivo CSV contém dados de ao menos uma Duplicata para que possa ser realizado processamento.
+   - Quando upload de arquivo CSV, os campos obrigatórios das Duplicatas deverão estar preenchidos e caso não estejam a Duplicata deverá constar com status “Pendente” no Sistema para atualização manual do Sacador.
+   - Quando upload de arquivo CSV, o Sistema deverá aplicar as mesmas validações da emissão individual (item 2.1).
+   - Quando upload de arquivo CSV, erros/inconsistências deverão ser detalhados por linha/registro do CSV, onde o usuário deverá poder baixar um log de erros após o processamento.
+   - A estrutura dos dados deverá seguir o dicionário de dados da PLAT (Catálogo de Dados da PLAT, versão vigente disponível em https://www.plat.com.br/dicionario-de-dados).
@224
-     - Validação de Sacador (ativo, sem restrições).
-     - Campos obrigatórios preenchidos.
-     - Tela de resumo com revisão do Sacador, quando preenchimento manual.
-     - Geração de IUD e vinculação a UD.
-     - Status correto da Duplicata (LIVR/BLOQ/Pendente).
-     - Tratamento automático do Sacado (cadastro/atualização na base de Cadastro de Sacado SPC Grafeno e Base de Controle da PLAT), respeitando os SLAs previstos.
-     - Unicidade da Duplicata garantida.
-     - Registro de histórico com timestamps e hashes.
-     - Arquivo CSV é o único formato aceito.
-     - Processamento do arquivo CSV disponível para consulta.
-     - O sistema deve validar se o arquivo CSV contém dados de ao menos Duplicata para que possa ser realizado processamento.
-     - Quando upload de arquivo CSV, os campos obrigatórios das Duplicatas devem estar preenchidos e caso não estejam a Duplicata deve constar com status “Pendente” no Sistema para atualização manual do Sacador.
-     - Quando upload de arquivo CSV, o Sistema deve aplicar as mesmas validações da emissão individual (item 2.1).
-     - Quando upload de arquivo CSV, erros/inconsistências devem ser detalhados por linha/registro do CSV, onde o usuário deve poder baixar um log de erros após o processamento.
-     - A estrutura dos dados deve seguir o dicionário de dados da PLAT (Catálogo).
- 
@248
- | Cadastro de Sacado inexistente na base SPC Grafeno | Sacador informa dados de um Sacado com CNPJ/CPF que não consta na base SPC Grafeno | 1. Sistema deve incluir novo registro na base "Cadastro de Sacado" do SPC Grafeno 2. Enviar mensagem ctrl.007 para PLAT com situação "Duplicatas não liquidadas" 3. Registrar ação no histórico da Duplicata |
- | Sacado existente com situação 'Duplicatas liquidadas' | Sacador informa CNPJ/CPF de Sacado que existe na base SPC Grafeno com situação "Duplicatas liquidadas" | 1. Sistema deve atualizar situação para "Duplicatas não liquidadas" na base SPC Grafeno 2. Enviar mensagem ctrl.011 para PLAT 3. Registrar ação no histórico da Duplicata |
- | Sacado existente com situação 'Não há Duplicatas' | Sacador informa CNPJ/CPF de Sacado que existe na base SPC Grafeno com situação | 1. Sistema deve atualizar situação para "Duplicatas não liquidadas" na base SPC Grafeno "Não há Duplicatas para Sacado" 2. Enviar mensagem ctrl.011 para PLAT 3. Registrar ação no histórico da Duplicata |
- | Sacado existente com situação 'Duplicatas não liquidadas' | Sacador informa CNPJ/CPF de Sacado que já consta na base SPC Grafeno com situação "Duplicatas não liquidadas" | 1. Sistema mantém situação existente 2. Não envia mensagem para PLAT 3. Registra consulta no histórico da Duplicata | 
+ | Cadastro de Sacado inexistente na base SPC Grafeno | Sacador informa dados de um Sacado com CNPJ/CPF que não consta na base SPC Grafeno | 1. Sistema deverá incluir novo registro na base "Cadastro de Sacado" do SPC Grafeno 2. Enviar mensagem ctrl.007 para PLAT com situação "Duplicatas não liquidadas" 3. Registrar ação no histórico da Duplicata |
+ | Sacado existente com situação 'Duplicatas liquidadas' | Sacador informa CNPJ/CPF de Sacado que existe na base SPC Grafeno com situação "Duplicatas liquidadas" | 1. Sistema deverá atualizar situação para "Duplicatas não liquidadas" na base SPC Grafeno 2. Enviar mensagem ctrl.011 para PLAT 3. Registrar ação no histórico da Duplicata |
+ | Sacado existente com situação 'Não há Duplicatas' | Sacador informa CNPJ/CPF de Sacado que existe na base SPC Grafeno com situação | 1. Sistema deverá atualizar situação para "Duplicatas não liquidadas" na base SPC Grafeno "Não há Duplicatas para Sacado" 2. Enviar mensagem ctrl.011 para PLAT 3. Registrar ação no histórico da Duplicata |
+ | Sacado existente com situação 'Duplicatas não liquidadas' | Sacador informa CNPJ/CPF de Sacado que já consta na base SPC Grafeno com situação "Duplicatas não liquidadas" | 1. Sistema mantém situação existente 2. Não envia mensagem para PLAT 3. Registra consulta no histórico da Duplicata |
```