# Casos de Uso e Fluxos de Negócio

A linha Web Apps exige **ao menos três fluxos de negócio completos**. O Gatherly implementa cinco.

**Atores:** Participante · Organizador · Administrador (todo usuário pode ser participante e organizador).

---

## Fluxo 1 — Criar e gerenciar um evento (Organizador)

![Caso de uso: criar evento](https://raw.githubusercontent.com/Gustavsonpy/Gatherly/main/img_readme/criar_evento_caso_de_uso.png)

1. O organizador acessa **Criar evento** (`/newEvent`).
2. Informa título, descrição, categoria, data/hora de início e fim, limite de vagas e imagem.
3. Busca o local; o endereço é resolvido por provedores de geocodificação (Photon/Nominatim) e exibido no mini-mapa (Leaflet).
4. O frontend envia `POST /api/event/create`; a imagem vai para `POST /api/event/upload-image` (Azure Blob em produção).
5. A API valida os campos obrigatórios (RN09) e rejeita datas no passado (RN10).
6. O evento aparece no feed da cidade e em **Meus eventos**.
7. Antes do início, o organizador pode **editar** (`PUT /api/event/{id}`), **cancelar** (`POST /api/event/{id}/cancel`) ou **excluir** — apenas ele (RN11).

**Alternativos:** campos inválidos → API devolve `400` com `fieldErrors` e o formulário destaca cada campo · evento já iniciado → edição bloqueada.

![Diagrama de sequência: criar evento](https://raw.githubusercontent.com/Gustavsonpy/Gatherly/main/img_readme/Diagrama%20de%20sequ%C3%AAncia%20Gatherly-Criar%20evento.png)

---

## Fluxo 2 — Descobrir e participar de um evento (Participante)

![Caso de uso: participar de evento](https://raw.githubusercontent.com/Gustavsonpy/Gatherly/main/img_readme/participar_de_evento_caso_de_uso.png)

1. O participante faz login e vê na **Homepage** os eventos da sua cidade (`GET /api/event/my-city`).
2. Em **Eventos** busca por nome, local, cidade ou categoria e aplica filtros.
3. Abre o detalhe (`/events/:id`), vê descrição, mapa, organizador, participantes e vagas restantes.
4. Clica em **Participar** → `POST /api/event/{id}/join`.
5. A API confere: evento existe, não está cancelado, não começou, usuário ainda não participa e **há vagas** (RN04).
6. A confirmação aparece em um toaster e o evento passa a constar em **Meus eventos**.
7. Até o início, pode **sair** do evento (`DELETE /api/event/{id}/join`, RN06).

**Alternativos:** evento lotado → "Evento lotado." · evento em andamento/encerrado → participação bloqueada · evento cancelado pelo organizador → exibido como cancelado.

![Diagrama de sequência: participar de evento](https://raw.githubusercontent.com/Gustavsonpy/Gatherly/main/img_readme/Diagrama%20de%20sequ%C3%AAncia%20Gatherly-Participar%20de%20evento.png)

---

## Fluxo 3 — Comentar no evento

![Caso de uso: comentar](https://raw.githubusercontent.com/Gustavsonpy/Gatherly/main/img_readme/comentar_diagrama_caso_de_uso.png)

1. Na página do evento, o usuário escreve um comentário (aviso, dúvida, combinação).
2. `POST /api/comment/create` grava o comentário vinculado ao evento e ao autor.
3. Os comentários são listados por `GET /api/comment/{eventId}`.

**Alternativos:** comentário vazio → rejeitado · evento cancelado → comentários bloqueados.

---

## Fluxo 4 — Avaliar participantes após o evento

![Caso de uso: avaliar usuário](https://raw.githubusercontent.com/Gustavsonpy/Gatherly/main/img_readme/avaliar_usuario_caso_de_uso.png)

1. Após o término, o usuário acessa o evento pelo **Histórico** (`/history`).
2. Abre a lista de participantes e escolhe **Avaliar** (nota de 1 a 5).
3. `POST /api/rate/create` registra a avaliação.
4. A nota média aparece no perfil público (`GET /api/rate/{userId}/score`), aumentando a confiança para próximos eventos.

---

## Fluxo 5 — Denunciar e moderar (Participante → Administrador)

![Caso de uso: denunciar](https://raw.githubusercontent.com/Gustavsonpy/Gatherly/main/img_readme/denunciar_usuario_evento_caso_de_uso.png)

1. O usuário denuncia um participante (`POST /api/report/create`) ou um evento (`POST /api/report/event`), escolhendo um motivo (`GET /api/report-reasons`).
2. O administrador acessa o **Painel admin** (`/admin`, protegido por `adminGuard` e `[Authorize(Roles = "Admin")]`).
3. Analisa as denúncias e altera o status (`PATCH /api/admin/reports/{id}/status`).
4. Pode **suspender o usuário**, **cancelar o evento** ou **remover comentários**.
5. Um usuário suspenso tem o token rejeitado em qualquer requisição seguinte (RN15).

**Alternativos:** denúncia duplicada do mesmo usuário → bloqueada por índice único.

---

## Diagramas de apoio

- [Fluxo de navegação](https://raw.githubusercontent.com/Gustavsonpy/Gatherly/main/img_readme/fluxo_diagrama.png)
- [Diagrama de sequência geral](https://raw.githubusercontent.com/Gustavsonpy/Gatherly/main/img_readme/diagrama_de_sequencia_geral_corrigido_com_comentario.png)
- [Diagrama de sequência: avaliar usuário](https://raw.githubusercontent.com/Gustavsonpy/Gatherly/main/img_readme/Diagrama%20de%20sequ%C3%AAncia%20Gatherly-Avaliar%20usu%C3%A1rio.png)
