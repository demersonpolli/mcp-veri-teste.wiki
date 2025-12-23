História de Usuário: SR-060 | Emitir Duplicata Escritural – por comando do  Sacador (Upload de arquivo e preenchimento manual) - inclui "Gestão de Vínculos do Sacado (Sacador x Sacado)"

1) Descrição

Como Sacador desejo emitir uma Duplicata Escritural através da interface web SPC Grafeno podendo ser por:  

✓ Preenchimento manual, em tela, dos campos obrigatórios de uma Duplicata  Escritural; ou 

✓ Upload de um arquivo .CSV padronizado com os dados de uma ou mais  Duplicatas.  

Para formalizar uma transação mercantil, cujo pagamento é definido “a prazo” com  uma fatura relativa à venda efetiva de bens e/ou prestação de serviços. 

2) Descrição das Funcionalidades / Regras de Negócio 

2.1) Preenchimento manual, em tela, dos campos obrigatórios de uma  Duplicata Escritural 

O que faz? O Sacador preenche manualmente os campos com as informações da  Duplicata Escritural a ser emitida.  

✓ Após o preenchimento dos campos, o Sistema de Escrituração deve  apresentar tela resumo com todos os dados para visualização e validação  do Sacador.  

✓ Na tela resumo deve ser incluídas as informações não preenchidas pelo  Sacador, mas que fazem parte da Duplicata e constam na base de dados  SPC Grafeno, tais quais: 

o Data da Emissão (corresponde a data da emissão/escrituração); o Identificação do Sacador (CPF/CNPJ); 

o Endereço do Sacador (Logradouro, Número, Complemento, Bairro,  CEP, UF, Município); 

o Tipo de assinatura (Sacador) (preencher com “Tácita”); 

✓ Com o aceite do Sacador na tela resumo, o sistema de Escrituração deverá  validar os dados, e: 

o Se OK: 

▪ Emitir/escriturar a Duplicata e atribuir o IUD (Identificador  Único da Duplicata); 

▪ Associar a IUD a uma UD;

• UD (Unidade de Duplicata) = mesmo Sacador, Sacado  e Data de Vencimento da Duplicata. 

▪ Verificar se Sacado já existe na base SPC Grafeno. Caso não  exista, incluir na Base SPC Grafeno “Cadastro de Sacado” e na  Base de Controle da PLAT (através da mensagem da PLAT  ctrl.007), informando a situação do Sacado (“Duplicatas não  liquidadas”). Caso exista e sua situação seja “Duplicatas  liquidadas” ou “Não há Duplicatas para Sacado” alterar para  “Duplicatas não liquidadas” na Base SPC Grafeno e na Base  de Controle da PLAT (através da mensagem ctrl.011). 

• SLA: A inclusão do vínculo com o Sacado na Base de  Controle da PLAT deve ser realizada em até 10 minutos  da emissão da primeira Duplicata contra o Sacado. 

▪ O status da Duplicata no sistema deve ser: 

• “Livre” (LIVR), se não houver um contrato de extensão  automática (conforme definições da história AF-070 |  AF-075); ou 

• “Comprometida” (BLOQ), se a UD já estiver negociada  ou houver um contrato de extensão automática  (conforme definições da história AF-070 | AF-075); 

i. Os mesmos Efeitos de Negociação deverão ser  
aplicados à Duplicata recém-emitida. 

ii. O Sistema de Registro SPC Grafeno deve enviar notificação para o Agente Financiador caso esteja na borda SPC Grafeno ou via PLAT (mensagem ntfc.001) para o Sistema de Registro do titular ou beneficiário da Duplicata (conforme definições da história Notificar Registradora do Titular ou Beneficiário da DE). 

iii. O Sistema de Registro SPC Grafeno deve enviar notificação de efeito de negociação para o Sacado, conforme dados de contatos cadastrados no Sistema SPC Grafeno (conforme definições da história SO-025-Notificação ao Sacado). 

▪ O Sistema de Escrituração deve notificar o Sacado sobre a  emissão da Duplicata dentro do SLA previsto de até 5 minutos (conforme definições da história SO-025-Notificação ao  Sacado).  

o Se NÃO OK:

▪ Apresentar em tela as consistências realizadas para correção  ou adequação pelo Sacador; 

▪ O status da Duplicata no sistema deve ser “Pendente”. 

✓ A Duplicata deve ser exibida na tela de consulta de Duplicatas para  visualização pelo Sacador. 

