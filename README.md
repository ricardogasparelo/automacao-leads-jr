# Leads com dono e cadência humanizada — automações de marketing e vendas na JR Consultoria

> Duas frentes que conduzo como gerente de marketing da JR Consultoria (empresa júnior da UFPR): um **rodízio automático que entrega cada lead novo a um consultor e avisa o gerente** (em uso desde 20/11/2026), e uma **cadência que avisa o consultor na hora de falar com o lead**, para a conversa continuar humana e o time se desenvolver (também em uso). Resultado até agora: **+40% de diagnósticas marcadas na quinzena de 14/11 a 30/11**.

**👤 Autor:** Ricardo Gasparelo · [Portfólio](https://githubiogithubio.vercel.app) · [LinkedIn](https://www.linkedin.com/in/ricardo-gasparelo-212381380/)

| Frente | Status |
|---|---|
| Rodízio de leads entre consultores, com aviso ao gerente | 🟢 em uso desde 20/11/2026 |
| Cadência humanizada com prazos e repasse | 🟢 em uso |
| Desenvolvimento do time (relatório, feedback, biblioteca de mensagens) | 🔵 proposta |

---

## O problema

Antes, cada conversão gerava um alerta só para o celular do gerente comercial, que **repassava o lead na mão**, sem prazo e sem controle de quem atendeu. Em um time com vários consultores, isso gera:

1. **Lead sem dono.** O contato chega e espera alguém "pegar", e o interesse esfria
2. **Dependência de uma pessoa.** Se o gerente está ocupado, o lead espera
3. **Sem visibilidade.** Ninguém sabe ao certo quem atendeu quem, nem quando

A saída mais comum é automatizar tudo, inclusive as mensagens. A decisão aqui foi outra: **automatizar a organização e deixar a conversa com a pessoa.**

## 1. Rodízio de leads (em uso desde 20/11/2026)

Cada lead novo chega como notificação para **um consultor só**, alternando: o primeiro para um, o próximo para o seguinte, e assim por diante, voltando ao início no fim da fila. Sem prioridade e sem peso: todos os consultores recebem na mesma proporção.

- O consultor da vez recebe o alerta **no celular, na hora**
- O gerente continua recebendo **todos os leads**, com os dados do cliente e a indicação de quem ficou com cada um
- A lógica é simples de propósito: um contador guarda de quem é a vez, e o fluxo manda o alerta ao consultor correspondente

```mermaid
flowchart LR
  A[Lead converte] --> B[Rodízio<br/>de quem é a vez?]
  B --> C[Alerta ao consultor da vez]
  B --> D[Aviso ao gerente<br/>dados do cliente + responsável]
```

## 2. Cadência humanizada (em uso)

O fluxo tem duas partes que andam juntas. Os prazos abaixo são os de referência do desenho e podem ser ajustados com o uso.

**Fluxo do consultor (cobrança interna)**

| Quando | O que acontece |
|---|---|
| Minuto 0 | o consultor da vez recebe o alerta; o gerente recebe uma cópia |
| Minuto 15 | se o consultor não marcou que assumiu, recebe um lembrete |
| Hora 1 | sem resposta, o lead passa para o próximo consultor da fila e o gerente é avisado |
| Hora 24 | o lead ainda sem contato vira pendência para o gerente |

**Fluxo do lead (mensagens)**
Mensagem de boas-vindas no dia 0, lembrete no dia 1 ou 2, conteúdo útil no dia 4 e encerramento educado no dia 7. Tudo para assim que o lead responde.

**O ritmo muda conforme a necessidade do lead**
- **Quente** (pediu orçamento, reunião ou contato): prazo curto e primeiro contato humano, sem cadência automática antes
- **Morno** (baixou material, leu conteúdo): a cadência automática vai na frente, e o consultor só entra quando o lead responde ou clica
- **Fora do horário:** o aviso espera até a manhã seguinte, e o lead recebe uma mensagem dizendo que será atendido logo
- **Consultor indisponível:** sai da fila, e o lead segue para o próximo

**O que o aviso ao consultor traz**
Dados do lead, o que ele converteu e de onde veio, o histórico de contatos, uma **sugestão de mensagem** personalizada pela origem, o prazo e botões de ação (abrir a conversa com a mensagem pronta, abrir o contato e "assumi", que para os lembretes).

```mermaid
flowchart TD
  A[Alerta ao consultor] -->|15 min sem assumir| B[Lembrete]
  B -->|1 h sem resposta| C[Repasse ao próximo consultor<br/>+ aviso ao gerente]
  C -->|24 h sem contato| D[Pendência para o gerente]
  A -->|assumiu| E[Consultor conversa com o lead]
  E --> F[Cadência do lead para<br/>quando ele responde]
```

## 3. Desenvolvimento do time (proposta)

O objetivo não é só distribuir leads, é fazer os consultores melhorarem com eles:

- **Relatório semanal por consultor:** tempo até o primeiro contato, taxa de resposta e leads parados
- **Feedback com conversa real:** a revisão mensal 1 a 1 usa casos concretos, no mesmo espírito da análise das reuniões comerciais que a empresa já faz
- **Biblioteca de mensagens:** as que mais geram resposta viram padrão, e os consultores contribuem com as próprias versões
- **Cuidado de gestão:** o ranking entre consultores serve para conversa de melhoria, **não para exposição pública**, para não gerar disputa por lead fácil

## Decisões de design

- **Automatizar o processo, não a relação.** O sistema cuida de quem, quando e para quem avisar. A mensagem é da pessoa.
- **Começar simples.** O rodízio sem peso e sem prioridade entrou primeiro; regras mais sofisticadas só depois do básico rodando.
- **Visibilidade sem cobrança.** O gerente sabe de cada lead e de quem ficou com ele sem precisar perguntar.
- **Ritmo pela necessidade.** O prazo e o primeiro passo dependem do tipo de lead, e não de um calendário igual para todos.

## Resultado até agora

- **+40% no número de diagnósticas marcadas** (reuniões de diagnóstico com clientes em potencial) **na quinzena de 14/11 a 30/11**, segundo o acompanhamento da área comercial

Os demais indicadores ainda estão sendo medidos, por isso não os apresento. O que estou registrando:

| Métrica | Como medir |
|---|---|
| Tempo até o primeiro contato | da conversão até o consultor marcar que assumiu |
| Leads parados | leads sem contato após 24 h |
| Taxa de resposta | leads que responderam ÷ leads que receberam mensagem |
| Tempo economizado do gerente | estimativa dele, antes e depois do repasse manual |
| Consultores usando | quantos receberam e trataram leads no mês |

Com algumas semanas de registro, dá para comparar de forma honesta o "antes" e o "depois".

## Onde essa ideia serve fora da JR

| Contexto | Como aplicar |
|---|---|
| **Time comercial de qualquer empresa** | rodízio de leads entre vendedores, com aviso à liderança |
| **Pós-venda e sucesso do cliente** | lembrar a pessoa certa de falar com o cliente no momento certo |
| **Atendimento e suporte** | direcionar chamados a um responsável, com repasse se ninguém assumir |
| **Recrutamento** | distribuir candidatos entre recrutadores e lembrar os retornos |
| **Dia a dia de autônomos** | lembretes de follow-up com cada contato, no ritmo de cada um |

---

### Sobre este repositório

Este repositório é a **vitrine** do projeto e descreve o processo em alto nível. Não há aqui dados de leads, de consultores ou de clientes, nomes de ferramentas, quantidades, nem código. Para conversar sobre a implantação, fale comigo no [LinkedIn](https://www.linkedin.com/in/ricardo-gasparelo-212381380/).

© 2026 Ricardo Friedrich Gasparelo. Todos os direitos reservados. Veja [LICENSE](LICENSE).
