# Sistema de Gestão de Eventos (Eventus) — Engenharia de Requisitos

Repositório desenvolvido para a atividade de análise e especificação de requisitos com apoio de Inteligência Artificial Generativa.

O projeto parte do documento de elicitação do Sistema de Gestão de Eventos da Eventus, que apresenta necessidades de participantes, organizadores, equipe financeira e palestrantes, além de diversas questões ainda não definidas.

## Estrutura do repositório

- `analise/requisitos-funcionais.md` — requisitos funcionais identificados.
- `analise/requisitos-nao-funcionais.md` — requisitos não funcionais identificados e pontos que ainda precisam ser especificados.
- `analise/regras-de-negocio.md` — regras de negócio extraídas da elicitação.
- `analise/duvidas-e-lacunas.md` — ambiguidades, lacunas e perguntas que precisam ser esclarecidas com os stakeholders.
- `especificacao/historias-de-usuario.md` — histórias de usuário derivadas dos requisitos identificados.
- `especificacao/casos-de-uso.md` — casos de uso para detalhar os principais fluxos do sistema.
- `especificacao/criterios-de-aceitacao.md` — critérios de aceitação para tornar as histórias verificáveis.

## Artefatos escolhidos

Foram selecionados três tipos de artefatos:

1. **Histórias de usuário** — representam as necessidades dos diferentes perfis de usuário de forma objetiva e orientada a valor.
2. **Casos de uso** — detalham as interações entre atores e sistema, sendo especialmente úteis para fluxos que possuem condições, exceções e regras de negócio.
3. **Critérios de aceitação** — tornam as funcionalidades mais claras e verificáveis e ajudam a reduzir ambiguidades antes do desenvolvimento.

## Por que esses artefatos?

O sistema possui diferentes atores e funcionalidades, como inscrição em eventos, controle de vagas, pagamentos, cancelamentos, reembolsos e consulta de participantes. As histórias de usuário ajudam a representar o que cada perfil precisa realizar, enquanto os casos de uso permitem aprofundar os fluxos mais complexos. Os critérios de aceitação complementam esses artefatos, estabelecendo condições objetivas para verificar se uma funcionalidade atende ao requisito.

Protótipos, diagramas de sequência e modelos técnicos mais detalhados não foram selecionados neste momento porque o documento de elicitação ainda não fornece informações suficientes para especificá-los sem introduzir decisões de projeto que não foram levantadas com os stakeholders.

## Uso da Inteligência Artificial Generativa

A IA Generativa foi utilizada como ferramenta de apoio, e não como fonte definitiva dos requisitos.

Durante a atividade, a IA foi utilizada para:

- analisar o documento de elicitação;
- separar informações em requisitos funcionais, requisitos não funcionais e regras de negócio;
- identificar ambiguidades, lacunas e informações que precisavam de esclarecimento;
- sugerir perguntas para uma próxima rodada de elicitação;
- recomendar artefatos de especificação;
- gerar rascunhos iniciais de histórias de usuário, casos de uso e critérios de aceitação;
- revisar a consistência e a clareza dos artefatos.

As sugestões foram revisadas criticamente. Informações que não estavam presentes na elicitação não foram incorporadas como requisitos apenas porque foram sugeridas pela IA.

## Sugestões aproveitadas, modificadas ou descartadas

| Sugestão | Decisão | Justificativa |
|---|---|---|
| Histórias de usuário | Aproveitada | Há diferentes perfis de usuários e necessidades claramente identificadas nas entrevistas. |
| Casos de uso | Aproveitada | São adequados para detalhar fluxos como inscrição, cancelamento, pagamento e consulta de participantes. |
| Critérios de aceitação | Aproveitada | Ajudam a transformar as necessidades em condições verificáveis. |
| Protótipos de interface | Descartada neste momento | A elicitação não apresenta informações suficientes sobre telas, navegação ou identidade visual. |
| Diagrama de sequência | Descartado neste momento | O nível de detalhamento técnico ainda não foi definido e o foco da atividade está na especificação dos requisitos. |
| BPMN | Descartado neste momento | Os principais fluxos podem ser representados adequadamente por casos de uso neste estágio. |
| Matriz de rastreabilidade complexa | Não priorizada | Pode ser útil em uma etapa posterior, mas não é necessária para representar inicialmente os requisitos identificados. |
| Requisitos de segurança com valores específicos | Modificada | A IA pode sugerir autenticação, criptografia ou métricas específicas, mas a elicitação apenas informa que segurança e privacidade precisam ser definidas. Esses detalhes foram mantidos como lacunas, sem inventar requisitos. |

## Cuidados adotados

Um dos principais cuidados foi diferenciar **requisitos efetivamente identificados** de **possíveis soluções ou sugestões da IA**. Por exemplo, a elicitação informa que alguns eventos exigem pagamento, mas não define a tecnologia de pagamento; informa que certificados serão disponibilizados, mas não define se a emissão será automática ou dependerá da confirmação da presença.

Por isso, esses pontos foram registrados como regras ou lacunas, conforme o caso, sem criar decisões de implementação não presentes no material original.

Também foram consideradas as questões de segurança, desempenho, disponibilidade, acessibilidade e privacidade. Como esses aspectos não foram especificados durante a elicitação, eles foram registrados como requisitos não funcionais ainda pendentes de definição.
