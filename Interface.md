Componente de Negócio|Componente de Mensagem|Campo da Mensagem|TAG|Tipo|Descrição
---|---|---|---|---|---
Abrangência do Contrato|Efeito de extensão de Contrato||ContractExtensionEffect <CtrctXtnsnFct>|Componente|Grupo de informações da extensão automática de Efeitos do Contrato. 
Abrangência do Contrato|Recebíveis do Sacador||DrawerContractReceivables <DrwrCtrctRcvbls>|Componente|Grupo de informações sobre os Recebíveis do Sacador alcançados pelo Contrato.
Agenda de Duplicatas|Efeito de extensão aplicado|Identificação da operação|OperationIdentification <OprId>|IdentifierSet|Código de identificação da operação para o Contrato de Negociação de Recebíveis, atribuído pela Signatária detentora do controle do Contrato.
Agenda de Duplicatas|Efeito de extensão aplicado|Identificação do Sistema de Registro ou Depósito Centralizado|RegistrySystemIdentification <RegySysId>|Text|Identificação do Sistema de Registro ou Depósito Centralizado detentor do controle do Contrato com efeitos de extensão.
Agenda de Duplicatas|Efeito de extensão aplicado||AppliedContractExtensionEffect <ApldCtrctXtnsnFct>|Componente|Grupo de informações sobre Contratos com Efeitos de Extensão da Carteira de Ativos.
Agenda de Duplicatas|Sacado|Inscrição Estadual do Sacador|StateTaxIdentification <StatTaxId>|Text|Número de registro da empresa atribuido pela Secretaria da Fazenda do Estado (SEFAZ) em que a empresa está estabelecida.
Agenda de Duplicatas|Sacado|Nome ou razão social do Sacado|DraweeLegalName <DrweeLglNm>|Text|Nome completo ou Razão Social do Sacador.
Agenda de Duplicatas|Sacado||Drawee <Drwee>|Componente|Grupo de informações do Sacado da Agenda de Duplicatas.
Agenda de Duplicatas|Unidade de Duplicatas|Data de vencimento|MaturityDate <MtrtyDt>|Date|Data de vencimento da Unidade de Duplicatas.
Agenda de Duplicatas|Unidade de Duplicatas||TradeReceivable <TradRcvbl>|Componente|Grupo de informações da Unidade de Duplicatas.
Agente Financiador|Identificação do Agente Financiador|CNPJ do Agente Financiador|OrganisationIdentification <OrgId>|IdentifierSet|Número do CNPJ (Cadastro Nacional de Pessoa Jurídica) do Agente Financiador conforme cadastrado pela Receita Federal.
Agente Financiador|Identificação do Agente Financiador|CPF do Agente Financiador|PrivateIdentification <PrvtId>|IdentifierSet|Número do CPF (Cadastro Nacional de Pessoa Física) do Agente Financiador conforme cadastrado pela Receita Federal.
Agente Financiador|Identificação do Agente Financiador||FinancingAgentIdentification <FincgAgtId>|Componente|Identificação do Agente Financiador.
Ato Cambial|Ato Cambial|Data da operação|OperationDate <OprDt>|Date|Data da operação.
Ato Cambial|Ato Cambial|Data de encerramento|TerminationDate <TermntnDt>|Date|Data de encerramento do Ato Cambial.
Ato Cambial|Ato Cambial|Identificação da operação|OperationIdentification <OprId>|IdentifierSet|Código de identificação da operação para o Ato Cambial, atribuído pela Signatária detentora do controle do Ato Cambial.
Ato Cambial|Ato Cambial|Identificação do Sistema de Registro ou Depósito Centralizado|RegistrySystemIdentification <RegySysId>|IdentifierSet|Identificação do Sistema de Registro ou Depósito Centralizado detentor do controle do Ato Cambial.
Ato Cambial|Ato Cambial|Tipo de Ato Cambial|CertificateNegotiationType <CertNgtnTp>|CodeSet|Informa o tipo de Ato Cambial.
Ato Cambial|Características do Ato Cambial||CertificateNegotiationAttributes <CertNgtnAttrbts>|Componente|Grupo de informações sobre as características do Ato Cambial.
Ato Cambial|Características do Ato Cambial|Data final de vigência|EndDate <EndDt>|Date|Data final da vigência do Ato Cambial. A data final da vigência do Ato Cambial deve ser maior que a data inicial da vigência do Ato Cambial informada.
Ato Cambial|Características do Ato Cambial|Data inicial de vigência|StartDate <StartDt>|Date|Data inicial da vigência do Ato Cambial.
Ato Cambial|Características do Ato Cambial|Identificação do Ato Cambial|CertificateNegotiationReference <CertNgtnRef>|Text|Código de identificação do Ato Cambial, atribuído pelo Agente Financiador.
Ato Cambial|Características do Ato Cambial|Identificador Padronizado de Operação de Crédito (IPOC)|CreditOperationIdentifier <CdtOprIdr>|Text|Identificação Padronizada da Operação de Crédito (IPOC), utilizado para remessa de informações ao Sistema de Informações de Créditos (SCR) do Banco Central. 
Ato Cambial|Características do Ato Cambial|Valor total da garantia|GuaranteedAmount <GrntedAmt>|Amount|Valor total da garantia do Ato Cambial, se houver.
Ato Cambial|Características do Ato Cambial|Valor total do Ato Cambial|TotalAmount <TtlAmt>|Amount|Valor total do Ato Cambial.
Ato Cambial|Controle dos Recebíveis do Ato Cambial||AssetRegistryAndBookkeepingSystem <AsstRegyAndBookkpgSys>|Componente|Grupo de informações dos Sistemas de Registro ou Depósito Centralizado e de Escrituração dos ativos do Ato Cambial.
Ato Cambial|Controle dos Recebíveis do Ato Cambial|Identificação do Sistema de Escrituração|BookkeepingSystemIdentification <BookkpgSysId>|IdentifierSet|Identificação do Sistema de Escrituração detentor do controle das Duplicatas.
Ato Cambial|Controle dos Recebíveis do Ato Cambial|Identificação do Sistema de Registro ou Depósito Centralizado|RegistrySystemIdentification <RegySysId>|IdentifierSet|Identificação do Sistema de Registro ou Depósito Centralizado detentor do controle das Duplicatas.
Ato Cambial|Identificação da Duplicata||TradeReceivableCertificateIdentification <TradRcvblCertId>|Componente|Grupo de informações da Duplicata Escritural.
Ato Cambial|Identificação da Duplicata|Identificador Único da Duplicata|UniqueIdentification <UnqId>|IdentifierSet|Identificador Único da Duplicata Escritural, atribuído pela Signatária responsável pela escrituração da Duplicata.
Ato Cambial|Identificação do Agente Financiador||FinancingAgentIdentification <FincgAgtId>|Componente|Identificação do Agente Financiador.
Ato Cambial|Informações para Liquidação||SettlementInformation <SttlmInf>|Componente|Grupo de informações para liquidação das obrigações do Ato Cambial.
Ato Cambial|Partes do Ato Cambial||CertificateNegotiationParties <CertNgtnPties>|Componente|Grupo de informações das partes do Ato Cambial.
Atos Cambiais|Aval||Aval <Aval>|Componente|Grupo de informações sobre o Aval. Obrigatório quando o campo "Tipo de Ato Cambial" for "Aval".
Atos Cambiais|Aval|Avalista|Guarantor <Guarntr>|Componente|Grupo de informações do Avalista.
Atos Cambiais|Aval|Avalizado|AvalBackedParty <AvalBckdPty>|CodeSet|Informa o Avalizado.
Atos Cambiais|Aval|Identificação do Sistema de Registro ou Depósito Centralizado|RegistrySystemIdentification <RegySysId>|IdentifierSet|Identificação do sistema de registro ou depósito central detentor do controle do Ato Cambial.
Atos Cambiais|Aval|Tipo de Aval|AvalType <AvalTp>|CodeSet|Informa o tipo de Aval.
Atos Cambiais|Aval|Valor do Aval|AvalAmount <AvalAmt>|Amount|Valor do Aval.
Atos Cambiais|Endosso||Endorsement <Ndrsmnt>|Componente|Grupo de informações sobre o Endosso. Obrigatório quando o campo "Tipo de Ato Cambial" for "Endosso".
Atos Cambiais|Endosso|Identificação do Sistema de Registro ou Depósito Centralizado|RegistrySystemIdentification <RegySysId>|IdentifierSet|Identificação do sistema de registro ou depósito central detentor do controle do Contrato.
Atos Cambiais|Endosso|Tipo de Endosso|EndorsementType <NdrsmntTp>|CodeSet|Informa o tipo de Endosso
Atos Cambiais|Endosso-Mandato||Mandate <Mndt>|Componente|Grupo de informações sobre o Endosso-Mandato. Obrigatório quando o campo "Tipo de Ato Cambial" for "Endosso-Mandato".
Atos Cambiais|Endosso-Mandato|Identificação do Sistema de Registro ou Depósito Centralizado|RegistrySystemIdentification <RegySysId>|IdentifierSet|Identificação do sistema de registro ou depósito central detentor do controle do Ato Cambial.
Atos Cambiais|Endosso-Mandato|Tipo de Mandato|MandateType <MndtTp>|CodeSet|Informa o tipo de Mandato.
Atos Cambiais|Endosso-substabelecimento||MandateSubdelegation <MndtSbdlgtn>|Componente|Grupo de informações sobre o Endosso-substabelecimento. Obrigatório quando o campo "Tipo de Ato Cambial" for "Endosso-substabelecimento".
Atos Cambiais|Endosso-substabelecimento|Identificação do Sistema de Registro ou Depósito Centralizado|RegistrySystemIdentification <RegySysId>|IdentifierSet|Identificação do sistema de registro ou depósito central detentor do controle do Ato Cambial.
Atualizações realizadas|Atualização de valor||FaceAmountUpdate <FaceAmtUpd>|Componente|Grupo de informações de atualização do valor da Duplicata Escritural.
Atualizações realizadas|Atualização de valor|Data da última atualização|LastUpdateDate <LastUpdDt>|Date|Data da última atualização do valor da Duplicata Escritural.
Atualizações realizadas|Atualização de valor|Valor da Duplicata atualizado|FaceAmount <FaceAmt>|Amount|Valor atualizado da Duplicata Escritural.
Atualizações realizadas|Atualização de Vencimento||MaturityUpdate <MtrtyUpd>|Componente|Grupo de informações de atualização da data de vencimento da Duplicata Escritural.
Atualizações realizadas|Atualização de Vencimento|Data da última atualização|LastUpdateDate <LastUpdDt>|Date|Data da última atualização do vencimento da Duplicata Escritural.
Atualizações realizadas|Atualização de Vencimento|Data de vencimento atualizada|MaturityDate <MtrtyDt>|Date|Data de vencimento da Duplicata Escritural atualizada.
Atualizações realizadas|Informações de Protesto||ProtestInformation <PrtstInf>|Componente|Grupo de informações sobre protesto.
Aval|Avalista|Assinatura do Avalista|GuarantorSignature <GuarntrSgntr>|Text|Assinatura complementar do Avalista.
Aval|Avalista|E-mail do Avalista|GuarantorEmail <GuarntrEmail>|Text|Endereço de e-mail do Avalista.
Aval|Avalista|Nome ou razão social do Avalista|GuarantorLegalName <GuarntrLglNm>|Text|Nome completo ou Razão Social do Avalista.
Aval|Características do Ato Cambial|Data da operação|OperationDate <OprDt>|Date|Data da operação.
Aval|Características do Ato Cambial|Data final de vigência|EndDate <EndDt>|Date|Data final da vigência do Ato Cambial. A data final da vigência do Ato Cambial deve ser maior que a data inicial da vigência do Ato Cambial informada.
Aval|Características do Ato Cambial|Data inicial de vigência|StartDate <StartDt>|Date|Data inicial da vigência do Ato Cambial.
Aval|Características do Ato Cambial|Identificação da operação|OperationIdentification <OprId>|IdentifierSet|Código de identificação da operação para o Ato Cambial, atribuído pela Signatária detentora do controle do Ato Cambial.
Aval|Características do Ato Cambial|Identificação do Ato Cambial|CertificateNegotiationReference <CertNgtnRef>|Text|Código de identificação do Ato Cambial, atribuído pelo Agente Financiador.
Aval|Características do Ato Cambial|Identificador Padronizado de Operação de Crédito (IPOC)|CreditOperationIdentifier <CdtOprIdr>|Text|Identificação Padronizada da Operação de Crédito (IPOC), utilizado para remessa de informações ao Sistema de Informações de Créditos (SCR) do Banco Central.
Aval|Características do Ato Cambial|Valor total da garantia|GuaranteedAmount <GrntedAmt>|Amount|Valor total da garantia do Ato Cambial, se houver.
Aval|Características do Ato Cambial|Valor total do Ato Cambial|TotalAmount <TtlAmt>|Amount|Valor total do Ato Cambial.
Aval|Características do Ato Cambial||CertificateNegotiationAttributes <CertNgtnAttrbts>|Componente|Grupo de informações sobre as características do Ato Cambial.
Aval|Cônjuge do Avalista|Nome do cônjuge do Avalista|GuarantorSpouseName <GuarntrSpsNm>|Text|Nome completo do cônjuge do Avalista.
Aval|Cônjuge do Avalista||GuarantorSpouse <GuarntrSps>|Componente|Grupo de informações do cônjuge do Avalista. Obrigatório quando o campo "Tipo de Aval" for "Aval anuência do cônjuge".
Aval|Cônjuge do Avalista||GuarantorSpouse <GuarntrSps>|Componente|Grupo de informações do cônjuge do Avalista. Obrigatório quando o campo "Tipo de Aval" for "Aval anuência do cônjuge".
Avalista|Identificação do Avalista|CNPJ do Avalista|OrganisationIdentification <OrgId>|IdentifierSet|Número do CNPJ (Cadastro Nacional de Pessoa Jurídica) do Avalista conforme cadastrado pela Receita Federal.
Avalista|Identificação do Avalista|CPF do Avalista|PrivateIdentification <PrvtId>|IdentifierSet|Número do CPF (Cadastro Nacional de Pessoa Física) do Avalista conforme cadastrado pela Receita Federal.
Avalista|Identificação do Avalista||GuarantorIdentification <GuarntrId>|Componente|Identificação do Avalista da Duplicata Escritural.
Base de Controle|Sacado||Drawee <Drwee>|Componente|Grupo de informações para informações de Sacado na Base de Controle.
Base de Controle|Sacado|Identificação do Sistema de Escrituração|BookkeepingSystemIdentification <BookkpgSysId>|IdentifierSet|Identificação do sistema de escrituração das Duplicatas Escriturais emitidas contra o Sacado.
Base de Controle|Sacado|Situação do Sacado|DraweeStatus <DrweeSts>|CodeSet|Informa a situação do Sacado na Base de Controle.
Base de Controle|Sacador||Drawer <Drwr>|Componente|Grupo de informações para informações de Sacador na Base de Controle.
Base de Controle|Sacador|Identificação do Sistema de Escrituração|BookkeepingSystemIdentification <BookkpgSysId>|IdentifierSet|Identificação do sistema de escrituração do Sacador.
Base de Controle|Sacador|Identificação do Sistema de Registro ou Depósito Centralizado|RegistrySystemIdentification <RegySysId>|IdentifierSet|Identificação do sistema de registro ou depósito central das Duplicatas Escriturais do Sacador.
Base de Controle|Sacador|Situação do Sacador|DrawerStatus <DrwrSts>|CodeSet|Informa a situação do Sacador na Base de Controle.
Base de Controle|Titular||Holder <Hldr>|Componente|Grupo de informações para informações de Titular por negociação na Base de Controle.
Base de Controle|Titular|Identificação do Sistema de Escrituração|BookkeepingSystemIdentification <BookkpgSysId>|IdentifierSet|Identificação do sistema de escrituração das Duplicatas Escriturais do Titular.
Base de Controle|Titular|Identificação do Sistema de Registro ou Depósito Centralizado|RegistrySystemIdentification <RegySysId>|IdentifierSet|Identificação do sistema de registro ou depósito central das Duplicatas Escriturais do Titular.
Base de Controle|Titular|Situação do Titular|HolderStatus <HldrSts>|CodeSet|Informa a situação do Titular na Base de Controle.
Beneficiário|Identificação do Beneficiário|CNPJ do Beneficiário|OrganisationIdentification <OrgId>|IdentifierSet|Número do CNPJ (Cadastro Nacional de Pessoa Jurídica) conforme cadastrado pela Receita Federal.
Beneficiário|Identificação do Beneficiário|CPF do Beneficiário|PrivateIdentification <PrvtId>|IdentifierSet|Número do CPF (Cadastro Nacional de Pessoa Física) do Beneficiário conforme cadastrado pela Receita Federal.
Beneficiário|Identificação do Beneficiário||BeneficiaryIdentification <BnfcryId>|Componente|Grupo de informações para identificação do Beneficiário da Duplicata Escritural.
Características da extensão|Critérios da extensão||ExtensionCriteria <XtnsnCrit>|Componente|Grupo de informações dos critérios para a aplicação da extensão de Efeitos de Contrato em Duplicatas Escriturais.
Características da extensão|Vigência da extensão|Data final de vigência|EndDate <EndDt>|Date|Data final de vigência da extensão de Efeitos de Contrato. Deve ser igual ou menor que a data final de vigência do Contrato. Se não preenchido, será considerada a mesma data final de vigência do Contrato.
Características da extensão|Vigência da extensão|Data inicial de vigência|StartDate <StartDt>|Date|Data inicial de vigência da extensão de Efeitos de Contrato. Deve ser igual ou maior que a data inicial de vigência do Contrato. Se não preenchida, será considerada a mesma data inicial de vigência do Contrato.
Características da extensão|Vigência da extensão||ExtensionValidityPeriod <XtnsnVldtyPrd>|Componente|Período de vigência da extensão de Efeitos de Contrato.
Carteira de Ativos de Sacador|Detalhes da Carteira de Recebíveis||PortfolioDetails <PrtflDtls>|Componente|Grupo de informações sobre os detalhes da Carteira de Recebíveis do Sacador.
Carteira de Ativos de Sacador|Detalhes da Carteira de Recebíveis|Quantidade de Agendas de Duplicatas |SingleDraweePortfolioQuantity <SnglDrweePrtflQty>|Quantity|Quantidade total de Agendas de Duplicatas da Carteira de Ativos.
Carteira de Ativos de Sacador|Detalhes da Carteira de Recebíveis|Quantidade de Duplicatas comprometidas |TradeReceivableCertificateUnavailableQuantity <TradRcvblCertUnavlblQty>|Quantity|Quantidade de Duplicatas comprometidas da Carteira de Recebíveis do Sacador.
Carteira de Ativos de Sacador|Detalhes da Carteira de Recebíveis|Quantidade de Duplicatas Escriturais |TradeReceivableCertificateQuantity <TradRcvblCertQty>|Quantity|Quantidade total de Duplicatas da Carteira de Recebíveis do Sacador.
Carteira de Ativos de Sacador|Detalhes da Carteira de Recebíveis|Quantidade de Duplicatas livres |TradeReceivableCertificateAvailableQuantity <TradRcvblCertAvlblQty>|Quantity|Quantidade de Duplicatas livres da Carteira de Recebíveis do Sacador.
Carteira de Ativos de Sacador|Detalhes da Carteira de Recebíveis|Quantidade de Unidades de Duplicatas |TradeReceivableQuantity <TradRcvblQty>|Quantity|Quantidade total de Unidades de Duplicatas da Carteira de Recebíveis do Sacador.
Carteira de Ativos de Sacador|Detalhes da Carteira de Recebíveis|Quantidade de Unidades de Duplicatas sem Duplicatas|UnperformedTradeReceivableQuantity <UprfrmdTradRcvblQty>|Quantity|Quantidade de Unidades de Duplicatas sem Duplicatas na Carteira de Recebíveis do Sacador.
Carteira de Ativos de Sacador|Detalhes da Carteira de Recebíveis|Valor total das Duplicatas comprometidas |TradeReceivableCertificateUnavailableAmount <TradRcvblCertUnavlblAmt>|Amount|Valor total de Duplicatas comprometidas da Carteira de Recebíveis do Sacador.
Carteira de Ativos de Sacador|Detalhes da Carteira de Recebíveis|Valor total das Duplicatas Escriturais |TradeReceivableCertificateTotalAmount <TradRcvblCertTtlAmt>|Amount|Valor total das Duplicatas da Carteira de Recebíveis do Sacador.
Carteira de Ativos de Sacador|Detalhes da Carteira de Recebíveis|Valor total das Duplicatas livres |TradeReceivableCertificateAvailableAmount <TradRcvblCertAvlblAmt>|Amount|Valor total de Duplicatas livres da Carteira de Recebíveis do Sacador.
Carteira de Ativos de Sacador|Efeito de extensão de Contrato||ContractExtensionEffect <CtrctXtnsnFct>|Componente|Grupo de informações sobre Contratos com Efeitos de Extensão da Carteira de Ativos.
Carteira de Ativos de Sacador|Identificação do Sacador||DrawerIdentification <DrwrId>|Componente|Identificação do Sacador da Carteira de Recebíveis.
Carteira de Ativos de Sacador|Identificação do Sacador|CPF do Sacador|PrivateIdentification <PrvtId>|IdentifierSet|Número do CPF (Cadastro Nacional de Pessoa Física) do Sacador conforme cadastrado pela Receita Federal.
Cônjuge do Avalista|Identificação do cônjuge do Avalista|CPF do cônjuge do Avalista|PrivateIdentification <PrvtId>|IdentifierSet|Número do CPF (Cadastro Nacional de Pessoa Física) do Cônjuge do Avalista conforme cadastrado pela Receita Federal.
Cônjuge do Avalista|Identificação do cônjuge do Avalista||GuarantorSpouseIdentification <GuarntrSpsId>|Componente|Identificação do cônjuge do Avalista da Duplicata Escritural.
Conta para pagamento|Instituição domicílio|COMPE|ClearingSystemCode <ClrSysCd>|IdentifierSet|Identificação da instituição provedora da conta através do código COMPE (Código do Sistema de Operações Monetárias e Compensações de Outros Papéis) formado por três caracteres numéricos.
Conta para pagamento|Instituição domicílio|ISPB|BrazilianPaymentSystemIdentifier <BrzlnPmtSysIdr>|IdentifierSet|Identificação da instituição provedora da conta através do código ISPB (Identificador de Sistema de Pagamentos Brasileiro ) formado por oito caracteres numéricos.
Conta para pagamento|Instituição domicílio||AccountServicer <AcctSvcr>|Componente|Grupo de informações para identificação da instituição provedora da conta.
Contrato|Abrangência do Contrato||ContractCoverage <CtrctCvrg>|Componente|Grupo de informações sobre a abrangência do Contrato.
Contrato|Características do Contrato||ContractAttributes <CtrctAttrbts>|Componente|Grupo de informações sobre as características do Contrato.
Contrato|Características do Contrato||ContractAttributes <CtrctAttrbts>|Componente|Grupo de informações sobre as características do Contrato.
Contrato|Características do Contrato|Data da operação|OperationDate <OprDt>|Date|Data da operação.
Contrato|Características do Contrato|Data da última atualização|LastUpdateDate <LastUpdDt>|Date|Data da última atualização do Contrato.
Contrato|Características do Contrato|Data final de vigência|EndDate <EndDt>|Date|Data final da vigência do Contrato. A data final da vigência do Contrato deve ser maior que a data inicial da vigência do Contrato informada.
Contrato|Características do Contrato|Data inicial de vigência|StartDate <StartDt>|Date|Data inicial da vigência do Contrato.
Contrato|Características do Contrato|Data inicial do Efeito de Negociação|EffectStartDate <FctStartDt>|Date|Data inicial do Efeito decorrente do Contrato de Negociação de Recebíveis.
Contrato|Características do Contrato|Identificação da operação|OperationIdentification <OprId>|IdentifierSet|Código de identificação da operação para o Contrato, atribuído pela Signatária detentora do controle do Contrato.
Contrato|Características do Contrato|Identificação do Contrato|ContractReference <CtrctRef>|Text|Código de identificação do Contrato, atribuído pelo Agente Financiador.
Contrato|Características do Contrato|Identificação do Contrato informado pelo Regulador|RegulatorContractIdentification <RgltrCtrctId>|Text|Identificação do contrato atribuído pelo regulador.
Contrato|Características do Contrato|Identificador Padronizado de Operação de Crédito (IPOC)|CreditOperationIdentifier <CdtOprIdr>|Text|Identificação Padronizada da Operação de Crédito (IPOC), utilizado para remessa de informações ao Sistema de Informações de Créditos (SCR) do Banco Central.
Contrato|Características do Contrato|Indicador de renegociação|RenegotiationContractIndicator <RngtnCtrctInd>|Indicator|Indica se o Contrato é referente a renegociação de ativos.
Contrato|Características do Contrato|Indicador de renegociação|RenegotiationContractIndicator <RngtnCtrctInd>|Indicator|Indica se o contrato é referente a renegociação de ativos.
Contrato|Características do Contrato|Valor total da garantia|GuaranteedAmount <GrntedAmt>|Amount|Valor total da garantia do Contrato, se houver.
Contrato|Características do Contrato|Valor total do Contrato|TotalAmount <TtlAmt>|Amount|Valor total do Contrato.
Contrato|Características do Contrato|Valor total do Contrato|TotalAmount <TtlAmt>|Amount|Valor total do Contrato.
Contrato|Contrato|Data de encerramento|TerminationDate <TermntnDt>|Date|Data de encerramento do Contrato.
Contrato|Contrato|Identificação da operação|OperationIdentification <OprId>|IdentifierSet|Código de identificação da operação para o Contrato, atribuído pela Signatária detentora do controle do Contrato.
Contrato|Contrato|Identificação do Sistema de Registro ou Depósito Centralizado|RegistrySystemIdentification <RegySysId>|IdentifierSet|Identificação do Sistema de Registro ou Depósito Centralizado detentor do controle do Contrato.
Contrato|Contrato|Motivo de encerramento|ContractTerminationReason <CtrctTermntnRsn>|CodeSet|Informa o motivo do encerramento do Contrato de Negociação de Recebíveis.
Contrato|Contrato|Tipo de Contrato|ContractType <CtrctTp>|CodeSet|Informa o tipo de Contrato de Negociação de Recebíveis.
Contrato|Controle dos Recebíveis do Contrato||AssetRegistryAndBookkeepingSystem <AsstRegyAndBookkpgSys>|Componente|Grupo de informações dos Sistemas de Registro ou Depósito Centralizado e de Escrituração dos ativos do Contrato.
Contrato|Controle dos Recebíveis do Contrato|Identificação do Sistema de Escrituração|BookkeepingSystemIdentification <BookkpgSysId>|IdentifierSet|Identificação do Sistema de Escrituração detentor do controle dos Recebíveis.
Contrato|Controle dos Recebíveis do Contrato|Identificação do Sistema de Registro ou Depósito Centralizado|RegistrySystemIdentification <RegySysId>|IdentifierSet|Identificação do Sistema de Registro ou Depósito Centralizado detentor do controle dos Recebíveis.
Contrato|Devedor Solidário||JointObligor <JntOblgr>|Componente|Grupo de informações sobre o Devedor Solidário do Contrato de Negociação.
Contrato|Devedor Solidário|Nome ou razão social do Devedor Solidário|JointObligorLegalName <JntOblgrLglNm>|Text|Nome completo ou Razão Social do Devedor Solidário.
Contrato|Informações para Liquidação||SettlementInformation <SttlmInf>|Componente|Grupo de informações para liquidação das obrigações do Contrato de Negociação.
Contrato|Partes do Contrato||ContractParties <CtrctPties>|Componente|Grupo de informações sobre a parte e contraparte da operação, de acordo com o tipo de Contrato de Negociação.
Controle dos Recebíveis do Ato Cambial|Identificação do Sacador||DrawerIdentification <DrwrId>|Componente|Identificação do Sacador da Unidade de Duplicatas.
Controle dos Recebíveis do Ato Cambial|Identificação do Sacador|CNPJ do Sacador|OrganisationIdentification <OrgId>|IdentifierSet|Número do CNPJ (Cadastro Nacional de Pessoa Jurídica) do Sacador conforme cadastrado pela Receita Federal.
Controle dos Recebíveis do Ato Cambial|Identificação do Sacador|CPF do Sacador|PrivateIdentification <PrvtId>|IdentifierSet|Número do CPF (Cadastro Nacional de Pessoa Física) do Sacador conforme cadastrado pela Receita Federal.
Critérios da extensão|Faixa de valor da Duplicata|Valor máximo|MaximumAmount <MaxAmt>|Amount|Valor máximo da Duplicata Escritural.
Critérios da extensão|Faixa de valor da Duplicata|Valor mínimo|MinimumAmount <MinAmt>|Amount|Valor mínimo da Duplicata Escritural.
Critérios da extensão|Faixa de valor da Duplicata||TradeReceivableCertificateAmountRange <TradRcvblCertAmtRg>|Componente|Faixa de valor das Duplicatas Escriturais admitidas para aplicação de extensão de Efeitos de Contrato.
Critérios da extensão|Filtro de indicação de Sacado|Indicador de CNPJ Base do Sacado|OrganisationalStructureScope <OrglStrScp>|Indicator|Indica se a consulta deve abranger toda a estrutura empresarial do CNPJ informado (matriz e filiais). O CNPJ Base é composto pelos 8 primeiros dígitos do CNPJ da instituição, sendo que os 4 números seguintes identificam se a empresa é a matriz (0001) ou filiais (0002, 0003, 0004, etc).
Critérios da extensão|Filtro de indicação de Sacado|Tipo de filtro de consulta|RequestFilterType <ReqFltrTp>|CodeSet|Informa se o Sacado deve ser incluído ou removido dos critérios para aplicação de extensão de Efeitos de Contrato.
Critérios da extensão|Filtro de indicação de Sacado||DraweeQueryFilter <DrweeQryFltr>|Componente|Grupo de informações sobre o(s) Sacado(s) a ser(em) incluído(s) ou removido(s) dos critérios para aplicação de extensão de Efeitos do Contrato.
Critérios da extensão|Prazo de vencimento da Duplicata|Prazo máximo de vencimento|MaximumTermToMaturity <MaxTermToMtrty>|Number|Número máximo de dias para vencimento de Duplicata Escritural.
Critérios da extensão|Prazo de vencimento da Duplicata|Prazo mínimo de vencimento|MinimumTermToMaturity <MinTermToMtrty>|Number|Número mínimo de dias para vencimento de Duplicata Escritural.
Critérios da extensão|Prazo de vencimento da Duplicata||TradeReceivableCertificateMaturityTerm <TradRcvblCertMtrtyTerm>|Componente|Prazo de vencimento das Duplicatas Escriturais admitidos para aplicação de extensão de Efeitos de Contrato.
Devedor Solidário|Identificação de Devedor Solidário|CNPJ do Devedor Solidário|OrganisationIdentification <OrgId>|IdentifierSet|Número do CNPJ (Cadastro Nacional de Pessoa Jurídica) do Devedor Solidário conforme cadastrado pela Receita Federal.
Devedor Solidário|Identificação de Devedor Solidário|CPF do Devedor Solidário|PrivateIdentification <PrvtId>|IdentifierSet|Número do CPF (Cadastro Nacional de Pessoa Física) do Devedor Solidário conforme cadastrado pela Receita Federal.
Devedor Solidário|Identificação de Devedor Solidário||JointObligorIdentification <JntOblgrId>|Componente|Identificação do Devedor Solidário.
Duplicata|Apresentação ao Sacado||DraweePresentation <DrweePresntn>|Componente|Grupo de informações de apresentação da Duplicata Escritural ao Sacado.
Duplicata|Apresentação ao Sacado|Canal de comunicação com Sacado|CommunicationChannel <ComChanl>|CodeSet|Canal de comunicação para apresentação da Duplicata Escritural ao Sacado.
Duplicata|Apresentação ao Sacado|Data de apresentação ao Sacado|PresentmentDate <PresntmntDt>|Date|Data de apresentação ao Sacado da Duplicata Escritural.
Duplicata|Atos Cambiais||CertificateNegotiation <CertNgtn>|Componente|Grupo de informações do Atos Cambiais.
Duplicata|Atualizações realizadas||UpdateInformation <UpdInf>|Componente|Grupo de informações de atualização da Duplicata Escritural.
Duplicata|Contrato||NegotiationContract <NgtnCtrct>|Componente|Grupo de informações do Contrato de Negociação de Recebíveis vigente.
Duplicata|Contrato|Identificação do Sistema de Registro ou Depósito Centralizado|RegistrySystemIdentification <RegySysId>|IdentifierSet|Identificação do sistema de registro ou depósito central detentor do controle do Contrato.
Duplicata|Contrato|Tipo de Contrato|ContractType <CtrctTp>|CodeSet|Informa o tipo de Contrato de Negociação de Recebíveis.
Duplicata|Documento Fiscal associado||AssociatedTaxDocument <AssoctdTaxDoc>|Componente|Grupo de informações do Documento Fiscal associado à Duplicata Escritural.
Duplicata|Documento Fiscal associado|Chave de acesso do Documento Fiscal|TaxDocumentAccessKey <TaxDocAccsKey>|Text|Código da chave de acesso para o Documento Fiscal.
Duplicata|Documento Fiscal associado|Data de Associação de Documento Fiscal|TaxDocumentAssociationDate <TaxDocAssoctnDt>|Date|Data em que o Documento Fiscal foi associado a Duplicata Escritural.
Duplicata|Documento Fiscal associado|Número do Documento Fiscal|TaxDocumentNumber <TaxDocNb>|Text|Número de identificação do Documento Fiscal.
Duplicata|Documento Fiscal associado|Tipo de Documento Fiscal|TaxDocumentType <TaxDocTp>|CodeSet|Informa o tipo de Documento Fiscal.
Duplicata|Informações de Cobrança||BillingInformation <BllgInf>|Componente|Grupo de informações de cobrança da Duplicata Escritural.
Duplicata|Informações de Cobrança|Data de vencimento|DueDate <DueDt>|Date|Data de vencimento do instrumento de pagamento.
Duplicata|Informações de Cobrança|Indicador de protesto|ProtestIndicator <PrtstInd>|Indicator|Indica se a Duplicata Escritural está protestada ou não.
Duplicata|Informações de Cobrança|Valor de abatimento|RebateAmount <RbtAmt>|Amount|Valor de abatimento.
Duplicata|Informações de Cobrança|Valor de emolumentos|FeeAmount <FeeAmt>|Amount|Valor dos emolumentos.
Duplicata|Informações de Cobrança|Valor de juros|InterestAmount <IntrstAmt>|Amount|Valor da juros.
Duplicata|Informações de Cobrança|Valor de multa|PenaltyAmount <PnltyAmt>|Amount|Valor da multa.
Duplicata|Informações de Cobrança|Valor para pagamento|PayableAmount <PyblAmt>|Amount|Valor para pagamento.
Duplicata|Informações de emissão||IssuanceInformation <IssncInf>|Componente|Grupo de informações de emissão da Duplicata Escritural.
Duplicata|Informações de emissão|Data de emissão da Duplicata|IssueDate <IsseDt>|Date|Data de emissão da Duplicata Escritural.
Duplicata|Informações de emissão|Data de vencimento da Duplicata|MaturityDate <MtrtyDt>|Date|Data de vencimento da Duplicata Escritural.
Duplicata|Informações de emissão|Identificador da Duplicata pelo Sacador|CertificateDrawerIdentification <CertDrwrId>|Text|Código de identificação da Duplicata Escritural, atribuído pelo Sacador.
Duplicata|Informações de emissão|Identificador Único da Duplicata|UniqueIdentification <UnqId>|IdentifierSet|Identificador Único da Duplicata Escritural, atribuído pela Signatária responsável pela escrituração da Duplicata.
Duplicata|Informações de emissão|Número da fatura|InvoiceNumber <InvcNb>|Text|Número da fatura associada à Duplicata Escritural.
Duplicata|Informações de emissão|Número da parcela|InvoiceInstalment <InvcInstlmt>|Text|Número da parcela referente à Duplicata Escritural.
Duplicata|Informações de emissão|Praça de pagamento|PaymentPlace <PmtPlc>|IdentifierSet|Código de identificação da praça de pagamento da Duplicata Escritural conforme tabela de códigos de municípios do IBGE.
Duplicata|Informações de emissão|Tipo de Duplicata|TradeReceivableCertificateType <TradRcvblCertTp>|CodeSet|Informa o tipo de Duplicata Escritural.
Duplicata|Informações de emissão|Valor da Duplicata|FaceAmount <FaceAmt>|Amount|Valor da Duplicata Escritural.
Duplicata|Informações de emissão|Valor total da Fatura|TotalInvoiceAmount <TtlInvcAmt>|Amount|Valor total da fatura associado a Duplicata Escritural.
Duplicata|Informações de Liquidação||SettlementInformation <SttlmInf>|Componente|Grupo de informações sobre a Liquidação da Duplicata Escritural.
Duplicata|Informações de Liquidação|Forma de pagamento|PaymentMethod <PmtMtd>|CodeSet|Informa a forma de pagamento das obrigações para o Beneficiário da Duplicata Escritural.
Duplicata|Informações de Liquidação|Tipo de Instrumento de Pagamento|PaymentInstrumentType <PmtInstrmTp>|CodeSet|Informa o tipo de Instrumento de Pagamento utilizado para o pagamento da Duplicata.
Duplicata|Manifestação do Sacado||DraweeResponse <DrweeRspn>|Componente|Grupo de informações de manifestação do Sacado quanto à Duplicata Escritural.
Duplicata|Manifestação do Sacado|Anotações comerciais do Sacado|DraweeCommercialNotes <DrweeComrclNotes>|Text|Anotações comerciais informadas pelo Sacado da Duplicata Escritural.
Duplicata|Manifestação do Sacado|Data de manifestação do Sacado|DraweeResponseDate <DrweeRspnDt>|Date|Data de manifestação do Sacado.
Duplicata|Manifestação do Sacado|Data de vencimento indicada pelo Sacado|DraweeSpecifiedMaturityDate <DrweeSpcfdMtrtyDt>|Date|Data de vencimento da Duplicata Escritural informada pelo Sacado.
Duplicata|Manifestação do Sacado|Indicador de Ciência de Negociação|NegotiationKnowledgeIndicator <NgtnKnwldgInd>|Indicator|Indica se há ciência do Sacado quanto à negociação da Duplicata.
Duplicata|Manifestação do Sacado|Indicador de recebimento pelo Sacado|DraweeReceiptIndicator <DrweeRctInd>|Indicator|Indica se há confirmação do Sacado quanto ao recebimento de mercadorias ou serviço prestado.
Duplicata|Manifestação do Sacado|Meio de comunicação com Sacado|DraweeCommunicationMethod <DrweeComMtd>|CodeSet|Informa o meio de comunicação com o Sacado, se de forma direta ou através de representante autorizado.
Duplicata|Manifestação do Sacado|Tipo de manifestação do Sacado|DraweeResponseType <DrweeRspnTp>|CodeSet|Informa o tipo de manifestação do Sacado.
Duplicata|Manifestação do Sacado|Valor indicado pelo Sacado|DraweeSpecifiedAmount <DrweeSpcfdAmt>|Amount|Valor da Duplicata Escritural informada pelo Sacado.
Duplicata|Partes da Duplicata||TradeReceivableCertificateParties |Componente|Grupo de informações sobre as partes da Duplicata Escritural.
Duplicata|Situação da Duplicata||TradeReceivableCertificateStatus <TradRcvblCertSts>|Componente|Informa se Duplicata Escritural está em aberto ou encerrada (baixada)
Efeito de extensão de Contrato|Agenda de Duplicatas||SingleDraweePortfolio <SnglDrweePrtfl>|Componente|Grupo de informações da Agenda de Duplicatas.
Efeito de extensão de Contrato|Características da extensão|Valor máximo da extensão|ExtensionMaximumAmount <XtnsnMaxAmt>|Amount|Valor máximo para aplicação de extensão de Efeitos de Contrato.
Efeito de extensão de Contrato|Características da extensão||ExtensionInformation <XtnsnInf>|Componente|Grupo de informações sobre as características da extensão de Efeitos de Contrato
Efeito de extensão de Contrato|Critérios da extensão||ExtensionCriteria <XtnsnCrit>|Componente|Grupo de informações dos critérios para a aplicação da extensão de Efeitos de Contrato em Duplicatas Escriturais.
Efeito de extensão de Contrato|Informações do Contrato||NegotiationContractInformation <NgtnCtrctInf>|Componente|Informações do Contrato com efeitos de extensão.
Efeito de extensão de Contrato|Informações do Contrato|Identificação da operação|OperationIdentification <OprId>|IdentifierSet|Código de identificação da operação para o Contrato de Negociação de Recebíveis, atribuído pela Signatária detentora do controle do Contrato.
Efeito de extensão de Contrato|Informações do Contrato|Identificação do Sistema de Registro ou Depósito Centralizado|RegistrySystemIdentification <RegySysId>|IdentifierSet|Identificação do Sistema de Registro ou Depósito Centralizado detentor do controle do Contrato com efeitos de extensão.
Efeito de extensão de Contrato|Informações do Contrato|Valor máximo de extensão|ExtensionMaximumAmount <XtnsnMaxAmt>|Amount|Valor máximo para aplicação de extensão de Efeitos de Contrato.
Efeito de extensão de Contrato|Informações do Contrato|Valor realizado de extensão|ExtensionRealisedAmount <XtnsnRealsdAmt>|Amount|Valor da extensão de Efeitos de Contrato realizado.
Efeito de extensão de Contrato|Vigência da extensão||ExtensionValidityPeriod <XtnsnVldtyPrd>|Componente|Período de vigência da extensão de Efeitos de Contrato.
Efeito de extensão de Contrato|Vigência da extensão|Data final de vigência|EndDate <EndDt>|Date|Data final de vigência da extensão de Efeitos de Contrato. 
Efeito de extensão de Contrato|Vigência da extensão|Data inicial de vigência|StartDate <StartDt>|Date|Data inicial de vigência da extensão de Efeitos de Contrato.
Endossante|Identificação do Endossante|CNPJ do Endossante|OrganisationIdentification <OrgId>|IdentifierSet|Número do CNPJ (Cadastro Nacional de Pessoa Jurídica) do Endossante conforme cadastrado pela Receita Federal.
Endossante|Identificação do Endossante|CPF do Endossante|PrivateIdentification <PrvtId>|IdentifierSet|Número do CPF (Cadastro Nacional de Pessoa Física) do Endossante conforme cadastrado pela Receita Federal.
Endossatário|Identificação do Coobrigado|CNPJ do Coobrigado|OrganisationIdentification <OrgId>|IdentifierSet|Número do CNPJ (Cadastro Nacional de Pessoa Jurídica) do Coobrigado conforme cadastrado pela Receita Federal.
Endossatário|Identificação do Coobrigado|CPF do Coobrigado|PrivateIdentification <PrvtId>|IdentifierSet|Número do CPF (Cadastro Nacional de Pessoa Física) do Coobrigado conforme cadastrado pela Receita Federal.
Endossatário|Identificação do Endossatário|CNPJ do Endossatário|OrganisationIdentification <OrgId>|IdentifierSet|Número do CNPJ (Cadastro Nacional de Pessoa Jurídica) do Endossatário conforme cadastrado pela Receita Federal.
Endossatário|Identificação do Endossatário||EndorseeIdentification <NdrseeId>|Componente|Identificação do Endossatário da Duplicata Escritural.
Endossatário|Identificação do Endossatário||EndorseeIdentification <NdrseeId>|Componente|Identificação do Endossatário da Duplicata Escritural.
Endosso|Características do Ato Cambial|Data da operação|OperationDate <OprDt>|Date|Data da operação.
Endosso|Características do Ato Cambial|Data final de vigência|EndDate <EndDt>|Date|Data final da vigência do Ato Cambial. A data final da vigência do Ato Cambial deve ser maior que a data inicial da vigência do Ato Cambial informada.
Endosso|Características do Ato Cambial|Data inicial de vigência|StartDate <StartDt>|Date|Data inicial da vigência do Ato Cambial.
Endosso|Características do Ato Cambial|Identificação da operação|OperationIdentification <OprId>|IdentifierSet|Código de identificação da operação para o Ato Cambial, atribuído pela Signatária detentora do controle do Ato Cambial.
Endosso|Características do Ato Cambial|Identificação do Ato Cambial|CertificateNegotiationReference <CertNgtnRef>|Text|Código de identificação do Ato Cambial, atribuído pelo Agente Financiador.
Endosso|Características do Ato Cambial|Identificador Padronizado de Operação de Crédito (IPOC)|CreditOperationIdentifier <CdtOprIdr>|Text|Identificação Padronizada da Operação de Crédito (IPOC), utilizado para remessa de informações ao Sistema de Informações de Créditos (SCR) do Banco Central.
Endosso|Características do Ato Cambial|Valor total da garantia|GuaranteedAmount <GrntedAmt>|Amount|Valor total da garantia do Ato Cambial, se houver.
Endosso|Características do Ato Cambial|Valor total do Ato Cambial|TotalAmount <TtlAmt>|Amount|Valor total do Ato Cambial.
Endosso|Características do Ato Cambial||CertificateNegotiationAttributes <CertNgtnAttrbts>|Componente|Grupo de informações sobre as características do Ato Cambial.
Endosso|Endossante|Assinatura do Endossante|EndorserSignature <NdrsrSgntr>|Text|Assinatura complementar do Endossante.
Endosso|Endossante|Nome ou razão social do Endossante|EndorserLegalName <NdrsrLglNm>|Text|Nome completo ou Razão Social do Endossante.
Endosso|Endossante||Endorser <Ndrsr>|Componente|Grupo de informações do Endossante.
Endosso|Endossatário|E-mail do Endossatário.|EndorseeEmail <NdrseeEmail>|Text|Endereço de e-mail do Endossatário.
Endosso|Endossatário|Nome do Coobrigado|CosignerName <CsgnrNm>|Text|Nome do Coobrigado.
Endosso|Endossatário|Nome ou razão social do Endossatário|EndorseeLegalName <NdrseeLglNm>|Text|Nome completo ou Sazão social do Endossatário.
Endosso|Endossatário||Endorsee <Ndrsee>|Componente|Grupo de informações do Endossatário.
Endosso|Identificação do Coobrigado||CosignerIdentification <CsgnrId>|Componente|Grupo de identificação do Coobrigado.
Endosso|Identificação do Endossante||EndorserIdentification <NdrsrId>|Componente|Identificação do Endossante da Duplicata Escritural.
Endosso Penhor|Beneficiário|E-mail do Beneficiário|BeneficiaryEmail <BnfcryEmail>|Text|Endereço de e-mail do Beneficiário.
Endosso Penhor|Beneficiário|Nome ou razão social do Beneficiário|BeneficiaryLegalName <BnfcryLglNm>|Text|Nome completo ou Razão Social do Beneficiário.
Endosso Penhor|Beneficiário||Beneficiary <Bnfcry>|Componente|Grupo de informações do Beneficiário.
Endosso Penhor|Endossante|Assinatura do Endossante|EndorserSignature <NdrsrSgntr>|Text|Assinatura complementar do Endossante.
Endosso Penhor|Endossante|Nome ou razão social do Endossante|EndorserLegalName <NdrsrLglNm>|Text|Nome completo ou Razão Social do Endossante.
Endosso Penhor|Endossante||Endorser <Ndrsr>|Componente|Grupo de informações do Endossante.
Endosso Penhor|Identificação do Endossante||EndorserIdentification <NdrsrId>|Componente|Identificação do Endossante da Duplicata Escritural.
Endosso-Mandato|Características do Ato Cambial|Data da operação|OperationDate <OprDt>|Date|Data da operação.
Endosso-Mandato|Características do Ato Cambial|Data final de vigência|EndDate <EndDt>|Date|Data final da vigência do Ato Cambial. A data final da vigência do Ato Cambial deve ser maior que a data inicial da vigência do Ato Cambial informada.
Endosso-Mandato|Características do Ato Cambial|Data inicial de vigência|StartDate <StartDt>|Date|Data inicial da vigência do Ato Cambial.
Endosso-Mandato|Características do Ato Cambial|Identificação da operação|OperationIdentification <OprId>|IdentifierSet|Código de identificação da operação para o Ato Cambial, atribuído pela Signatária detentora do controle do Ato Cambial.
Endosso-Mandato|Características do Ato Cambial|Identificação do Ato Cambial|CertificateNegotiationReference <CertNgtnRef>|Text|Código de identificação do Ato Cambial, atribuído pelo Agente Financiador.
Endosso-Mandato|Características do Ato Cambial|Identificador Padronizado de Operação de Crédito (IPOC)|CreditOperationIdentifier <CdtOprIdr>|Text|Identificação Padronizada da Operação de Crédito (IPOC), utilizado para remessa de informações ao Sistema de Informações de Créditos (SCR) do Banco Central.
Endosso-Mandato|Características do Ato Cambial|Valor total da garantia|GuaranteedAmount <GrntedAmt>|Amount|Valor total da garantia do Ato Cambial, se houver.
Endosso-Mandato|Características do Ato Cambial|Valor total do Ato Cambial|TotalAmount <TtlAmt>|Amount|Valor total do Ato Cambial.
Endosso-Mandato|Características do Ato Cambial||CertificateNegotiationAttributes <CertNgtnAttrbts>|Componente|Grupo de informações sobre as características do Ato Cambial.
Endosso-Mandato|Endossante|Assinatura do Endossante|EndorserSignature <NdrsrSgntr>|Text|Assinatura complementar do Endossante.
Endosso-Mandato|Endossante|Nome ou razão social do Endossante|EndorserLegalName <NdrsrLglNm>|Text|Nome completo ou Razão Social do Endossante.
Endosso-Mandato|Endossante||Endorser <Ndrsr>|Componente|Grupo de informações do Endossante.
Endosso-Mandato|Endossante||Endorser <Ndrsr>|Componente|Grupo de informações do Endossante.
Endosso-Mandato|Identificação do Endossante||EndorserIdentification <NdrsrId>|Componente|Identificação do Endossante da Duplicata Escritural.
Endosso-Mandato|Mandatário|E-mail do Mandatário|DelegatedAgentEmail <DlgtdAgtEmail>|Text|Endereço de e-mail do Mandatário.
Endosso-Mandato|Mandatário|E-mail do Mandatário|DelegatedAgentEmail <DlgtdAgtEmail>|Text|Endereço de e-mail do Mandatário.
Endosso-Mandato|Mandatário|Nome ou razão social do Mandatário|DelegatedAgentLegalName <DlgtdAgtLglNm>|Text|Nome completo ou Razão Social do Mandatário.
Endosso-Mandato|Mandatário||DelegatedAgent <DlgtdAgt>|Componente|Grupo de informações do Mandatário.
Endosso-substabelecimento|Características do Ato Cambial|Data da operação|OperationDate <OprDt>|Date|Data da operação.
Endosso-substabelecimento|Características do Ato Cambial|Data final de vigência|EndDate <EndDt>|Date|Data final da vigência do Ato Cambial. A data final da vigência do Ato Cambial deve ser maior que a data inicial da vigência do Ato Cambial informada.
Endosso-substabelecimento|Características do Ato Cambial|Data inicial de vigência|StartDate <StartDt>|Date|Data inicial da vigência do Ato Cambial.
Endosso-substabelecimento|Características do Ato Cambial|Identificação da operação|OperationIdentification <OprId>|IdentifierSet|Código de identificação da operação para o Ato Cambial, atribuído pela Signatária detentora do controle do Ato Cambial.
Endosso-substabelecimento|Características do Ato Cambial|Identificação do Ato Cambial|CertificateNegotiationReference <CertNgtnRef>|Text|Código de identificação do Ato Cambial, atribuído pelo Agente Financiador.
Endosso-substabelecimento|Características do Ato Cambial|Identificador Padronizado de Operação de Crédito (IPOC)|CreditOperationIdentifier <CdtOprIdr>|Text|Identificação Padronizada da Operação de Crédito (IPOC), utilizado para remessa de informações ao Sistema de Informações de Créditos (SCR) do Banco Central. 
Endosso-substabelecimento|Características do Ato Cambial|Valor total da garantia|GuaranteedAmount <GrntedAmt>|Amount|Valor total da garantia do Ato Cambial, se houver.
Endosso-substabelecimento|Características do Ato Cambial|Valor total do Ato Cambial|TotalAmount <TtlAmt>|Amount|Valor total do Ato Cambial.
Endosso-substabelecimento|Características do Ato Cambial||CertificateNegotiationAttributes <CertNgtnAttrbts>|Componente|Grupo de informações sobre as características do Ato Cambial.
Endosso-substabelecimento|Endossante|Assinatura do Endossante|EndorserSignature <NdrsrSgntr>|Text|Assinatura complementar do Endossante.
Endosso-substabelecimento|Endossante|Nome ou razão social do Endossante|EndorserLegalName <NdrsrLglNm>|Text|Nome completo ou Razão Social do Endossante.
Endosso-substabelecimento|Endossante||Endorser <Ndrsr>|Componente|Grupo de informações do Endossante.
Endosso-substabelecimento|Endossante||Endorser <Ndrsr>|Componente|Grupo de informações do Endossante.
Endosso-substabelecimento|Identificação do Endossante||EndorserIdentification <NdrsrId>|Componente|Identificação do Endossante da Duplicata Escritural.
Endosso-substabelecimento|Mandatário Substabelecido|E-mail do Mandatário Substabelecido|SubdelegatedAgentEmail <SbdlgtdAgtEmail>|Text|Endereço de e-mail do Mandatário Substabelecido.
Endosso-substabelecimento|Mandatário Substabelecido|Nome ou razão social do Mandatário Substabelecido|SubdelegatedAgentLegalName <SbdlgtdAgtLglNm>|Text|Nome completo ou Razão Social do Mandatário Substabelecido.
Endosso-substabelecimento|Mandatário Substabelecido||SubdelegatedAgent <SbdlgtdAgt>|Componente|Grupo de informações do Mandatário Substabelecido.
Filtro de indicação de Sacado|Identificação do Sacado |CNPJ do Sacado|OrganisationIdentification <OrgId>|IdentifierSet|Número do CNPJ (Cadastro Nacional de Pessoa Jurídica) do Sacado conforme cadastrado pela Receita Federal.
Filtro de indicação de Sacado|Identificação do Sacado |CPF do Sacado|PrivateIdentification <PrvtId>|IdentifierSet|Número do CPF (Cadastro Nacional de Pessoa Física) do Sacado conforme cadastrado pela Receita Federal.
Filtro de indicação de Sacado|Identificação do Sacado ||DraweeIdentification <DrweeId>|Componente|Identificação do Sacado a ser incluído ou removido dos critérios para aplicação de extensão de Efeitos de Contrato.
Header|Header||GroupHeader <GrpHdr>|Componente|Grupo de informações de controle da transação.
Header|Header|Data e Hora de Envio|CreationDateTime <CreDtTm>|DateTime|Data e hora de envio da mensagem.
Header|Header|Identificação da Mensagem|MessageIdentification <MsgId>|IdentifierSet|Identificador atribuído pelo Sistema da Signatária de destino da mensagem de requisição original para identificação e controle da mensagem.
Header|Header|Identificação da Mensagem Original|OriginalMessageIdentification <OrgnlMsgId>|IdentifierSet|Identificador da mensagem de requisição original.
Header|Header|Identificação de Referência da Plataforma|SystemReferenceIdentification <SysRefId>|IdentifierSet|Identificador de referência atribuído pela Plataforma no processamento da mensagem recebida da Signatária de origem.
Header|Header|Identificação do Processo|ProcessIdentification <PrcId>|IdentifierSet|Identificador do processo de negócio, conforme Catálogo de Mensagens para Duplicatas Escriturais.
Header|Header|Identificação do Sistema de Destino|RecipientIdentification <RcptId>|IdentifierSet|Identificador do Sistema de destino da mensagem.
Header|Header|Identificação do Sistema de Origem|SenderIdentification <SndrId>|IdentifierSet|Identificador do Sistema de origem da mensagem.
Header|Header|Número da Página|PageNumber <PgNb>|Text|Indica o número da página (mensagem).  Quando preenchido, indica que há mais de uma mensagem para a mesma transação.
Header|Header|Quantidade de Páginas|NumberOfPages <NbOfPgs>|Text|Indica a quantidade total de páginas (mensagens) para a transação. Quando preenchido, indica que há mais de uma mensagem para a mesma transação.
Header|Header|Tipo de Mensagem de Negócio|BusinessMessageType <BizMsgTp>|IdentifierSet|Código de identificação da funcionalidade da mensagem, conforme Catálogo de Mensagens para Duplicatas Escriturais.
Informações de Cobrança|Instrumento de Pagamento||PaymentInstrument <PmtInstrm>|Componente|Grupo de informações sobre o Instrumento de Pagamento para liquidação financeira da Duplicata Escritural.
Informações de Liquidação|Pagamento realizado||SettledPayment <SttldPmt>|Componente|Grupo de informações de pagamentos realizados.
Informações de Liquidação|Pagamento realizado|Data do pagamento|SettledPaymentDate <SttldPmtDt>|Date|Data do pagamento realizado.
Informações de Liquidação|Pagamento realizado|Indicador de valor parcial|PartialPaymentIndicator <PrtlPmtInd>|Indicator|Indica se o pagamento realizado refere-se ao valor parcial ("Yes") ou total ("No") da Duplicata Escritural.
Informações de Liquidação|Pagamento realizado|Valor do pagamento|SettledPaymentAmount <SttldPmtAmt>|Amount|Valor do pagamento realizado.
Informações de Liquidação|Pagamento realizado|Valor remanescente|RemainingSettlementAmount <RmngSttlmAmt>|Amount|Valor remanescente para Liquidação da Duplicata Escritural.
Informações de Protesto|Baixa de Protesto|Data de baixa do Protesto|ProtestCancellationDate <PrtstCxlDt>|Date|Data do cancelamento (baixa) do protesto da Duplicata.
Informações de Protesto|Baixa de Protesto||ProtestCancellation <PrtstCxl>|Componente|Grupo de informações sobre o cancelamento (baixa) do protesto de Duplicata.
Informações de Protesto|Protesto|Data do Protesto|ProtestDate <PrtstDt>|Date|Data do protesto da Duplicata.
Informações de Protesto|Protesto|Nome do Cartório do Protesto|RegistryOfficeName <RegyOffcNm>|Text|Nome do cartório onde a Duplicata foi protestada.
Informações de Protesto|Protesto||Protest <Prtst>|Componente|Grupo de informações sobre o protesto de Duplicata.
Informações para Liquidação|Chave Pix para pagamento||InstantPaymentAccountKey <InstntPmtAcctKey>|Componente|Grupo de informações para identificação da chave para pagamento.
Informações para Liquidação|Chave Pix para pagamento||InstantPaymentAccountKey <InstntPmtAcctKey>|Componente|Grupo de informações para identificação da chave para pagamento.
Informações para Liquidação|Chave Pix para pagamento|Chave Pix|InstantPaymentKey <InstntPmtKey>|Text|Chave da conta para pagamento de acordo com o tipo de chave escolhido.
Informações para Liquidação|Chave Pix para pagamento|Tipo de chave Pix|InstantPaymentKeyType <InstntPmtKeyTp>|CodeSet|Informa o tipo de chave utilizada para pagamento.
Informações para Liquidação|Conta para pagamento||CashAccount <CshAcct>|Componente|Grupo de informações da conta para pagamento das obrigações do Contrato de Negociação
Informações para Liquidação|Conta para pagamento||CashAccount <CshAcct>|Componente|Grupo de informações da conta para pagamento das obrigações do Ato Cambial.
Informações para Liquidação|Conta para pagamento|Agência|AccountServicerBranch <AcctSvcrBrnch>|Text|Código da agência da instituição provedora da conta.
Informações para Liquidação|Conta para pagamento|Dígito da Conta|AccountDigit <AcctDgt>|Text|Dígito verificador da conta.
Informações para Liquidação|Conta para pagamento|Número da conta|AccountIdentification <AcctId>|Text|Número de identificação da conta.
Informações para Liquidação|Conta para pagamento|Tipo de conta|AccountType <AcctTp>|CodeSet|Informa o tipo de conta.
Informações para Liquidação|Conta para pagamento|Tipo de conta|AccountType <AcctTp>|CodeSet|Informa o tipo de conta.
Instrumento de Pagamento|Boleto para pagamento|Linha digitável do boleto|PaymentSlipIdentification <PmtSlipId>|Text|Código de barras do boleto para pagamento.
Instrumento de Pagamento|Boleto para pagamento||BankPaymentSlip <BkPmtSlip>|Componente|Grupo de informações para a identificação do boleto para pagamento.
Instrumento de Pagamento|Chave Pix para pagamento|Chave Pix|InstantPaymentKey <InstntPmtKey>|Text|Chave da conta para pagamento de acordo com o tipo de chave escolhido.
Instrumento de Pagamento|Chave Pix para pagamento|Tipo de chave Pix|InstantPaymentKeyType <InstntPmtKeyTp>|CodeSet|Informa o tipo de chave utilizada para pagamento.
Instrumento de Pagamento|Chave Pix para pagamento||InstantPaymentAccountKey <InstntPmtAcctKey>|Componente|Grupo de informações para identificação da chave para pagamento.
Instrumento de Pagamento|Conta para pagamento|Agência|AccountServicerBranch <AcctSvcrBrnch>|Text|Código da agência da instituição provedora da conta.
Instrumento de Pagamento|Conta para pagamento|Dígito da Conta|AccountDigit <AcctDgt>|Text|Digito verificador da conta.
Instrumento de Pagamento|Conta para pagamento|Número da conta|AccountIdentification <AcctId>|Text|Número de identificação da conta.
Instrumento de Pagamento|Conta para pagamento|Tipo de conta|AccountType <AcctTp>|CodeSet|Informa o tipo de conta para pagamento.
Instrumento de Pagamento|Conta para pagamento||CashAccount <CshAcct>|Componente|Grupo de informações da conta para pagamento das obrigações do Contrato de Negociação
Mandatário|Identificação do Mandatário|CNPJ do Mandatário|OrganisationIdentification <OrgId>|IdentifierSet|Número do CNPJ (Cadastro Nacional de Pessoa Jurídica) do Mandatário conforme cadastrado pela Receita Federal.
Mandatário|Identificação do Mandatário|CPF do Mandatário|PrivateIdentification <PrvtId>|IdentifierSet|Número do CPF (Cadastro Nacional de Pessoa Física) do Mandatário conforme cadastrado pela Receita Federal.
Mandatário|Identificação do Mandatário||DelegatedAgentIdentification <DlgtdAgtId>|Componente|Identificação do Mandatário da Duplicata Escritural.
Mandatário Substabelecido|Identificação do Mandatário Substabelecido|CNPJ do Mandatário Substabelecido|OrganisationIdentification <OrgId>|IdentifierSet|Número do CNPJ (Cadastro Nacional de Pessoa Jurídica) do Mandatário Substabelecido conforme cadastrado pela Receita Federal.
Mandatário Substabelecido|Identificação do Mandatário Substabelecido|CPF do Mandatário Substabelecido|PrivateIdentification <PrvtId>|IdentifierSet|Número do CPF (Cadastro Nacional de Pessoa Física) do Mandatário Substabelecido conforme cadastrado pela Receita Federal.
Mandatário Substabelecido|Identificação do Mandatário Substabelecido||SubdelegatedAgentIdentification <SbdlgtdAgtId>|Componente|Identificação do Mandatário Substabelecido da Duplicata Escritural.
Manifestação do Sacado|Responsável por manifestações do Sacado||DraweeProxyAgentIdentification <DrweePrxyAgtId>|Componente|Grupo de informações da pessoa responsável por manifestações do Sacado.
Opt-in|Identificação do Agente Financiador||FinancingAgent <FincgAgtId>|Componente|Identificação do Agente Financiador detentor do Opt-in.
Opt-in|Opt-in|Chave de acesso à Agenda|ReportAccessKey <RptAccsKey>|IdentifierSet|Código de controle que identifica o Opt-in validado, atribuído pela Signatária do Sacador ou Signatária que detém o controle dos Ativos do Titular por Negociação.
Opt-in|Opt-in|Código de autorização|AuthorisationCode <AuthstnCd>|Text|Identificação da autorização para disponibilização das informações dos Recebíveis pelo Sacador ou Titular por Negociação.
Opt-in|Opt-in|Data da autorização|AuthorisationDate <AuthstnDt>|Date|Data em que foi concedida a autorização para disponibilização das informações dos Recebíveis pelo Sacador ou Titular.
Opt-in|Opt-in|Data da operação|OperationDate <OprDt>|Date|Data da operação.
Opt-in|Opt-in|Data de encerramento|TerminationDate <TermntnDt>|Date|Data de encerramento do Opt-in.
Opt-in|Opt-in|Identificação do Sistema de Registro ou Depósito Centralizado|RegistrySystemIdentification <RegySysId>|IdentifierSet|Identificação do Sistema de Registro ou Depósito Centralizado detentor do controle do Opt-in.
Opt-in|Opt-in|Motivo de encerramento|OptInTerminationReason <OptInTermntnRsn>|CodeSet|Informa o motivo de encerramento do Opt-in.
Opt-in|Opt-in de Sacador||DrawerOptIn <DrwrOptIn>|Componente|Grupo de informações de Opt-in de Sacador.
Opt-in|Opt-in de Sacador|Identificação do Sistema de Registro ou Depósito Centralizado|RegistrySystemIdentification <RegySysId>|IdentifierSet|Identificação do Sistema de Registro ou Depósito Centralizado do Sacador.
Opt-in|Opt-in de Titular||HolderOptIn <HldrOptIn>|Componente|Grupo de informações de Opt-in de Titular.
Opt-in|Opt-in de Titular|Identificação do Sistema de Registro ou Depósito Centralizado|RegistrySystemIdentification <RegySysId>|IdentifierSet|Identificação do Sistema de Registro ou Depósito Centralizado que detém o controle dos Ativos do Titular por Negociação.
Opt-in de Sacador|Identificação do Sacador||DrawerIdentification <DrwrId>|Componente|Identificação do Sacador.
Opt-in de Sacador|Parametros do Opt-in||OptInParameters <OptInParams>|Componente|Grupo de informações sobre os parâmetros do Opt-in.
Opt-in de Sacador|Parametros do Opt-in|Abrangência da Agenda|ReportRangeType <RptRgTp>|CodeSet|Informa a abrangência do Opt-in. Se para todas as Duplicatas, somente Duplicatas ativas ou somente histórico de Duplicatas.
Opt-in de Sacador|Parametros do Opt-in|Frequência de Envio da Agenda|ReportFrequency <RptFrqcy>|CodeSet|Informa a frequencia de envio das agendas alcançadas pelo Opt-in.
Opt-in de Sacador|Sacador||Drawer <Drwr>|Componente|Sacador da Carteria de Ativos.
Opt-in de Sacador|Sacador|Indicador de CNPJ Base do Sacador|OrganisationalStructureScope <OrglStrScp>|Indicator|Indica se o Opt-in abrange toda a estrutura empresarial do CNPJ informado (matriz e filiais). O CNPJ Base é composto pelos 8 primeiros dígitos do CNPJ da instituição, os 4 números seguintes identificam se a empresa é a matriz (0001) ou filiais (0002, 0003, 0004, etc).
Opt-in de Titular|Identificação do Titular||HolderIdentification <HldrId>|Componente|Identificação do Titular.
Opt-in de Titular|Identificação do Titular|CNPJ do Titular|OrganisationIdentification <OrgId>|IdentifierSet|Número do CNPJ (Cadastro Nacional de Pessoa Jurídica) do Titular conforme cadastrado pela Receita Federal.
Opt-in de Titular|Identificação do Titular|CPF do Titular|PrivateIdentification <PrvtId>|IdentifierSet|Número do CPF (Cadastro Nacional de Pessoa Física) do Titular conforme cadastrado pela Receita Federal.
Opt-in de Titular|Parâmetros do Opt-in||OptInParameters <OptInParams>|Componente|Grupo de informações dos parâmetros do Opt-in de Titular.
Opt-in de Titular|Parâmetros do Opt-in|Quantidade de Duplicatas |TradeReceivableCertificateQuantity <TradRcvblCertQty>|Quantity|Quantidade de Duplicatas Escriturais alcançadas pelo Opt-in.
Parametros do Opt-in|Identificação do Sacado|CNPJ do Sacado|OrganisationIdentification <OrgId>|IdentifierSet|Número do CNPJ (Cadastro Nacional de Pessoa Jurídica) do Sacado conforme cadastrado pela Receita Federal.
Parametros do Opt-in|Identificação do Sacado|CPF do Sacado|PrivateIdentification <PrvtId>|IdentifierSet|Número do CPF (Cadastro Nacional de Pessoa Física) do Sacado conforme cadastrado pela Receita Federal.
Parametros do Opt-in|Identificação do Sacado||DraweeIdentification <DrweeId>|Componente|Grupo para identificação do(s) Sacado(s) das Duplicatas Escriturais alcançados pelo Opt-in. 
Parametros do Opt-in|Vigência do Opt-in|Data final do Opt-in|EndDate <EndDt>|Date|Data final de vigência do Opt-in. 
Parametros do Opt-in|Vigência do Opt-in|Data inicial do Opt-in|StartDate <StartDt>|Date|Data inicial de vigência do Opt-in. 
Parametros do Opt-in|Vigência do Opt-in||OptInDuration <OptInDrtn>|Componente|Grupo de informações para identificação do período de vigência do Opt-in.
Parâmetros do Opt-in|Identificação da Duplicata|Identificador Único da Duplicata|UniqueIdentification <UnqId>|IdentifierSet|Identificador Único da Duplicata Escritural, atribuído pela Signatária responsável pela escrituração da Duplicata.
Parâmetros do Opt-in|Identificação da Duplicata||TradeReceivableCertificateIdentification <TradRcvblCertId>|Componente|Grupo para identificação da(s) Duplicata(s) Escritural(is) alcançada(s) pelo Opt-in.
Partes da Duplicata|Beneficiário||Beneficiary <Bnfcry>|Componente|Grupo de informações do Titular Fiduciário (ou Beneficiário) da Duplicata Escritural.
Partes da Duplicata|Beneficiário|Nome ou razão social do Beneficiário|BeneficiaryLegalName <BnfcryLglNm>|Text|Nome ou razão social do Beneficiário.
Partes da Duplicata|Beneficiário|Tipo de Titular Beneficiário|BeneficiaryType <BnfcryTp>|CodeSet|Informa o tipo de Beneficiário da Duplicata Escritural.
Partes da Duplicata|Identificação do Sacado||DraweeIdentification <DrweeId>|Componente|Identificação do Sacado da Duplicata Escritural.
Partes da Duplicata|Identificação do Sacador||DrawerIdentification <DrwrId>|Componente|Identificação do Sacador da Duplicata Escritural.
Partes da Duplicata|Sacado||Drawee <Drwee>|Componente|Grupo de informações do Sacado da Duplicata Escritural.
Partes da Duplicata|Sacado|Endereço de e-mail|DraweeEmailAddress <DrweeEmailAdr>|Text|Endereço de e-mail do Sacado.
Partes da Duplicata|Sacado|Inscrição Estadual do Sacador|StateTaxIdentification <StatTaxId>|Text|Número de registro da empresa atribuido pela Secretaria da Fazenda do Estado (SEFAZ) em que a empresa está estabelecida.
Partes da Duplicata|Sacado|Nome ou razão social do Sacado|DraweeLegalName <DrweeLglNm>|Text|Nome completo ou razão social do Sacado.
Partes da Duplicata|Sacado|Número do telefone celular|DraweePhoneNumber <DrweePhneNb>|Text|Número de telefone celular do Sacado.
Partes da Duplicata|Sacador||Drawer <Drwr>|Componente|Grupo de informações do Sacador.
Partes da Duplicata|Sacador|Assinatura do Sacador|DrawerSignature <DrwrSgntr>|Text|Assinatura complementar do Sacador.
Partes da Duplicata|Sacador|Inscrição Estadual do Sacador|StateTaxIdentification <StatTaxId>|Text|Número de registro da empresa atribuido pela Secretaria da Fazenda do Estado (SEFAZ) em que a empresa está estabelecida.
Partes da Duplicata|Sacador|Nome ou razão social do Sacador|DrawerLegalName <DrwrLglNm>|Text|Nome completo ou razão social do Sacador.
Partes da Duplicata|Titular por Negociação||Holder <Hldr>|Componente|Grupo de informações do Titular da Duplicata Escritural, quando diferente do Sacador.
Partes da Duplicata|Titular por Negociação|Nome ou razão social do Titular|HolderLegalName <HldrLglNm>|Text|Nome ou razão social do Titular.
Partes da Duplicata|Titular por Negociação|Tipo de Titular|HolderType <HldrTp>|CodeSet|Informa o tipo de Titular da Duplicata Escritural.
Partes do Ato Cambial|Aval||Aval <Aval>|Componente|Grupo de informações sobre o Aval. Obrigatório quando o campo "Tipo de Ato Cambial" for "Aval".
Partes do Ato Cambial|Aval|Tipo de Aval|AvalType <AvalTp>|CodeSet|Informa o tipo de Aval.
Partes do Ato Cambial|Aval|Valor do Aval|AvalAmount <AvalAmt>|Amount|Valor do Aval.
Partes do Ato Cambial|Endosso||Endorsement <Ndrsmnt>|Componente|Grupo de informações sobre o Endosso. Obrigatório quando o campo "Tipo de Ato Cambial" for "Endosso".
Partes do Ato Cambial|Endosso|Indicador de Coobrigação|CosigningIndicator <CsgngInd>|Indicator|Indica se o Endosso possui coobrigação.
Partes do Ato Cambial|Endosso Penhor||PledgeEndorsement <PldgNdrsmnt>|Componente|Grupo de informações sobre o Endosso Penhor. Obrigatório quando o campo "Tipo de Ato Cambial" for "Endosso Penhor".
Partes do Ato Cambial|Endosso-Mandato||Mandate <Mndt>|Componente|Grupo de informações sobre o Endosso-Mandato. Obrigatório quando o campo "Tipo de Ato Cambial" for "Endosso-Mandato".
Partes do Ato Cambial|Endosso-Mandato|Tipo de Mandato|MandateType <MndtTp>|CodeSet|Informa o tipo de Mandato.
Partes do Ato Cambial|Endosso-substabelecimento||MandateSubdelegation <MndtSbdlgtn>|Componente|Grupo de informações sobre o Endosso-substabelecimento. Obrigatório quando o campo "Tipo de Ato Cambial" for "Endosso-substabelecimento".
Partes do Contrato|Agente Financiador||FinancingAgent <FincgAgt>|Componente|Grupo de informações sobre o Agente Financiador, que atua como contraparte do Contrato.
Partes do Contrato|Agente Financiador|Nome ou razão social do Agente Financiador|FinancingAgentLegalName <FincgAgtLglNm>|Text|Nome completo ou Razão Social do Agente Financiador.
Partes do Contrato|Devedor Solidário||JointObligor <JntOblgr>|Componente|Grupo de informações sobre o Devedor Solidário do Contrato de Negociação.
Partes do Contrato|Devedor Solidário|Nome ou razão social do Devedor Solidário|JointObligorLegalName <JntOblgrLglNm>|Text|Nome completo ou Razão Social do Devedor Solidário.
Partes do Contrato|Titularidade dos Recebíveis||TradeReceivableOwnership <TradRcvblOwnrsh>|Componente|Grupo de informações sobre o Titular dos Recebíveis do Contrato.
Partes do Contrato|Titularidade dos Recebíveis|Tipo de titularidade|OwnershipType <OwnrshTp>|CodeSet|Informa o tipo de titularidade dos Recebíveis do Contrato.
Recebíveis do Contrato|Identificação da Duplicata|Identificador Único da Duplicata|UniqueIdentification <UnqId>|IdentifierSet|Identificador Único da Duplicata Escritural, atribuído pela Signatária responsável pela escrituração da Duplicata.
Recebíveis do Contrato|Identificação da Duplicata||TradeReceivableCertificateIdentification <TradRcvblCertId>|Componente|Grupo de informações da Duplicata Escritural.
Recebíveis do Contrato|Unidade de Duplicatas|Data de vencimento|MaturityDate <MtrtyDt>|Date|Data de vencimento da Unidade de Duplicatas.
Recebíveis do Contrato|Unidade de Duplicatas||TradeReceivable <TradRcvbl>|Componente|Grupo de informações da Unidade de Duplicatas.
Recebíveis do Sacador|Identificação do Sacador|CNPJ do Sacador|OrganisationIdentification <OrgId>|IdentifierSet|Número do CNPJ (Cadastro Nacional de Pessoa Jurídica) do Sacador conforme cadastrado pela Receita Federal.
Recebíveis do Sacador|Identificação do Sacador|CPF do Sacador|PrivateIdentification <PrvtId>|IdentifierSet|Número do CPF (Cadastro Nacional de Pessoa Física) do Sacador conforme cadastrado pela Receita Federal.
Recebíveis do Sacador|Identificação do Sacador||DrawerIdentification <DrwrId>|Componente|Identificação do Sacador da Unidade de Duplicatas.
Recebíveis do Sacador|Recebíveis do Contrato||ContractReceivables <CtrctRcvbls>|Componente|Grupo de informações sobre os Recebíveis do Contrato.
Responsável por manifestações do Sacado|Identificação do responsável|CPF do responsável|PrivateIdentification <PrvtId>|IdentifierSet|Número do CPF (Cadastro Nacional de Pessoa Física) do Responsável conforme cadastrado pela Receita Federal.
Responsável por manifestações do Sacado|Identificação do responsável||ProxyAgentIdentification <PrxyAgtId>|Componente|Identificação da pessoa responsável por manifestações do Sacado.
Sacado|Endereço postal do Sacado|CEP|PostCode <PstCd>|IdentifierSet|Código de Endereçamento Postal constituído por oito números.
Sacado|Endereço postal do Sacado|Cidade|TownName <TwnNm>|Text|Nome da Cidade.
Sacado|Endereço postal do Sacado|Complemento |RoomNumber <RoomNb>|Text|Complemento.
Sacado|Endereço postal do Sacado|Estado|PostalAddress <PstlAdr>|IdentifierSet|Identificação do Estado através do código da Unidade Federativa (UF) conforme atribuido pelo IBGE.
Sacado|Endereço postal do Sacado|Logradouro|StreetName <StrtNm>|Text|Nome do logradouro.
Sacado|Endereço postal do Sacado|Número|UnitNumber <UnitNb>|Text|Número.
Sacado|Endereço postal do Sacado||PostalAddress <PstlAdr>|Componente|Grupo de informações do o endereço postal do Sacado.
Sacado|Identificação do Sacado||DraweeIdentification <DrweeId>|Componente|Identificação do Sacado das Duplicatas Escriturais.
Sacado|Identificação do Sacado|CNPJ do Sacado|OrganisationIdentification <OrgId>|IdentifierSet|Número do CNPJ (Cadastro Nacional de Pessoa Jurídica) do Sacado conforme cadastrado pela Receita Federal.
Sacado|Identificação do Sacado|CPF do Sacado|PrivateIdentification <PrvtId>|IdentifierSet|Número do CPF (Cadastro Nacional de Pessoa Física) do Sacado conforme cadastrado pela Receita Federal.
Sacador|Endereço postal do Sacador|CEP|PostCode <PstCd>|IdentifierSet|Código de Endereçamento Postal constituído por oito números.
Sacador|Endereço postal do Sacador|Cidade|TownName <TwnNm>|Text|Nome da Cidade.
Sacador|Endereço postal do Sacador|Complemento |RoomNumber <RoomNb>|Text|Complemento.
Sacador|Endereço postal do Sacador|Estado|PostalAddress <PstlAdr>|IdentifierSet|Identificação do Estado através do código da Unidade Federativa (UF) conforme atribuido pelo IBGE.
Sacador|Endereço postal do Sacador|Logradouro|StreetName <StrtNm>|Text|Nome do logradouro.
Sacador|Endereço postal do Sacador|Número|UnitNumber <UnitNb>|Text|Número.
Sacador|Endereço postal do Sacador||PostalAddress <PstlAdr>|Componente|Grupo de informações do endereço postal do Sacador.
Sacador|Identificação do Sacador||DrawerIdentification <DrwrId>|Componente|Identificação do Sacador das Duplicatas Escriturais.
Sacador|Identificação do Sacador|CNPJ do Sacador|OrganisationIdentification <OrgId>|IdentifierSet|Número do CNPJ (Cadastro Nacional de Pessoa Jurídica) conforme cadastrado pela Receita Federal.
Sacador|Identificação do Sacador|CPF do Sacador|PrivateIdentification <PrvtId>|IdentifierSet|Número do CPF (Cadastro Nacional de Pessoa Física) do Sacador conforme cadastrado pela Receita Federal.
Situação da Duplicata|Duplicata em aberto||Open <Opn>|Componente|Indica Duplicata Escritural em aberto.
Situação da Duplicata|Duplicata em aberto|Disponibilidade da Duplicata|ActiveTradeReceivableCertificateAvailability <ActvTradRcvblCertAvlbty>|CodeSet|Informa a disponibilidade da Duplicata Escritural ativa.
Situação da Duplicata|Duplicata Encerrada||Terminated <Termntd>|Componente|Indica Duplicata Escritural encerrada (baixada).
Situação da Duplicata|Duplicata Encerrada|Data de encerramento|TerminationDate <TermntnDt>|Date|Data de encerramento da Duplicata.
Situação da Duplicata|Duplicata Encerrada|Motivo de encerramento|TradeReceivableCertificateTerminationReason <TradRcvblCertTermntnRsn>|CodeSet|Informa o motivo de encerramento (baixa) da Duplicata Escritural.
Titular por Negociação|Identificação do Titular|CNPJ do Titular|OrganisationIdentification <OrgId>|IdentifierSet|Número do CNPJ (Cadastro Nacional de Pessoa Jurídica) conforme cadastrado pela Receita Federal.
Titular por Negociação|Identificação do Titular|CPF do Titular|PrivateIdentification <PrvtId>|IdentifierSet|Número do CPF (Cadastro Nacional de Pessoa Física) conforme cadastrado pela Receita Federal.
Titular por Negociação|Identificação do Titular||HolderIdentification <HldrId>|Componente|Grupo de informações para identificação do Titular por negociação da Duplicata Escritural.
Titularidade dos Recebíveis|Identificação do Sacador||DrawerIdentification <DrwrId>|Componente|Identificação do Sacador.
Titularidade dos Recebíveis|Sacador|Indicador de CNPJ Base do Sacador|OrganisationalStructureScope <OrglStrScp>|Indicator|Indica se o Contrato deve abranger toda a estrutura empresarial do CNPJ informado (matriz e filiais). O CNPJ Base é composto pelos 8 primeiros dígitos do CNPJ da instituição, os 4 números seguintes identificam se a empresa é a matriz (0001) ou filiais (0002, 0003, 0004, etc).
Titularidade dos Recebíveis|Sacador|Nome ou razão social do Sacador|DrawerLegalName <DrwrLglNm>|Text|Nome completo ou Razão Social do Sacador.
Titularidade dos Recebíveis|Sacador||Drawer <Drwr>|Componente|Grupo de informações sobre o Sacador. Obrigatório quando o campo "Tipo de titularidade" for "Sacador".
Titularidade dos Recebíveis|Titular|Nome ou razão social do Titular|HolderLegalName <HldrLglNm>|Text|Nome completo ou Razão Social do Titular.
Titularidade dos Recebíveis|Titular||Holder <Hldr>|Componente|Grupo de informações sobre o Titular por negociação. 
Unidade de Duplicatas|Contrato|Data da operação|OperationDate <OprDt>|Date|Data da operação.
Unidade de Duplicatas|Contrato|Data inicial do Efeito de Negociação|EffectStartDate <FctStartDt>|Date|Data inicial do Efeito decorrente do Contrato de Negociação de Recebíveis.
Unidade de Duplicatas|Contrato|Identificação da operação|OperationIdentification <OprId>|IdentifierSet|Código de identificação da operação para o Contrato, atribuído pela Signatária detentora do controle do Contrato.
Unidade de Duplicatas|Contrato|Identificação do Sistema de Registro ou Depósito Centralizado|RegistrySystemIdentification <RegySysId>|IdentifierSet|Identificação do Sistema de Registro ou Depósito Centralizado detentor do controle do Contrato.
Unidade de Duplicatas|Contrato|Indicador de Devedor Solidário|JointObligorIndicator <JntOblgrInd>|Indicator|Indica se há Devedor Solidário para o Contrato de Negociação de Recebíveis.
Unidade de Duplicatas|Contrato|Tipo de Contrato|ContractType <CtrctTp>|CodeSet|Informa o tipo de Contrato de Negociação de Recebíveis.
Unidade de Duplicatas|Contrato||NegotiationContract <NgtnCtrct>|Componente|Grupo de informações do Contrato de Negociação de Recebíveis.
Unidade de Duplicatas|Identificação do Sacado|CNPJ do Sacado|OrganisationIdentification <OrgId>|IdentifierSet|Número do CNPJ (Cadastro Nacional de Pessoa Jurídica) do Sacado conforme cadastrado pela Receita Federal.
Unidade de Duplicatas|Identificação do Sacado|CPF do Sacado|PrivateIdentification <PrvtId>|IdentifierSet|Número do CPF (Cadastro Nacional de Pessoa Física) do Sacado conforme cadastrado pela Receita Federal.
Unidade de Duplicatas|Identificação do Sacado||DraweeIdentification <DrweeId>|Componente|Identificação do Sacado da Unidade Duplicatas.