### Vídeo Explicativo: [link](url)

## Informações da entrega

* Criação de campanhas.
* Listagem por paginação das campanhas.
* Visualização por id da campanha.
* Edição por id da campanha.
* Exclusão por id da campanha.

## PRs da Entrega

* [**[PR #32]** - Feature de autenticação com middlewares](https://github.com/olivertchai/CRM/pull/32)
* [**[PR #33]** - Feature user-admin com area restrita](https://github.com/olivertchai/CRM/pull/33)
* [**[PR #34]** - Atendendo os testes do phpcs e phpstan](https://github.com/olivertchai/CRM/pull/34)
* [**[PR #35]** - Feature página de usuario, acesso somente user admin](https://github.com/olivertchai/CRM/pull/35)
* [**[PR #36]** - Testes para aceitação e Feature para users](https://github.com/olivertchai/CRM/pull/36)

## Dados dos usuários

Para fins de teste e homologação, os seguintes usuários foram pré-configurados no ambiente de desenvolvimento:

| Nome | E-mail | Senha | Cargo |
| :--- | :--- | :--- | :--- |
| **User 1 (Marketing)** | marketing@teste.com | 123456 | `manager_marketing` |
| **User 2 (Admin)** | admin@teste.com | 123456 | `admin` |

---

## Testes
PHPCS
`./run phpcs`

PHPSTAN
`./run phpstan`

codecept
`./run codecept run acceptance tests/Acceptance/CampaignCest.php`