✓ O Sistema de Escrituração deve notificar o Sacado sobre a emissão da  eneDuplicata em até 5 minutos (SLA). 

✓ O sistema de Escrituração deve manter no histórico da Duplicata a data,  hora (timestamp) que identifique a escrituração (momento da emissão) como evidência do processo, e permitir a sua consulta. Exemplo: “[dd/mm/aaaa - hh:mm] Duplicata Emitida por (nome do usuário) com  sucesso. (IUD: (número da IUD)).” 

✓ No mesmo dia em que a Duplicata foi emitida/escriturada o sistema de  Escrituração deve enviar para registro no Sistema de Registro SPC Grafeno,  e manter no histórico da Duplicata a data, hora (timestamp) que identifique  o registro (momento do registro) como evidência do processo e permitir a  sua consulta. Exemplo: “[dd/mm/aaaa - hh:mm] Duplicata Registrada por SPC Grafeno com  sucesso.” 

✓ Serão conciliadas pelo Sacador (conforme definições da história SR-155 – Conciliação de Sacador) entre outras informações, as seguintes relacionadas a emissão de Duplicatas: 

o As Duplicatas Escriturais emitidas com as constantes nos sistemas  de controle de operações mercantis dos Sacadores;  

o Os documentos fiscais correspondentes às Duplicatas  Escriturais emitidas e que a elas estejam associadas; 

o Os instrumentos de pagamento correspondentes às Duplicatas  Escriturais emitidas e que a elas estejam associados.
 
Restrições/Situações Especiais:  

✓ Se Sacador tiver alguma restrição no Sistema de Escrituração SPC Grafeno  (status “Restrito”) não pode emitir Duplicata (conforme história SR-999-Incluir ou atualizar vínculo com o Sacador na Base de Controle). 

✓ Caso seja emitida uma Duplicata para um Sacador que esteja com status  “Inativo” (Base SPC Grafeno e Base de Controle da PLAT), o Sistema de  Escrituração deve atualizar o status na Base SPC Grafeno e comandar uma  atualização de status para “Ativo” através da mensagem ctrl.005.

✓ Todos os dados obrigatórios devem ser preenchidos para que a emissão da  Duplicata ocorra.  

✓ A IUD apenas pode ser gerada se todos os obrigatórios forem informados e  válidos.  

✓ A Duplicata deve ser única e o sistema de Escrituração deverá validar sua unicidade, conforme: 

o Sacador (CPF/CNPJ); 

o Sacado (CPF/CNPJ); 

o Número da Duplicata (número da fatura + sequencial da parcela (3)); o Valor da Duplicata; 

o Data de Vencimento da Duplicata; 

✓ O Sacado deve ser notificado em até 5 minutos (SLA) da emissão da  Duplicata. 

✓ Os dados do Sacado, quando informados na emissão da Duplicata, devem  ser automaticamente cadastrados na base SPC Grafeno de “Cadastro de  Sacado”. Os dados a serem armazenados são:  

o Nome Completo/Razão Social; 

o CPF/CNPJ; 

o Logradouro; 

o Número; 

o Complemento; 

o Bairro/Distrito; 

o Município; 

o CEP; 

o UF; 

o Telefone; 

o E-mail. 

✓ Os dados do Sacado, quando não informados pelo Sacador na emissão,  podem ser obtidos pelo Sistema de Escrituração na base de “Cadastro de  Sacado”, quando existentes; 
Importante: Para o MVP, os dados do Sacado serão únicos na base  SPC Grafeno e reutilizável pelos Sacadores para suas emissões,  quando necessário. Podendo ser atualizados, quando um dado novo  e diferente for informado. 

✓ A Duplicata, após emitida/escriturada, não deve ter os dados do Sacado  alterado, caso estes dados sejam posteriormente atualizados na base de  “Cadastro de Sacado”. 

✓ Os dados de Documento Fiscal, quando informados no momento da  emissão/escrituração da Duplicata, devem ser validados conforme regras  contidas na história “SR-080/SR-100/SR-110 - Atualizar Informações de Duplicata Escritural (pelo Sacador) -> item 2.2”, e considerar para a  emissão que: 

o O documento fiscal associado no momento da emissão da Duplicata deve possuir data de vencimento e valor de parcela da Duplicata. ✓ Os dados de Avalista, quando informados no momento da  emissão/escrituração da Duplicata, devem observar: 

o Se Avalista for igual ao Sacador, o sistema deve indicar na tela  resumo que o tipo de assinatura é “Tácita” e permitir a  emissão/escrituração da Duplicata, caso as demais validações  estiverem OK; 

