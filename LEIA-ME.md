# Conta Certa IA Finanças V009

Mantém o dashboard V004 e a base SQLite, com o mesmo identificador Android. Cadastro, edição e exclusão de contas; diálogo local por regras, com perguntas e confirmação; relatórios PDF locais por período, conta e tipo, acessíveis pela aba PDFs. Um lançamento por vez. A impressão depende de um leitor de PDF e do serviço de impressão instalado no celular. A voz usa o reconhecedor do Android; o reconhecimento offline depende do aparelho. Não conecta a bancos.

## Compilar
Envie o ZIP fechado V009 ou seus arquivos extraídos ao repositório (sem duplicar o projeto). Substitua `.github/workflows/main.yml` pelo workflow incluído. Execute uma vez em Actions. A assinatura usa os mesmos secrets da versão anterior se configurados. APK de teste: a chave pode mudar entre compilações. **Não desinstale a versão anterior com dados reais** caso o Android rejeite a atualização. A exportação ZIP não é restauração: essa função ainda não foi implementada.

O cadastro de conta pode indicar tipo e banco preferencial Pix. Se houver vários bancos sem preferencial, o assessor pergunta. A exclusão é bloqueada quando existe histórico de lançamentos (inclusive excluídos) ou saldo anterior diferente de zero. O exportador mantém identificadores; o importador ERP V051 ainda não foi desenvolvido. O ERP não deve interpretar ausência de conta no snapshot como autorização de exclusão. Os PDFs já emitidos são documentos estáticos e não mudam quando lançamentos são corrigidos.

Testes: node tests/core.test.js, node tests/dialog.test.js e node tests/payments.test.js e node tests/reports.test.js. O APK e os recursos nativos de voz, PDF e impressão precisam ser testados em Android real. Não há SDK Android neste ambiente.

## Recursos preservados da V006
Forma de pagamento gravada: dinheiro, Pix, cartão débito/crédito, boleto, cheque, transferência (TED/DOC), depósito, débito automático ou outro. Pergunta direção, valor, forma, conta e descrição quando faltam. Diga liquidado ou pendente para crédito/cheque. Transfere entre contas próprias por par vinculado; não conta como receita/despesa consolidada. Toque no microfone a cada resposta. Não é IA generativa e não tem conciliação bancária. Registro de valores realizados, uma operação por vez. No PDF, transferências separadas e forma de pagamento junto da descrição. A coluna pode truncar descrições longas.

## Recursos preservados da V007
- Balancete sintético/analítico por categoria e conta, DRE gerencial de caixa, demonstrativo patrimonial financeiro e relatório de cancelados/excluídos. Selecione conta e intervalo na aba PDFs ou peça por voz.
- Classificação por regras e categoria editável por lançamento. Dados antigos recebem categoria inferida quando consultados, sem alterar seus registros.
- Edição completa no extrato, cancelamento reversível e exclusão lógica com histórico. Transferências têm duas partes vinculadas.
- Exemplo: “Faça um balancete de receitas e despesas do Caixa em dezembro de 2026”.
- DRE é gerencial pelo regime de caixa, não contábil. Demonstrativo patrimonial mostra apenas as disponibilidades financeiras. Saldos anteriores cadastrados não têm data de referência: para apuração histórica correta, devem representar o saldo antes do primeiro lançamento.
- Relatórios anteriores são preservados. A restauração de ZIP e o importador ERP ainda não existem.

## Novidades V008
- Aba Lançamentos (antigo Extrato), busca por valor exato, descrição, categoria, forma de pagamento, #número, conta, mês, intervalo de datas, tipo e situação. Atalhos Somente hoje e Filtrar por data; ordenação por data ou valor. Confirmação na própria aba e seis atalhos de modelos na aba PDFs. Toque na conta no dashboard ou Ver lançamentos em Contas. Busca por voz abre resultados sem gravar. Edite, cancele, exclua ou restaure conforme situação; confirmação continua obrigatória. Transferências vinculadas permitem alterar data e valor, não as contas.
- Execute também node tests/search.test.js.

## Novidades V009
- Transferências por origem e destino, sem duplicar receitas ou despesas.
- Fiado: clientes com saldo anterior, vendas, recebimentos parciais ou integrais, conta mãe totalizadora, extratos por cliente e relatório geral. Recebimentos baixam o saldo do cliente e registram a entrada financeira vinculada.
- Cartões: cadastro de operadoras, vendas brutas por data, conciliação manual do lote bruto com o líquido recebido, conta de destino e comissão confirmada. As baixas e taxas são vinculadas. Não há importação de extrato bancário nem agenda automática de parcelas.
- DRE de caixa preservada. Resultado gerencial por competência simplificada e direitos a receber no demonstrativo patrimonial. Não substitui demonstrações contábeis completas.
- Em Exportar, botão Limpar base de lançamentos. Por voz: “zera a base de dados”. Exige confirmação. Exclui definitivamente os movimentos (inclusive transferências, fiado, cartões e histórico), preserva contas, clientes, operadoras, respectivos saldos anteriores e sequência de identificadores. PDFs existentes e ZIPs já exportados não são apagados. Exporte antes se desejar guardar um registro; a restauração ainda não foi implementada. Se desejar iniciar com saldo zero, ajuste os saldos anteriores dos cadastros separadamente.
- Movimentos financeiros ligados a fiado e cartão devem ser corrigidos pelo cancelamento do movimento de origem e novo lançamento, para evitar inconsistência.
- Testes: os seis arquivos tests/*.test.js passaram localmente. A interface foi testada em Chromium com ponte Android simulada. Compilação Android, reconhecimento de voz real, geração nativa de PDFs e impressão ainda dependem do GitHub e do aparelho.
