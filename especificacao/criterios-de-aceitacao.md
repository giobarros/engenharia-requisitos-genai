# Critérios de Aceitação

Os critérios de aceitação abaixo complementam as histórias de usuário. Quando uma regra depende de informação ainda não definida na elicitação, o critério registra essa dependência em vez de inventar uma regra.

## US01 — Visualizar eventos disponíveis

### CA01
**Dado** que existam eventos disponíveis,  
**quando** o participante acessar a área de eventos,  
**então** o sistema deve apresentar os eventos disponíveis.

### CA02
**Dado** que não existam eventos disponíveis,  
**quando** o participante acessar a área de eventos,  
**então** o sistema deve informar que não há eventos disponíveis.

---

## US02 — Realizar inscrição

### CA01
**Dado** que exista vaga disponível e que o participante atenda às condições da inscrição,  
**quando** ele confirmar a inscrição,  
**então** o sistema deve registrar a inscrição.

### CA02
**Dado** que o evento esteja lotado,  
**quando** o participante tentar realizar uma inscrição,  
**então** o sistema deve aplicar a regra definida para a lista de espera.

> Observação: o comportamento definitivo depende da definição da lista de espera.

---

## US03 — Acompanhar inscrição

### CA01
**Dado** que o participante possua inscrições registradas,  
**quando** acessar suas inscrições,  
**então** o sistema deve apresentar suas inscrições.

---

## US04 — Cancelar inscrição

### CA01
**Dado** que o evento permita cancelamento e que a solicitação esteja dentro das condições estabelecidas,  
**quando** o participante solicitar o cancelamento,  
**então** o sistema deve registrar o cancelamento.

> Observação: o prazo e as condições ainda precisam ser definidos.

### CA02
**Dado** que o evento não permita cancelamento,  
**quando** o participante tentar cancelar a inscrição,  
**então** o sistema deve impedir a operação e informar a situação ao participante.

---

## US05 — Receber comprovante de inscrição

### CA01
**Dado** que uma inscrição tenha sido realizada com sucesso,  
**quando** o processo de inscrição for concluído,  
**então** o sistema deve disponibilizar um comprovante.

> Observação: o canal de envio/disponibilização ainda precisa ser definido.

---

## US06 — Emitir certificado

### CA01
**Dado** que o participante esteja elegível para receber um certificado,  
**quando** o certificado estiver disponível,  
**então** o sistema deve permitir sua emissão.

> Observação: o critério de elegibilidade, incluindo a necessidade ou não de confirmação de presença, ainda precisa ser definido.

---

## US07 — Criar evento

### CA01
**Dado** que o organizador esteja autorizado a criar eventos,  
**quando** fornecer as informações necessárias e confirmar a operação,  
**então** o sistema deve registrar o evento.

---

## US08 — Controlar vagas

### CA01
**Dado** que a quantidade de inscrições alcance a capacidade definida,  
**quando** outro participante tentar se inscrever,  
**então** o sistema não deve registrar uma inscrição que ultrapasse a capacidade.

### CA02
**Dado** que uma vaga seja liberada,  
**quando** houver participantes aguardando uma vaga,  
**então** o sistema deve aplicar as regras definidas para a lista de espera.

> Observação: o processo de promoção ainda precisa ser definido.

---

## US09 — Gerenciar lista de espera

### CA01
**Dado** que o evento esteja lotado e a lista de espera esteja habilitada,  
**quando** um participante solicitar participação,  
**então** o sistema deve registrar seu interesse conforme as regras da lista de espera.

### CA02
**Dado** que uma vaga seja liberada,  
**quando** existir uma lista de espera,  
**então** o sistema deve aplicar o critério definido para disponibilizar a vaga.

---

## US10 — Acompanhar inscrições

### CA01
**Dado** que existam inscrições registradas,  
**quando** o organizador consultar o evento,  
**então** o sistema deve apresentar a quantidade de inscritos.

---

## US11 — Confirmar pagamento

### CA01
**Dado** que uma inscrição dependa de pagamento,  
**quando** a equipe financeira confirmar o pagamento,  
**então** o sistema deve registrar a confirmação.

### CA02
**Dado** que a confirmação de pagamento seja necessária para liberar uma inscrição,  
**quando** o pagamento não estiver confirmado,  
**então** a inscrição não deve ser considerada liberada.

---

## US12 — Controlar reembolsos

### CA01
**Dado** que uma inscrição esteja em uma situação que dê direito a reembolso,  
**quando** a equipe financeira processar a solicitação,  
**então** o sistema deve registrar o reembolso.

> Observação: as situações que geram direito ao reembolso ainda precisam ser definidas.

---

## US13 — Consultar participantes das atividades

### CA01
**Dado** que o palestrante esteja associado a uma atividade,  
**quando** consultar os participantes,  
**então** o sistema deve apresentar os participantes inscritos naquela atividade.

### CA02
O sistema deve apresentar somente as informações dos participantes que forem autorizadas pelas regras de acesso e privacidade.

> Observação: quais informações podem ser exibidas ainda precisam ser definidas.