o Se Avalista for diferente do Sacador, o sistema deve disponibilizar  mecanismo para assinatura eletrônica (a ser definido pelo time de  desenvolvimento) do Avalista. Neste caso, a Duplicata deve  permanecer com status “Pendente” até que a assinatura seja  realizada e a partir disto a Duplicata possa ser emitida. 

✓ As validações dos dados da(s) Duplicata(s) devem ser as mesmas para as  APIs interna e externa de emissão de Duplicatas. 
2.2) Upload de um arquivo .CSV padronizado com os dados de uma ou mais  Duplicatas 
O que faz? O Sacador realiza o upload de um arquivo .CSV, através de interface web do Sistema de Escrituração, com as informações de uma ou mais Duplicatas para  emissão. 

✓ O arquivo .CSV deve ser padronizado e permitir informar os dados para a  emissão da Duplicata. 

✓ O Sistema de Escrituração deve apresentar tela (ver protótipo Jornada  Sacador, menu “Gestão de Remessas”) para visualização do processamento  do arquivo .CSV, contendo: 

o Data/hora do Upload; 

o Usuário responsável pelo Upload; 

o Quantidade de Duplicatas (Total); 

o Quantidade de Duplicatas (Emitidas); 

o Quantidade de Duplicatas (Pendentes); 

o Status do processamento do arquivo (a iniciar, em andamento,  processado e erro); 

o Motivos de Falhas (quando houver erro no processamento de alguma  Duplicata); 

✓ A Duplicata deve ser exibida individualmente na tela de consulta de  Duplicatas para visualização pelo Sacador.

✓ As Duplicatas que não tiverem seus dados válidos devem ser apresentadas  com o status “Pendente” para atualização posterior do Sacador. 

✓ A emissão/escrituração de Duplicatas a partir de upload de arquivo .CSV  deve atender as mesmas regras e validações definidas no item 2.1 deste  documento. 

Restrições:  

✓ O arquivo para upload deve ser no formato .CSV com padrão de colunas  definido pelo Sistema de Escrituração. 

✓ O Sistema deve suportar upload de arquivo conforme tamanho definido pelo  time técnico.  

✓ O processamento do arquivo deve ser assíncrono e seu progresso  apresentado em tela para acompanhamento do Sacador. 

✓ Duplicatas com erro/inconsistência no CSV não devem bloquear o  processamento das demais. 

✓ Todas as ações (upload, erros, emissões) devem ser logadas pelo Sistema. 

3) Lista de campos para emissão a serem informados:

| Campo <br> | Fomato/ <br>Tamanho<br> | Requisito na  Emissão <br> | Validação<br> |
| --- | --- | --- | --- |
| 1. Identificador da Duplicata Escritural pelo Sacador<br> |
| Identificador da  <br>Duplicata <br> | 45 posições  <br>(alfa)<br> | Opcional <br> | Identificação da Duplicata Escritural que consta dos  controles do Sacador<br> |
| 2. Partes<br> |
| 2.1. Sacado<br> |
| Identificação <br> | Alfa (11 ou 14) <br> | Obrigatório <br> | A identificação do Sacado do documento fiscal (CPF ou CNPJ)<br> |
| Nome/Razão Social <br> | Alfa (100) <br> | Obrigatório <br> | Nome ou Razão Social do Sacado. <br> |
| E-mail do Sacado <br> | E-mail (100) <br> | Obrigatório <br> | E-mail para envio de mensagens ao Sacado.<br> |
| Telefone móvel <br> | Numérico (11) <br> | Opcional <br> | Número de telefone para contato com o Sacado.<br> |
| Responsável pela  confirmação ou  <br>manifestação <br> | Alfa (100) <br> | Opcional <br> | O preenchimento deste campo deve ser obrigatório  quando Sacado for CNPJ.<br> |
| 2.1.1 Endereço do Sacado<br> |
| Logradouro <br> | Alfa (60) <br> | Obrigatório <br> | Logradouro do endereço do Sacado. <br> |
| Número <br> | Alfa (20) <br> | Obrigatório <br> | Número do endereço do Sacado.<br> |
| Complemento <br> | Alfa (100) <br> | Opcional <br> | Complemento do endereço do Sacado.<br> |
| Bairro <br> | Alfa (100) <br> | Obrigatório <br> | Bairro do endereço do Sacado. <br> |
| CEP <br> | Numérico (8) <br> | Obrigatório <br> | CEP do endereço do Sacado. <br> |
| UF <br> | Alfa (2) <br> | Obrigatório <br> | UF do endereço do Sacado. <br> |
| Município <br> | Alfa (100) <br> | Obrigatório <br> | Município do endereço do Sacado.<br> |
| 2.1.2. Praça de Pagamento do Sacado<br> |
| Estado <br> | Alfa (2) <br> | Obrigatório <br> | Indicação do Estado como Praça de Pagamento da Duplicata Escritural.<br> |
| Município <br> | Alfa (100) <br> | Obrigatório <br> | Indicação do Município como Praça de Pagamento da Duplicata Escritural.<br> |
| 3. Lista de Informações relacionados à Fatura<br> |
| Fatura <br> | Alfa (60) <br> | Obrigatório<br> | Número da fatura atrelada à Duplicata EscrituralNF-e e CT-e: Número da Nota + Número da Duplicata NFS-e SP: Número da Nota<br> |

  
  

