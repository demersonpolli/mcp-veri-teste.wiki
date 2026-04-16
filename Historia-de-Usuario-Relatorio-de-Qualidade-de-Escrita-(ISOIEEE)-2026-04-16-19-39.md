# Relatório de Qualidade de Escrita (ISO/IEEE)

**Documento:** GitHub  | **Owner**: `demersonpolli`  | **Repo**: `mcp-veri-teste`  | **Arquivo/Página**: `História-de-Usuário`
**Data da análise:** 4/16/2026, 7:39:53 PM

## Resumo Estatístico
- **Total de violações detectadas:** 41
- **Característica 2:** 18 violações
- **Característica 3:** 3 violações
- **Característica 4:** 1 violações
- **Característica 5:** 8 violações
- **Característica 6:** 2 violações
- **Característica 7:** 3 violações
- **Característica 8:** 4 violações
- **Característica 9:** 2 violações

---

## Detalhes das Violações

### 1. [2] Out of compliance
> **Texto original:** "Para formalizar uma transação mercantil, cujo pagamento é definido “a prazo” com uma fatura relativa à venda efetiva de bens e/ou prestação de serviços."

**Problema:** Uso de termo vago 'e/ou', que pode gerar ambiguidade sobre a abrangência da prestação de serviços e venda de bens.

### 2. [2] Out of compliance
> **Texto original:** "Os mesmos Efeitos de Negociação deverão ser aplicados à Duplicata recém-emitida."

**Problema:** 'Os mesmos Efeitos de Negociação' é vago, pois não especifica exatamente quais efeitos devem ser aplicados.

### 3. [2] Out of compliance
> **Texto original:** "O Sistema de Registro SPC Grafeno deve enviar notificação para o Agente Financiador caso esteja na borda SPC Grafeno ou via PLAT (mensagem ntfc.001) para o Sistema de Registro do titular ou beneficiário da Duplicata (conforme definições da história Notificar Registradora do Titular ou Beneficiário da DE)."

**Problema:** Uso de 'caso esteja na borda SPC Grafeno' é vago e não define claramente a condição para envio da notificação.

### 4. [2] Out of compliance
> **Texto original:** "Os dados do Sacado, quando não informados pelo Sacador na emissão, podem ser obtidos pelo Sistema de Escrituração na base de “Cadastro de Sacado”, quando existentes;"

**Problema:** Uso de 'podem ser obtidos' e 'quando existentes' é vago e não define claramente o comportamento do sistema.

### 5. [2] Out of compliance
> **Texto original:** "Podendo ser atualizados, quando um dado novo e diferente for informado."

**Problema:** Uso de 'podendo ser atualizados' é vago e não define claramente quando e como a atualização deve ocorrer.

### 6. [2] Out of compliance
> **Texto original:** "A Duplicata, após emitida/escriturada, não deve ter os dados do Sacado alterado, caso estes dados sejam posteriormente atualizados na base de “Cadastro de Sacado”."

**Problema:** Uso de 'caso estes dados sejam posteriormente atualizados' é vago e pode gerar interpretações diferentes sobre o momento e condição de atualização.

### 7. [2] Out of compliance
> **Texto original:** "O sistema deve disponibilizar mecanismo para assinatura eletrônica (a ser definido pelo time de desenvolvimento) do Avalista."

**Problema:** 'A ser definido pelo time de desenvolvimento' é vago e não especifica o mecanismo, tornando o requisito não verificável.

### 8. [2] Out of compliance
> **Texto original:** "O Sistema deve suportar upload de arquivo conforme tamanho definido pelo time técnico."

**Problema:** 'Tamanho definido pelo time técnico' é vago, pois não especifica o limite de tamanho, tornando o requisito não verificável.

### 9. [2] Out of compliance
> **Texto original:** "Complementar com 0 à esquerda. Utilizar tabela BCB para seleção pelo usuário (incluir referência no anexo)."

**Problema:** 'Incluir referência no anexo' é vago, pois não há anexo especificado no documento.

### 10. [2] Out of compliance
> **Texto original:** "Descrição | Alfa (255) | Opcional | Cláusulas contratuais e outras informações importantes da operação."

**Problema:** 'Outras informações importantes' é subjetivo e vago, não sendo possível verificar objetivamente o que deve ser incluído.

### 11. [2] Out of compliance
> **Texto original:** "Outros Encargos | Alfa (255) | Opcional | Demais comissões e encargos"

**Problema:** 'Demais comissões e encargos' é vago e não especifica claramente quais encargos devem ser informados.

### 12. [2] Out of compliance
> **Texto original:** "Tipo de boleto | Alfa (2) | Opcional | Boleto simples ou boleto dinâmico"

