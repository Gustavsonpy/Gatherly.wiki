# Como Contribuir

Contribuições são bem-vindas — issues, sugestões e pull requests.

## Passo a passo

1. Abra (ou escolha) uma **issue** descrevendo o bug ou a melhoria.
2. Faça um fork/clone e crie uma branch a partir da `main`:
   ```bash
   git checkout -b feat/nome-curto-da-funcionalidade
   ```
3. Configure o ambiente seguindo [Como Rodar Localmente](Como-Rodar-Localmente).
4. **Escreva o teste primeiro** (TDD), veja-o falhar, implemente até passar.
5. Rode todos os testes do backend e do frontend.
6. Abra um **Pull Request** para a `main` preenchendo o template (descrição, issue relacionada com `Closes #N`, como testar, evidências).
7. Aguarde o CI ficar verde (build, testes, SonarCloud, imagens Docker) e a revisão.

## Convenção de branches

| Prefixo | Uso |
|---|---|
| `feat/` | Nova funcionalidade |
| `fix/` | Correção de bug |
| `refactor/` | Refatoração sem mudança de comportamento |
| `test/` | Apenas testes |
| `docs/` | Documentação |

## Convenção de commits

[Conventional Commits](https://www.conventionalcommits.org/pt-br/), em português:

```
feat: permite filtrar eventos por categoria
fix: exige campos obrigatórios nos DTOs
test: cobre navegações de home, configurações e eventos
refactor: trata Promises do router e organiza namespaces
```

## Padrões de código

- **Backend:** Controller fino → regra no Service → acesso a dados no Repository; erros de negócio via `Result<T>`; entrada/saída sempre por DTO.
- **Frontend:** standalone components, serviços HTTP em `core/`, componentes reutilizáveis em `components/`, formatação com Prettier (`.prettierrc`).
- Não commitar segredos (`appsettings.Local.json`, `.env`).

## Licença

[MIT](https://github.com/Gustavsonpy/Gatherly/blob/main/LICENSE).