| Valor Total da  Fatura<br> | Numérico  <br>(14,2) <br> | Obrigatório <br> | Valor total da correspondente fatura, contrato ou documento fiscal, mesmo que existam descontos  concedidos pelo Sacador no valor a ser efetivamente  pago pelo Sacado<br> |
| --- | --- | --- | --- |
| Valor do desconto <br> | Numérico  <br>(14,2) <br> | Opcional<br> | Valor de desconto concedido no momento de emissão, em Reais referente ao desconto aplicado ao valor total  da fatura<br> |
| 4. Lista de Informações relacionados à Duplicata <br> |
| Tipo da Duplicata <br> | Alfa (2) <br> | Obrigatório<br> | Tipo de operação correspondente à entrada: DM = Duplicata Mercantil  DS = Duplicata de Serviços<br> |
| Número da Parcela <br> | Alfa (3) <br> | Obrigatório <br> | Número da parcela da Duplicata Escritural. <br> |
| Data de vencimento <br> | Data (AAAA <br>MM-DD) <br> | Obrigatório <br> | Data de vencimento da Duplicata Escritural deve ser maior que a sua data de emissão (Se não informada, a  Duplicata não será emitida até ocorrer a atualização da  data de vencimento)<br> |
| Valor da Duplicata <br> | Numérico  <br>(14,2) <br> | Obrigatório<br> | Valor total da Duplicata Escritural deve sempre apresentar o valor total da sua correspondente parcela  a ser efetivamente paga pelo Sacado.<br> |
| 4.1 Abatimento (opcional)<br> |
| Valor Desconto <br> | Valor <br> | Opcional <br> | Valor de desconto concedido no momento de emissão, em Porcentagem do valor a pagar<br> |
| Motivo do  Abatimento <br> | Alfa (1) <br> | Opcional<br> | P = Desconto por pontualidade no pagamentoN = Desconto negociado independente da data de  pagamento<br> |
| 4.2. Atraso (opcional)<br> |
| Juros de mora <br> | Numérico  <br>(14,2) <br> | Opcional <br> | Valor ao dia dos juros por pagamento em atraso.<br> |
| Multa <br> | Numérico  <br>(14,2) <br> | Opcional <br> | Valor da multa por pagamento em atraso.<br> |
| Cláusula Penal <br> | Alfa (255) <br> | Opcional <br> | Em caso de atraso, como se corrige o valor da operação de crédito. Se não tiver: “Nada consta”<br> |
| Encargos  <br>moratórios <br> | Decimal (4,4) <br> | Opcional <br> | Encargos moratórios.<br> |
| 4.3. Juros (opcional)<br> |
| Percentual <br> | Decimal (4,4) <br> | Opcional <br> | Taxa anualizada em percentual. Admite-se 0,00. <br> |
| Indexador <br> | Alfa (1) <br> | Opcional<br> | Informar o indexador da operação. 1 = Taxa Prefixada; 2 = Taxa Selic; 3 = Taxa DI; 4 = IPCA; 5 = IGPM; 6 = Moeda Dólar; 7 = Moeda  Euro; e 8 = Outros.<br> |
| 4.4. Informações Complementares (opcional)<br> |
| Descrição <br> | Alfa (255) <br> | Opcional <br> | Cláusulas contratuais e outras informações importantes da operação.<br> |
| Outros Encargos <br> | Alfa (255) <br> | Opcional <br> | Demais comissões e encargos<br> |
| 5. Documentos Fiscais (opcional, porém obrigatório se preenchido qualquer item do bloco) <br> |
| Tipo de documento  fiscal <br> | Alfa (4) <br> | Opcional<br> | Cupom Fiscal Eletrônico (SAT CF-e)Nota Fiscal de Consumidor eletrônica (NFC-e) Nota Fiscal eletrônica (NF-e) - MERCANTIL Nota Fiscal de Serviços eletrônica (NFS-e) <br>Conhecimento de Transporte eletrônico (CT-e) - MERCANTIL <br>Manifesto Eletrônico de Documentos Fiscais (MDF e)Recibo de Pagamento Autônomo (RPA)<br> |
| Chave de acesso <br> | Alfa (44) <br> | Opcional <br> | Chave de Consulta do Documento Fiscal atrelado à Duplicata<br> |
| Número do  documento <br> | Alfa (10) <br> | Opcional <br> | Número do documento fiscal associado à Duplicata  Escritural.<br> |
| Série do documento <br> | Numérico (3) <br> | Opcional <br> | Série do documento fiscal associado à Duplicata Escritural.<br> |
| 6. Avalista<br> |
| 6.1. Identificação do Avalista (opcional, porém obrigatório se preenchido Avalista)<br> |
| Identificação <br> | Alfa (11 ou 14) <br> | Opcional <br> | Documento do avalista (CPF ou CNPJ).<br> |
| Nome <br> | Alfa (100) <br> | Opcional <br> | Nome do avalista.<br> |
| Estado civil <br> | Alfa (1)<br> | Obrigatório, se  informado  <br>avalista <br>pessoa física<br> | 1 = Solteiro <br>2 = Casado ou em União Estável, com comunhão  universal <br>3 = Casado ou em União Estável com comunhão <br> |
|   <br> |   <br> |   <br> | parcial4 = Casado ou em União Estável com separação total 5 = Casado ou em União Estável com separação  obrigatória <br>6 = Viúvo <br>7 = Divorciado <br>8 = Participação final nos aquestos<br> |
| --- | --- | --- | --- |
| E-mail do Avalista <br> | E-mail (100) <br> | Opcional <br> | E-mail para envio de mensagens ao Avalista.<br> |
| 6.2. Cônjuge (opcional, porém obrigatório se estado civil igual a 2, 3, 4 ou 5)<br> |
| Nome <br> | Alfa (255) <br> | Opcional <br> | Nome do cônjuge do avalista.<br> |
| CPF <br> | Alfa (11) <br> | Opcional <br> | CPF do cônjuge do avalista.<br> |
| 6.3. Endereço do Avalista (opcional, porém obrigatório se preenchido Avalista)<br> |
| Logradouro <br> | Alfa (60) <br> | Opcional <br> | Logradouro do endereço do avalista.<br> |
| Número <br> | Alfa (20) <br> | Opcional <br> | Número do endereço do avalista.<br> |
| Complemento <br> | Alfa (100) <br> | Opcional <br> | Complemento do endereço do avalista.<br> |
| Bairro <br> | Alfa (100) <br> | Opcional <br> | Bairro do avalista.<br> |
| CEP <br> | Numérico (8) <br> | Opcional <br> | CEP do endereço do avalista.<br> |
| UF <br> | Alfa (2) <br> | Opcional <br> | UF do endereço do avalista.<br> |
| Município <br> | Alfa (100) <br> | Opcional <br> | Município do endereço do avalista.<br> |
| 6.4 Assinatura do Avalista (opcional)<br> |
| Tipo de assinatura <br> | Alfa (4) <br> | Opcional <br> | Preencher com “Tácita” (se Avalista = Sacador)<br> |
| Conteúdo da  Assinatura <br> | Alfa (100) <br> | Opcional <br> | Assinatura do Avalista (preencher apenas quando  Avalista for diferente de Sacador).<br> |
| 7. Informações de Pagamento<br> |
| 7.1. Domicílio de Pagamento<br> |
| Tipo de informação  de domicílio <br> | Alfa (2) <br> | Obrigatório<br> | Tipo de informação de domicílio onde o pagamento será liquidado: Conta Corrente; Conta de Pagamento;  boleto ou PIX ou PIX Copia e Cola<br> |
| 7.1.1. Conta (obrigatório caso tipo Conta Corrente ou Conta de Pagamento)<br> |
| COMPE da  Instituição de  Domícilio para  cobrança<br> | Alfa (3) <br> | Opcional<br> | Código COMPE da Instituição de Domicílio.  Complementar com 0 à esquerda.  <br>Utilizar tabela BCB para seleção pelo usuário (incluir  referência no anexo).<br> |
| Agência domicílio  para cobrança <br> | Alfa (4) <br> | Opcional <br> | Agência domicílio para liquidação da Duplicata  Escritural. <br> |
| Conta Corrente ou  de Pagamento <br> | Alfa (20) <br> | Opcional <br> | Conta domicílio para liquidação da Duplicata  Escritural. <br> |
| Dígito da conta <br> | Alfa (2) <br> | Opcional <br> | Dígito verificador da conta<br> |
| 7.1.2. Pix (obrigatório caso tipo PIX)<br> |
| Tipo de chave PIX <br> | Alfa (3 ou 4) <br> | Opcional <br> | Tipos de chave PIX, podendo ser:CPF, CNPJ, Celular, E-mail ou Chave aleatória<br> |
| 7.2. Instrumento<br> |
| 7.2.1. Instrumento de Pagamento<br> |
| Tipo de  Instrumento<br> | Alfa (4) <br> | Obrigatório <br> | Tipo de operação correspondente à entrada, sendo: Boleto, Transferência Bancária, PIX ou PIX  Copia e Cola<br> |
| 7.2.1.1 Boleto (obrigatório caso instrumento de pagamento boleto)<br> |
| Linha Digitável do  Boleto<br> | Alfa (48) <br> | Opcional <br> | Código de Barras do Boleto para Liquidação da Duplicata Escritural, quando aplicável. <br> |
| Tipo de boleto <br> | Alfa (2) <br> | Opcional <br> | Boleto simples ou boleto dinâmico<br> |
| ID do boleto <br> | Alfa (48) <br> | Opcional <br> | IDDA <br> |
| 7.2.1.2 Transferência Bancária / Conta (obrigatório caso instrumento de pagamento transferência  bancária/conta)<br> |
| Titular domicílio <br> | Alfa (11 ou 14) <br> | Opcional <br> | Identificação do titular da conta domicílio.<br> |
| Tipo de conta <br> | Alfa (2) <br> | Opcional <br> | Tipo de conta onde o pagamento será liquidado:Conta Corrente ou Conta de Pagamento<br> |
| COMPE da  Instituição de  Domicílio <br> | Alfa (3) <br> | Opcional<br> | Código COMPE da Instituição de Domicílio para cobrança. Utilizar tabela BCB para seleção pelo usuário (incluir  referência no anexo).<br> |
| Agência domicílio <br> | Alfa (4) <br> | Opcional <br> | Agência domicílio para liquidação da Duplicata Escritural. <br> |
| Conta domicílio <br> | Alfa (20) <br> | Opcional <br> | Conta domicílio para liquidação da Duplicata Escritural. <br> |
| Dígito da conta <br> | Alfa (2) <br> | Opcional <br> | Dígito verificador da conta.<br> |

  
  