**Problema:** 'Boleto simples ou boleto dinâmico' não define critérios objetivos para diferenciar os tipos, podendo gerar interpretações diferentes.

### 13. [2] Out of compliance
> **Texto original:** "PIX Copia e Cola | Alfa (32) | Opcional | Chave de pagamento de uso único, devendo incluir em seu conteúdo informacional o número da Duplicata Escritural."

**Problema:** 'Chave de pagamento de uso único' é vago, pois não define claramente o critério de unicidade ou validade.

### 14. [2] Out of compliance
> **Texto original:** "Descrição das Funcionalidades / Regras de Negócio"

**Problema:** Título genérico e vago, não define claramente o escopo das funcionalidades.

### 15. [2] Out of compliance
> **Texto original:** "Restrições/Situações Especiais:"

**Problema:** Título vago, não especifica claramente quais restrições ou situações especiais são abordadas.

### 16. [2] Out of compliance
> **Texto original:** "A estrutura dos dados deve seguir o dicionário de dados da PLAT (Catálogo)."

**Problema:** 'Deve seguir o dicionário de dados da PLAT (Catálogo)' é vago sem referência clara ao documento ou versão.

### 17. [2] Out of compliance
> **Texto original:** "O processamento do arquivo deve ser assíncrono e seu progresso apresentado em tela para acompanhamento do Sacador."

**Problema:** 'Deve ser assíncrono' é vago sem especificar requisitos de desempenho ou tempo de resposta.

### 18. [2] Out of compliance
> **Texto original:** "Todas as ações (upload, erros, emissões) devem ser logadas pelo Sistema."

**Problema:** 'Devem ser logadas' é vago, pois não especifica o nível de detalhamento ou formato do log.

### 19. [3] Out of compliance
> **Texto original:** "Complementar com 0 à esquerda. Utilizar tabela BCB para seleção pelo usuário (incluir referência no anexo)."

**Problema:** Falta de referência ao anexo e à tabela BCB impede o entendimento completo sem informações externas.

### 20. [3] Out of compliance
> **Texto original:** "A estrutura dos dados deve seguir o dicionário de dados da PLAT (Catálogo)."

**Problema:** Não há referência ao dicionário de dados da PLAT, tornando o requisito incompleto sem acesso externo.

### 21. [3] Out of compliance
> **Texto original:** "O Sistema deve suportar upload de arquivo conforme tamanho definido pelo time técnico."

**Problema:** Não especifica o tamanho máximo permitido, tornando o requisito incompleto.

### 22. [4] Out of compliance
> **Texto original:** "1) Descrição"

**Problema:** Não há uma introdução clara que defina contexto, escopo e justificativa do documento.

### 23. [5] Out of compliance
> **Texto original:** "O Sistema de Escrituração deve apresentar tela resumo com todos os dados para visualização e validação do Sacador."

**Problema:** Uso de voz passiva ('deve ser incluídas as informações'), preferir voz ativa para clareza.

### 24. [5] Out of compliance
> **Texto original:** "O sistema de Escrituração deve manter no histórico da Duplicata a data, hora (timestamp) que identifique a escrituração (momento da emissão) como evidência do processo, e permitir a sua consulta."

**Problema:** Uso de 'deve manter' em vez de 'shall', não seguindo a linguagem padrão para requisitos obrigatórios.

### 25. [5] Out of compliance
> **Texto original:** "No mesmo dia em que a Duplicata foi emitida/escriturada o sistema de Escrituração deve enviar para registro no Sistema de Registro SPC Grafeno, e manter no histórico da Duplicata a data, hora (timestamp) que identifique o registro (momento do registro) como evidência do processo e permitir a sua consulta."

**Problema:** Uso de 'deve enviar' e 'deve manter' em vez de 'shall', não seguindo a linguagem padrão para requisitos obrigatórios.

### 26. [5] Out of compliance
> **Texto original:** "O Sistema de Escrituração deve notificar o Sacado sobre a emissão da Duplicata dentro do SLA previsto de até 5 minutos (conforme definições da história SO-025-Notificação ao Sacado)."

**Problema:** Uso de 'deve notificar' em vez de 'shall', não seguindo a linguagem padrão para requisitos obrigatórios.

### 27. [5] Out of compliance
> **Texto original:** "O Sistema de Escrituração deve apresentar tela (ver protótipo Jornada Sacador, menu “Gestão de Remessas”) para visualização do processamento do arquivo .CSV, contendo:"

**Problema:** Uso de 'deve apresentar' em vez de 'shall', não seguindo a linguagem padrão para requisitos obrigatórios.

