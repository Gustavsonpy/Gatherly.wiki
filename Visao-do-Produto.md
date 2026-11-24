# Visão do Produto

## Contexto e problema

Programações informais — uma partida de futebol entre amigos, uma noite de jogos de tabuleiro, um encontro em grupo — são frequentemente **canceladas por falta de participantes**. Hoje elas são organizadas em grupos de redes sociais e aplicativos de mensagem: o interessado precisa estar em vários grupos, confirma presença por mensagem, e essa confirmação se perde na conversa, dificultando o trabalho do organizador.

Além disso, quem se muda de cidade ou tem um círculo social pequeno **não tem um lugar centralizado** para descobrir atividades locais e conhecer pessoas fora do seu convívio.

![Lista de confirmados de uma partida de futebol num grupo de mensagens](https://raw.githubusercontent.com/Gustavsonpy/Gatherly/main/img_readme/lista_fut_borrado.png)

## Evidências

Pesquisa por formulário eletrônico com **19 respondentes**:

- **47,4%** apontam a **desistência de participantes** como maior dificuldade ao organizar eventos;
- **31,6%** apontam a dificuldade de **atingir o número mínimo** de pessoas;
- **78,9%** disseram que **usariam** a plataforma proposta.

![Maiores dificuldades ao organizar eventos](https://raw.githubusercontent.com/Gustavsonpy/Gatherly/main/img_readme/spreadsheet_some_problems.png)

## Benchmark

| Plataforma | Pontos fortes | Limitações para o problema |
|---|---|---|
| [Meetup](https://www.meetup.com/pt-BR/) | Descoberta de eventos, grupos de interesse, networking | Foco em eventos planejados; pouco eficiente para eventos de última hora; reputação limitada |
| [Eventbrite](https://www.eventbrite.com.br/) | Gestão robusta, venda de ingressos, escalabilidade | Voltado a eventos formais e pagos; pouca interação social; não atende eventos espontâneos |
| [Fubles](https://www.fubles.com/pt/) | Entrada aberta para completar vagas, avaliação de usuários | Restrito ao futebol; pouco foco em socialização geral |
| Grupos de mensagens | Comunicação rápida | Sem controle de vagas; confirmações se perdem |

**Diferencial do Gatherly:** eventos informais e espontâneos de **qualquer categoria**, com **controle de vagas**, descoberta por **cidade** e **avaliação entre usuários** para criar confiança entre desconhecidos. Limitação assumida: depende de uma base inicial ativa de usuários.

## Público-alvo

- **Organizadores** de atividades informais que sofrem com desistências;
- **Participantes** que querem encontrar atividades de lazer na própria cidade;
- **Pessoas recém-chegadas** a uma cidade ou com dificuldade de socialização.

### Personas

| Persona | Dor principal | Como o Gatherly ajuda |
|---|---|---|
| **O Organizador Frustrado** | Eventos cancelados por desistência | Controle de vagas, lista de participantes, avaliação de quem falta |
| **O Participante Interessado** | Não sabe onde encontrar atividades | Feed de eventos da cidade com busca e filtros |
| **O Usuário Cauteloso** | Medo de encontrar desconhecidos | Perfil público, nota de avaliação, denúncia e moderação |

## Objetivos

**Geral:** reduzir a dificuldade de organizar eventos informais por falta de participantes e ajudar pessoas a encontrarem atividades de lazer com gente de fora do seu convívio.

**Específicos:**
- Criar e gerenciar eventos informais de forma simples e rápida;
- Facilitar a descoberta de eventos por localização e interesse;
- Controlar dinamicamente as vagas disponíveis;
- Aumentar a confiança com um sistema de avaliação de usuários;
- Promover conexão social por meio de atividades presenciais.

## Métricas de sucesso (KPIs)

| KPI | Meta |
|---|---|
| Tempo de resposta das principais operações | < 3000 ms |
| Usuários simultâneos sem degradação | ≥ 50 |
| Eventos que atingem o mínimo de participantes | ≥ 70% |
| Usuários cadastrados que participam de eventos | ≥ 60% |
| Média de avaliação dos usuários | ≥ 4 (escala 1–5) |

## Fora do escopo

Pagamentos e venda de ingressos · streaming · chamadas de áudio/vídeo · integração com redes sociais · recomendação por IA · app mobile nativo · geolocalização em tempo real · moderação automatizada · funcionalidades offline · integração com calendários externos · suporte multilíngue completo.