| 7.2.1.3. Transferência Bancária / Pix (obrigatório caso instrumento de pagamento transferência bancária/Pix)<br> |
| --- |
| Tipo de chave PIX <br> | Alfa (3 ou 4) <br> | Opcional <br> | Tipos de chave PIX, podendo ser:CPF, CNPJ, Celular, E-mail ou Chave aleatória<br> |
| Chave PIX <br> | Alfa (50) <br> | Opcional <br> | Valor da chave PIX escolhida em "Tipo de chave PIX".<br> |
| 7.2.1.4. Pix Copia e Cola (obrigatório caso instrumento de pagamento transferência bancária/Pix Copia e  Cola)<br> |
| PIX Copia e Cola <br> | Alfa (32) <br> | Opcional <br> | Chave de pagamento de uso único, devendo incluir em seu conteúdo informacional o número da Duplicata  Escritural.<br> |

  
  
4) Personas  
• Sacador (ex: Fábrica de Farinha) – Preenche os campos da Duplicata  Escritural e comanda a emissão. 
• Escrituradora SPC Grafeno - Executa a ação no sistema de Escrituração SPC  Grafeno. 
• Registradora SPC Grafeno – Registra a Duplicata no sistema de Registro SPC  Grafeno. 

5) Critérios de Aceite (DoD) 
• Funcionais: 

