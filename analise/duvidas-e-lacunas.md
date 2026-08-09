# Dúvidas, Lacunas e Ambiguidades

A análise do documento de elicitação identificou informações que precisam ser esclarecidas antes que determinadas funcionalidades possam ser especificadas de maneira completa.

| ID | Questão | Stakeholder(s) relacionado(s) | Impacto |
|---|---|---|---|
| L01 | Até quando o participante poderá cancelar uma inscrição? | Participantes / Organizadores | Alto |
| L02 | Em quais situações o participante terá direito a reembolso? | Financeiro / Organizadores | Alto |
| L03 | Como funcionará a lista de espera? | Organizadores / Participantes | Alto |
| L04 | Como os participantes serão promovidos quando uma vaga for liberada? | Organizadores | Alto |
| L05 | O certificado será emitido automaticamente ou dependerá da confirmação de presença? | Participantes / Organizadores | Alto |
| L06 | Como serão enviados comprovantes de inscrição e demais notificações? | Participantes / Organizadores | Médio |
| L07 | A vaga será reservada quando o participante iniciar o pagamento ou somente após sua confirmação? | Financeiro / Organizadores | Alto |
| L08 | Como o sistema deverá tratar uma tentativa de inscrição em atividades com horários conflitantes? | Participantes / Organizadores | Alto |
| L09 | Quais informações dos participantes poderão ser visualizadas pelos palestrantes? | Palestrantes / Organizadores | Alto |
| L10 | Quais mecanismos de segurança serão necessários? | TI / Organizadores | Alto |
| L11 | Quais níveis de desempenho são esperados? | TI / Organizadores | Médio |
| L12 | Qual disponibilidade deverá ser garantida? | TI / Organizadores | Médio |
| L13 | Quais requisitos de acessibilidade deverão ser atendidos? | TI / Organizadores | Médio |
| L14 | Quais regras de privacidade e retenção de dados deverão ser adotadas? | TI / Organizadores | Alto |

## Exemplos de perguntas para a próxima elicitação

### Cancelamento
- Até quantos dias antes do evento uma inscrição poderá ser cancelada?
- O prazo será igual para todos os eventos?

### Reembolso
- Quais situações dão direito ao reembolso?
- O valor devolvido será integral ou poderá haver descontos/taxas?

### Lista de espera
- A ordem da lista será baseada na ordem de inscrição?
- A promoção para uma vaga liberada será automática?
- O participante terá um prazo para confirmar a vaga?

### Pagamento
- Em que momento a vaga é reservada?
- O que acontece quando o pagamento expira ou é recusado?

### Conflitos de horário
- O sistema deve impedir a inscrição em atividades simultâneas?
- O participante poderá permanecer inscrito em atividades conflitantes?

### Certificados
- A presença precisa ser confirmada?
- Quem confirma a presença?
- O certificado será disponibilizado automaticamente após o evento?

### Privacidade
- Quais dados serão exibidos aos palestrantes?
- O participante poderá controlar alguma informação pública?

## Ambiguidades e inconsistências observadas

A elicitação apresenta algumas situações que precisam de esclarecimento:

1. O participante deseja se inscrever em vários workshops no mesmo dia, enquanto também é informado que workshops no mesmo horário devem ocorrer simultaneamente. Não está definido se o sistema deve impedir inscrições conflitantes ou apenas alertar o participante.

2. O cancelamento é permitido apenas em alguns eventos, mas não está definido como essa condição será configurada ou apresentada ao participante.

3. Existem eventos pagos e gratuitos, e algumas inscrições dependem da confirmação do pagamento, mas não está definido em quais situações a confirmação é necessária.

4. Existe a necessidade de certificados, mas o critério para emissão não foi definido.

5. Existe lista de espera, mas seu funcionamento e os critérios de promoção ainda não foram especificados.
