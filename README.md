# Leads com dono e cadência humanizada — automações de marketing e vendas na JR Consultoria

> Duas automações que implantei como gerente de marketing da JR Consultoria (empresa júnior da UFPR): uma **distribui cada lead novo entre os consultores e avisa o gerente**; a outra mantém uma **cadência automática que avisa o consultor na hora de falar com o lead**, para que a conversa continue humana e o time se desenvolva.

**👤 Autor:** Ricardo Gasparelo · [Portfólio](https://githubiogithubio.vercel.app) · [LinkedIn](https://www.linkedin.com/in/ricardo-gasparelo-212381380/)

---

## O problema

Em uma operação comercial com vários consultores, o lead costuma se perder em três pontos:

1. **Ninguém sabe de quem é.** O contato chega, fica parado esperando alguém "pegar" e esfria.
2. **O gerente não enxerga a entrada.** Para saber quantos leads chegaram e com quem estão, é preciso perguntar ou abrir planilha.
3. **O acompanhamento depende da memória.** Quem lembra de responder de novo, no momento certo, converte; quem esquece perde o lead.

A saída mais comum é automatizar tudo, inclusive as mensagens. Aqui a decisão foi a oposta: **automatizar a organização e deixar a conversa com a pessoa.**

## O que eu construí

### 1. Distribuição de leads com aviso ao gerente

Quando um lead novo chega, o sistema:

1. **Distribui o lead** para um consultor, sem depender de alguém escolher manualmente
2. **Avisa o gerente** de que o lead chegou e **para quem foi destinado**
3. Deixa o lead **com um dono** desde o primeiro minuto

Resultado: nenhum lead fica sem responsável, e o gerente acompanha a entrada em tempo real, sem pedir relatório.

### 2. Cadência automática que notifica o consultor

Em vez de disparar mensagens automáticas, a cadência **avisa o consultor quando é hora de agir**, de acordo com a necessidade de cada lead:

- O consultor recebe o aviso e **escreve a mensagem ele mesmo**
- A abordagem fica **mais humanizada**: a conversa é de pessoa para pessoa, com o contexto do lead
- O fluxo **desenvolve os membros**: o consultor pratica o contato, a escuta e o acompanhamento, em vez de apenas receber leads prontos

```mermaid
flowchart LR
  A[Lead chega] --> B[Distribuição<br/>para um consultor]
  B --> C[Aviso ao gerente<br/>lead + destino]
  B --> D[Cadência automática]
  D -->|chegou a hora| E[Aviso ao consultor<br/>para enviar a mensagem]
  E --> F[Consultor conversa<br/>com o lead]
  F -->|conforme a necessidade| D
```

## Decisões de design

- **Automatizar o processo, não a relação.** A máquina cuida de quem, quando e para quem avisar. A mensagem é da pessoa.
- **Visibilidade para quem gerencia.** O gerente é avisado de cada entrada e de cada destino, então acompanha sem cobrar.
- **Desenvolvimento como objetivo.** Numa empresa júnior, o consultor aprende fazendo contato real. A cadência cria essa oportunidade em vez de tirá-la.
- **Cadência por necessidade.** O próximo passo depende do que o lead precisa, e não de um calendário igual para todos.

## Onde essa ideia serve fora da JR

Por ser um processo, e não uma ferramenta específica, a mesma lógica cabe em outros contextos:

| Contexto | Como aplicar |
|---|---|
| **Time comercial de qualquer empresa** | distribuir leads entre vendedores e avisar a liderança de cada entrada |
| **Pós-venda e sucesso do cliente** | lembrar a pessoa certa de falar com o cliente no momento certo |
| **Atendimento e suporte** | direcionar chamados a um responsável e avisar o supervisor |
| **Recrutamento** | distribuir candidatos entre recrutadores e lembrar os retornos |
| **Dia a dia de profissionais autônomos** | lembretes de follow-up com cada contato, no ritmo de cada um |

## O que aprendi

- **Dono e prazo valem mais do que ferramenta.** O ganho veio de "todo lead tem um responsável", não de tecnologia sofisticada.
- **Automação que respeita a relação funciona melhor.** Lembrar a pessoa de agir mantém a conversa humana e ainda cria hábito.
- **Quem gerencia precisa ver sem pedir.** O aviso automático troca cobrança por transparência.
- **Processo bom ensina.** Desenhar o fluxo para o time desenvolver habilidades é uma decisão de gestão, não de TI.

---

### Sobre este repositório

Este repositório é a **vitrine** do projeto e descreve o processo em alto nível. Não há dados de leads, de consultores ou da operação da JR aqui, e nem código. Para conversar sobre a implantação, fale comigo no [LinkedIn](https://www.linkedin.com/in/ricardo-gasparelo-212381380/).

© 2026 Ricardo Friedrich Gasparelo. Todos os direitos reservados. Veja [LICENSE](LICENSE).