o Validação de Sacador (ativo, sem restrições). 
o Campos obrigatórios preenchidos. 
o Tela de resumo com revisão do Sacador, quando preenchimento  manual. 
o Geração de IUD e vinculação a UD. 
o Status correto da Duplicata (LIVR/BLOQ/Pendente). 
o Tratamento automático do Sacado (cadastro/atualização na base de  Cadastro de Sacado SPC Grafeno e Base de Controle da PLAT),  
respeitando os SLAs previstos. 
o Unicidade da Duplicata garantida. 
o Registro de histórico com timestamps e hashes. 
o Arquivo CSV é o único formato aceito. 
o Processamento do arquivo CSV disponível para consulta. 
o O sistema deve validar se o arquivo CSV contém dados de ao menos  Duplicata para que possa ser realizado processamento.
o Quando upload de arquivo CSV, os campos obrigatórios das  Duplicatas devem estar preenchidos e caso não estejam a Duplicata  deve constar com status “Pendente” no Sistema para atualização  manual do Sacador. 
o Quando upload de arquivo CSV, o Sistema deve aplicar as mesmas  validações da emissão individual (item 2.1). 
o Quando upload de arquivo CSV, erros/inconsistências devem ser  detalhados por linha/registro do CSV, onde o usuário deve poder  baixar um log de erros após o processamento. 
o A estrutura dos dados deve seguir o dicionário de dados da PLAT (Catálogo). 

