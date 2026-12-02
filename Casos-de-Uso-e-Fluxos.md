# Casos de Uso e Fluxos de Negócio

A linha Web Apps exige **ao menos três fluxos de negócio completos**. O Gatherly implementa seis.

**Atores:** Participante · Organizador · Administrador (todo usuário pode ser participante e organizador).

---

## Fluxo 1 — Criar e gerenciar um evento (Organizador)

![Caso de uso: criar evento](https://raw.githubusercontent.com/Gustavsonpy/Gatherly/main/img_readme/criar_evento_caso_de_uso.png)

1. O organizador acessa **Criar evento** (`/newEvent`).
2. Informa título, descrição, categoria, data/hora de início e fim, limite de vagas (**mínimo 2**, máximo 1000) e imagem.
3. Busca o local; o endereço é resolvido por provedores de geocodificação (Photon/Nominatim) e exibido no mini-mapa (Leaflet).
4. O frontend envia `POST /api/event/create`; a imagem vai para `POST /api/event/upload-image` (Azure Blob em produção).
5. A API valida os campos obrigatórios (RN09) e rejeita datas no passado (RN10).
6. O evento aparece no feed da cidade e em **Meus eventos**.
7. Antes do início, o organizador pode **editar** (`PUT /api/event/{id}`), **cancelar** (`POST /api/event/{id}/cancel`) ou **excluir** — apenas ele (RN11). Ações destrutivas pedem confirmação em um modal.
8. A edição segue **as mesmas validações da criação**. Ao editar ou cancelar, todos os participantes recebem uma **notificação** no sino da barra lateral (RF15).

**Alternativos:** campos inválidos → API devolve `400` com `fieldErrors` e o formulário destaca cada campo · evento já iniciado → edição bloqueada · vagas menores que o número de inscritos → edição rejeitada.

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

**Alternativos:** evento lotado → "Evento lotado." · evento em andamento/encerrado → participação bloqueada · evento cancelado pelo organizador → exibido como cancelado e o participante recebe uma notificação.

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
4. Só é possível avaliar quem participou do mesmo evento, e **uma única vez** por pessoa por evento.
5. A nota média aparece no perfil público (`GET /api/rate/{userId}/score`), aumentando a confiança para próximos eventos.

---

## Fluxo 5 — Denunciar e moderar (Participante → Administrador)

![Caso de uso: denunciar](https://raw.githubusercontent.com/Gustavsonpy/Gatherly/main/img_readme/denunciar_usuario_evento_caso_de_uso.png)

1. O usuário denuncia um participante (`POST /api/report/create`) ou um evento (`POST /api/report/event`), escolhendo um motivo (`GET /api/report-reasons`).
2. O administrador acessa o **Painel admin** (`/admin`, protegido por `adminGuard` e `[Authorize(Roles = "Admin")]`).
3. Analisa as denúncias e altera o status (`PATCH /api/admin/reports/{id}/status`).
4. Pode **suspender o usuário**, **cancelar o evento** ou **remover comentários**.
5. Um usuário suspenso tem o token rejeitado em qualquer requisição seguinte (RN15).

**Alternativos:** denúncia duplicada do mesmo usuário → bloqueada por índice único · motivo "Outro" sem descrição → rejeitada.

---

## Fluxo 6 — Receber notificações de alterações (Participante)

1. O organizador edita ou cancela um evento (Fluxo 1).
2. O `EventService` cria uma notificação para cada participante ativo (exceto o próprio organizador).
3. Ao abrir o app, o **sino** da barra lateral mostra quantas notificações não lidas existem (`GET /api/notification`).
4. Ao abrir o painel, as notificações são marcadas como lidas (`PUT /api/notification/read-all`); cada item leva à página do evento.

---

## Diagramas de apoio

- [Fluxo de navegação](https://raw.githubusercontent.com/Gustavsonpy/Gatherly/main/img_readme/fluxo_diagrama.png)
- [Diagrama de sequência geral](https://raw.githubusercontent.com/Gustavsonpy/Gatherly/main/img_readme/diagrama_de_sequencia_geral_corrigido_com_comentario.png)
- [Diagrama de sequência: avaliar usuário](https://raw.githubusercontent.com/Gustavsonpy/Gatherly/main/img_readme/Diagrama%20de%20sequ%C3%AAncia%20Gatherly-Avaliar%20usu%C3%A1rio.png)