### 28. [5] Out of compliance
> **Texto original:** "O Sistema deve suportar upload de arquivo conforme tamanho definido pelo time técnico."

**Problema:** Uso de 'deve suportar' em vez de 'shall', não seguindo a linguagem padrão para requisitos obrigatórios.

### 29. [5] Out of compliance
> **Texto original:** "O processamento do arquivo deve ser assíncrono e seu progresso apresentado em tela para acompanhamento do Sacador."

**Problema:** Uso de 'deve ser assíncrono' em vez de 'shall', não seguindo a linguagem padrão para requisitos obrigatórios.

### 30. [5] Out of compliance
> **Texto original:** "Todas as ações (upload, erros, emissões) devem ser logadas pelo Sistema."

**Problema:** Uso de 'devem ser logadas' em vez de 'shall', não seguindo a linguagem padrão para requisitos obrigatórios.

### 31. [6] Out of compliance
> **Texto original:** "O sistema deve disponibilizar mecanismo para assinatura eletrônica (a ser definido pelo time de desenvolvimento) do Avalista."

**Problema:** Define um mecanismo a ser definido pelo time de desenvolvimento, impondo um possível direcionamento de design.

### 32. [6] Out of compliance
> **Texto original:** "O processamento do arquivo deve ser assíncrono e seu progresso apresentado em tela para acompanhamento do Sacador."

**Problema:** Define o processamento como assíncrono e apresentação em tela, detalhando o COMO em vez do O QUE.

### 33. [7] Out of compliance
> **Texto original:** "O processamento do arquivo deve ser assíncrono e seu progresso apresentado em tela para acompanhamento do Sacador."

**Problema:** Não define métricas quantitativas para desempenho do processamento assíncrono.

### 34. [7] Out of compliance
> **Texto original:** "O Sistema de Escrituração deve notificar o Sacado sobre a emissão da Duplicata dentro do SLA previsto de até 5 minutos (conforme definições da história SO-025-Notificação ao Sacado)."

**Problema:** Falta definição quantitativa clara do SLA, pois depende de referência externa.

### 35. [7] Out of compliance
> **Texto original:** "SLA: A inclusão do vínculo com o Sacado na Base de Controle da PLAT deve ser realizada em até 10 minutos da emissão da primeira Duplicata contra o Sacado."

**Problema:** Falta definição de como o tempo será medido e verificado, tornando o requisito não completamente mensurável.

### 36. [8] Out of compliance
> **Texto original:** "Descrição | Alfa (255) | Opcional | Cláusulas contratuais e outras informações importantes da operação."

**Problema:** 'Outras informações importantes' não é testável, pois não há critério objetivo para verificação.

### 37. [8] Out of compliance
> **Texto original:** "Outros Encargos | Alfa (255) | Opcional | Demais comissões e encargos"

**Problema:** 'Demais comissões e encargos' não é testável, pois não há critério objetivo para verificação.

### 38. [8] Out of compliance
> **Texto original:** "O sistema deve disponibilizar mecanismo para assinatura eletrônica (a ser definido pelo time de desenvolvimento) do Avalista."

**Problema:** Não é testável pois o mecanismo não está definido.

### 39. [8] Out of compliance
> **Texto original:** "O Sistema deve suportar upload de arquivo conforme tamanho definido pelo time técnico."

**Problema:** Não é testável pois o tamanho não está definido.

### 40. [9] Out of compliance
> **Texto original:** "No mesmo dia em que a Duplicata foi emitida/escriturada o sistema de Escrituração deve enviar para registro no Sistema de Registro SPC Grafeno, e manter no histórico da Duplicata a data, hora (timestamp) que identifique o registro (momento do registro) como evidência do processo e permitir a sua consulta."

**Problema:** O requisito trata de duas funcionalidades distintas: envio para registro e manutenção de histórico, violando a singularidade.

### 41. [9] Out of compliance
> **Texto original:** "O Sistema de Escrituração deve apresentar tela (ver protótipo Jornada Sacador, menu “Gestão de Remessas”) para visualização do processamento do arquivo .CSV, contendo: Data/hora do Upload; Usuário responsável pelo Upload; Quantidade de Duplicatas (Total); Quantidade de Duplicatas (Emitidas); Quantidade de Duplicatas (Pendentes); Status do processamento do arquivo (a iniciar, em andamento, processado e erro); Motivos de Falhas (quando houver erro no processamento de alguma Duplicata);"

**Problema:** O requisito agrupa múltiplas funcionalidades (apresentação de tela, exibição de vários campos), violando a característica de singularidade.