6) Casos de Testes Básicos

| Cenário <br> | Informação de Entrada <br> | Resultado Esperado<br> |
| --- | --- | --- |
| Preenchimento válido – Todos os campos  <br>obrigatórios corretos<br> | Sacador preenche os dados da  Duplicata<br> | Sistema exibe tela resumo com  dados preenchidos + dados  <br>complementares (ex.: data de  emissão, endereço do Sacador).<br> |
| Campos obrigatórios  faltantes – Sacador não  preenche "Data de  <br>Vencimento da  <br>Duplicata"<br> | Campos obrigatórios  <br>incompletos (ex.: data de  vencimento da Duplicata em  branco)<br> | Sistema não avança para a tela  resumo, exibe  <br>mensagem: "Preencha todos os  campos obrigatórios." e Duplicata  é salva com status “Pendente”,<br> |
| Sacador com status  <br>'Restrito'<br> | Sacador logado tem status  "Restrito" no SPC Grafeno<br> | Sistema bloqueia emissão, exibe  mensagem: "Sacador restrito.  Emissão não permitida."<br> |
| Sacador inativo na base  SPC Grafeno<br> | CNPJ/CPF do Sacador existe  na base SPC Grafeno mas  está "Inativo"<br> | Sistema permite emissão e atualiza  status do Sacador para 'Ativo' na  Base SPC Grafeno e na Base de  Controle da PLAT (via  <br>mensagem ctrl.005).<br> |
| Cadastro de Sacado  inexistente na base SPC  Grafeno<br> | Sacador informa dados de um  Sacado com CNPJ/CPF que  não consta na base SPC  <br>Grafeno<br> | 1. Sistema deve incluir novo  registro na base "Cadastro de  Sacado" do SPC Grafeno <br>2. Enviar mensagem ctrl.007 para  PLAT com situação "Duplicatas  não liquidadas" <br>3. Registrar ação no histórico da  Duplicata<br> |
| Sacado existente com  situação 'Duplicatas  liquidadas'<br> | Sacador informa CNPJ/CPF  de Sacado que existe na base  SPC Grafeno com situação  "Duplicatas liquidadas"<br> | 1. Sistema deve atualizar situação  para "Duplicatas não liquidadas"  na base SPC Grafeno <br>2. Enviar mensagem ctrl.011 para  PLAT <br>3. Registrar ação no histórico da  Duplicata<br> |
| Sacado existente com  situação 'Não há  <br>Duplicatas'<br> | Sacador informa CNPJ/CPF  de Sacado que existe na base  SPC Grafeno com situação <br> | 1. Sistema deve atualizar situação  para "Duplicatas não liquidadas"  na base SPC Grafeno<br> |
|   <br> | "Não há Duplicatas para  Sacado"<br> | 2. Enviar mensagem ctrl.011 para  PLAT <br>3. Registrar ação no histórico da  Duplicata<br> |
| --- | --- | --- |
| Sacado existente com  situação 'Duplicatas  não liquidadas'<br> | Sacador informa CNPJ/CPF  de Sacado que já consta na  base SPC Grafeno com  <br>situação "Duplicatas não  liquidadas"<br> | 1. Sistema mantém situação  existente <br>2. Não envia mensagem para  PLAT <br>3. Registra consulta no histórico  da Duplicata<br> |
| Sacado novo (não  <br>cadastrado)<br> | CNPJ/CPF do Sacado não  existe no SPC Grafeno<br> | Sistema cadastra Sacado  <br>automaticamente na base SPC  Grafeno e na PLAT (via  <br>mensagem ctrl.007).<br> |
| Duplicata duplicada <br> | Mesmo Sacador + Sacado +  Número + Valor + Data de  vencimento já existente<br> | Sistema rejeita emissão, exibe  mensagem: "Duplicata já  <br>existente."<br> |
| Avalista = Sacador <br> | Tipo de assinatura marcado  como "Tácita" (Avalista é o  próprio Sacador)<br> | Sistema permite emissão  <br>imediata após validação.<br> |
| Avalista ≠ Sacador <br> | Avalista diferente do Sacador  (requer assinatura conforme  padrão definido pelo time  técnico)<br> | Sistema marca Duplicata como  'Pendente' até assinatura do  <br>Avalista.<br> |
| Dados do Sacado  <br>complementados pelo  sistema<br> | Sacador não preenche  <br>endereço do Sacado (já existe  na base SPC Grafeno)<br> | Sistema completa  <br>automaticamente os dados do  Sacado na tela resumo.<br> |
| Registro no Sistema de  Registro SPC Grafeno<br> | Duplicata emitida com  <br>sucesso<br> | Sistema envia dados para registro  no SPC Grafeno e gera  <br>log: "[dd/mm/aaaa - hh:mm]  Duplicata Registrada com  <br>sucesso."<br> |
| Documento Fiscal  <br>inválido, quando  <br>modelo 55 (NFe)<br> | Chave de acesso informada é  inválida<br> | Sistema rejeita emissão, exibe  mensagem de erro específica  ("Chave de acesso está  <br>inválida.").<br> |
| Consulta após emissão <br> | Sacador busca Duplicata  emitida na tela de consulta<br> | Sistema exibe Duplicata com  status, IUD, UD e histórico de  ações.<br> |
| Status da Duplicata  (Livre vs.  <br>Comprometida)<br> | Duplicata associada a  <br>contrato de extensão  <br>automática<br> | Sistema define status  <br>como "Comprometida (BLOQ)" e  notifica Agente Financiador (via  mensagem ntfc.001).<br> |
| Notificação ao Sacado <br> | Duplicata emitida com  <br>sucesso<br> | Sistema envia notificação ao  Sacado (e-mail cadastrado no SPC  Grafeno).<br> |
| Upload válido – <br>Arquivo CSV com  <br>dados de duplicatas  corretas<br> | Arquivo .CSV com registros  válidos (campos obrigatórios  preenchidos, formatos  <br>corretos)<br> | Sistema processa o arquivo, exibe  status "Processado", com 5  <br>emitidas e 0 pendentes.<br> |
| Campo obrigatório  <br>faltante – Arquivo sem  "Número da Fatura"<br> | Arquivo .CSV com uma linha  sem o campo "Número da  Fatura"<br> | Sistema identifica a linha  <br>específica, exibe  <br>status "Processado”, com 1 <br> |

  
  

