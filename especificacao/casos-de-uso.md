# Casos de Uso

Os casos de uso detalham os principais fluxos identificados na elicitação. Foram priorizados os processos que envolvem regras, condições ou diferentes atores.

## UC01 — Realizar inscrição em evento ou atividade

**Atores:** Participante

**Objetivo:** Registrar a participação do usuário em um evento ou atividade.

### Pré-condições
- O evento/atividade deve estar disponível para inscrição.
- Deve existir disponibilidade de vaga ou uma regra de lista de espera aplicável.

### Fluxo principal
1. O participante consulta os eventos disponíveis.
2. O participante seleciona o evento ou atividade.
3. O sistema apresenta as informações disponíveis.
4. O participante solicita a inscrição.
5. O sistema verifica a disponibilidade de vaga.
6. O sistema verifica se a inscrição exige pagamento.
7. Quando aplicável, o sistema encaminha o participante para o processo de pagamento.
8. O sistema registra a inscrição conforme as regras aplicáveis.
9. O sistema disponibiliza o comprovante da inscrição.

### Fluxos alternativos
- **A1 — Evento lotado:** o sistema aplica a regra definida para a lista de espera.
- **A2 — Inscrição depende de pagamento:** a inscrição permanece sujeita à confirmação do pagamento.
- **A3 — Atividade com conflito de horário:** o sistema deve aplicar a regra que vier a ser definida para conflitos.

### Pós-condição
A inscrição fica registrada conforme as condições aplicáveis ao evento.

---

## UC02 — Cancelar inscrição

**Atores:** Participante

**Objetivo:** Cancelar uma inscrição quando permitido.

### Pré-condições
- O participante deve possuir uma inscrição.
- O evento deve permitir cancelamento.
- A solicitação deve atender ao prazo/condições definidos.

### Fluxo principal
1. O participante consulta suas inscrições.
2. Seleciona a inscrição.
3. Solicita o cancelamento.
4. O sistema verifica se o cancelamento é permitido.
5. O sistema registra o cancelamento.
6. O sistema atualiza a situação da inscrição.
7. O sistema aplica as regras relacionadas à liberação da vaga e, quando aplicável, ao reembolso.

### Fluxos alternativos
- **A1 — Cancelamento não permitido:** o sistema informa que a inscrição não pode ser cancelada.
- **A2 — Solicitação fora do prazo:** o sistema deverá aplicar a regra de prazo definida pelos stakeholders.

---

## UC03 — Confirmar pagamento

**Atores:** Equipe Financeira

**Objetivo:** Registrar a confirmação de pagamento de uma inscrição.

### Pré-condições
- Existe uma inscrição associada a um evento pago.
- O pagamento precisa ser confirmado.

### Fluxo principal
1. A equipe financeira consulta os pagamentos pendentes.
2. Seleciona o pagamento.
3. Confirma o pagamento.
4. O sistema registra a confirmação.
5. O sistema atualiza a situação da inscrição conforme a regra aplicável.

### Fluxos alternativos
- **A1 — Pagamento não confirmado:** a inscrição permanece sujeita às condições de pagamento.

### Observação
A elicitação não detalha situações de pagamento recusado, expirado ou parcialmente pago. Esses cenários precisam ser esclarecidos.

---

## UC04 — Gerenciar lista de espera

**Atores:** Participante, Organizador

**Objetivo:** Organizar participantes interessados quando não houver vagas disponíveis.

### Pré-condições
- O evento deve estar lotado.
- A lista de espera deve estar habilitada.

### Fluxo principal
1. O participante tenta realizar uma inscrição em evento lotado.
2. O sistema identifica a indisponibilidade de vagas.
3. O sistema apresenta a possibilidade de lista de espera, quando aplicável.
4. O participante manifesta interesse.
5. O sistema registra o participante na lista de espera.

### Fluxos alternativos
- **A1 — Vaga liberada:** o sistema deverá aplicar o critério de promoção definido pelos stakeholders.
- **A2 — Lista de espera não habilitada:** o participante não é incluído na lista.

### Lacunas
Ainda precisam ser definidos:
- ordem da lista;
- promoção automática ou manual;
- prazo para aceitar a vaga;
- comunicação ao participante.

---

## UC05 — Consultar participantes de atividade

**Atores:** Palestrante

**Objetivo:** Permitir ao palestrante consultar os participantes de uma atividade sob sua responsabilidade.

### Pré-condições
- O palestrante deve estar associado à atividade.

### Fluxo principal
1. O palestrante acessa suas atividades.
2. Seleciona uma atividade.
3. Solicita a consulta dos participantes.
4. O sistema apresenta os participantes autorizados.

### Regra de acesso
O sistema deve respeitar as regras de privacidade e acesso definidas para os dados dos participantes.

### Lacuna
Ainda não foi definido quais informações dos participantes serão exibidas.

---

## UC06 — Emitir certificado

**Atores:** Participante

**Objetivo:** Permitir que o participante obtenha seu certificado após o evento.

### Pré-condições
- O evento foi encerrado.
- O participante está elegível para emissão do certificado.

### Fluxo principal
1. O participante acessa seus eventos concluídos.
2. Seleciona o evento.
3. Solicita o certificado.
4. O sistema verifica a elegibilidade.
5. O sistema disponibiliza o certificado.

### Lacuna principal
Não foi definido se a elegibilidade dependerá da confirmação de presença.

---

## UC07 — Cancelar/Processar reembolso

**Atores:** Equipe Financeira

**Objetivo:** Registrar o processamento de um reembolso quando houver direito.

### Pré-condições
- Existe uma inscrição cancelada ou outra situação elegível.
- A situação atende às regras de reembolso.

### Fluxo principal
1. A equipe financeira consulta as solicitações aplicáveis.
2. Seleciona a solicitação.
3. Verifica a elegibilidade.
4. Processa o reembolso.
5. O sistema registra o resultado.

### Lacuna principal
As situações que dão direito a reembolso ainda não foram definidas.