|   <br> |   <br> | pendente (motivo: "Campo  <br>obrigatório faltante").<br> |
| --- | --- | --- |
| Arquivo vazio – CSV  sem registros <br> | Arquivo .CSV vazio (0 KB)<br> | Sistema rejeita o upload, exibe  mensagem: "Arquivo vazio. Insira  um CSV válido."<br> |
| Tipo de arquivo  <br>inválido – Upload de  PDF<br> | Arquivo em  <br>formato .PDF (não CSV)<br> | Sistema bloqueia o upload, exibe  mensagem: "Formato inválido.  Apenas .CSV é aceito."<br> |
| Arquivo CSV com  <br>tamanho acima do  <br>limite<br> | Arquivo .CSV com tamanho  acima do limite permitido  pelo Sistema<br> | Sistema rejeita, exibe  <br>status "Erro", (motivo: "Tamanho excede limite permitido do  <br>Sistema").<br> |
| Processamento  <br>parcial – 3 válidas e 2  inválidas<br> | Arquivo com 3 Duplicatas válidas e 2 inválidos<br> | Sistema processa 3 emitidas e 2  pendentes, com detalhes dos erros  por linha.<br> |
| CSV corrompido – <br>Arquivo com estrutura  ilegível<br> | Arquivo .CSV com caracteres  ilegíveis ou delimitadores  inconsistentes<br> | Sistema aborta o processamento,  exibe status "Erro" e  <br>mensagem: "Arquivo corrompido.  Verifique o formato."<br> |