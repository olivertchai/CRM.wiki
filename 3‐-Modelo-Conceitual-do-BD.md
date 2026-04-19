# Sobre o Modelo do Banco
#### [Link do Modelo Conceitual do BD](https://dbdiagram.io/d/Copy-of-Copy-of-Copy-of-Untitled-Diagram-69e52335a5db712fe58e689a)

#### [Link do vídeo](https://youtu.be/DoJeoq80uCA)

Este banco de dados foi projetado com uma arquitetura que utiliza uma estrutura relacional que organiza as informações de maneira lógica e estruturada da seguinte maneira: 
* O bd guarda as informações criadas das campanhas e de quem a criou, e tamém salva as informações durante o seu período de monitoramenta da divulgação.
* Guarda as informações dos usuários do sistema, como também o seu cargo.
* Guarda os dados dos clientes que vai ser base de segmentação de perfis de possíveis leads para a divulgação da campanha.

### campaigns: 
* Tabela que guardará cada registro e responsável por ser a base de informações que utilizaremos para retornar os resultados de performance de cada campanha.

### campaigns_profiles: 
* Tabela que representa a relação de N:N das tabelas de perfis de leads e campanhas, já que uma campanha pode estar associado a mais de um perfil e um perfil pode estar associado a mais de uma campanha.

### profile_leads: 
* Tabela que armazena os tipos de perfis leads, esse perfil de lead criado será definido pelo próprio usuário, com uma série de critérios pertinentes para a campanha destinada, como: faixa etária, gênero, histórico de compras, visitas na loja.

### users: 
* Armazena os dados dos usuários que interagem com o sistema. Cada usuário está associado a uma entidade e possui um cargo (role) específico — admin, marketing manager — que define seu nível de permissão.

### clients: 
* Tabela reposnsável por guardar as informações dos clientes do BD da empresa para geração a geração de leads e coleta de dados para os resultados da tela de performance da campanha.

### address: 
* Funciona como uma extensão da tabela de clientes, permitindo guardar de maneira mais organizada as informações como de endereço dos clientes.

### purchase_history: 
* Funciona como uma extensão da tabela de clientes, permitindo guardar de maneira mais organizada as informações como do histórico de compra dos clientes.

# Análise de Relacionamentos e Cardinalidade
A cardinalidade define "quantos" registros de uma tabela podem se relacionar com "quantos" de outra. Usamos a notação (1) para "um" e (N) para "muitos".

### campaigns ↔️ profile_leads
* Cardinalidade: N:N (Muitos para Muitos)

* Descrição: Muitas campanhas (N) pode estar associada a (N) perfis e vice e versa.

### campaigns ↔️ users
* Cardinalidade: 1:N (Um para Muitos)

* Descrição: Uma campanha pode estar associada a (N) Usuários.

### clients ↔️ profile_leads
* Cardinalidade: 1:N (Um para Muitos)

* Descrição: Um cliente (1) pode estar associada (N) perfis de leads.

### clients ↔️ address
* Cardinalidade: 1:1 (Um para Um)
* Descrição: Uma cliente (1) pode estar associado a (1) endereço.

### clients ↔️ purchase_history
* Cardinalidade: 1:1 (Um para Um)
* Descrição: Uma cliente (1) pode estar associado a (1) historico de compras.


## Database Diagram

```mermaid
erDiagram
	campaigns_profiles }o--|| profiles_leads : references
	campaigns_profiles }o--|| campaigns : references
	campaigns }o--|| users : references
	clients }o--|| address : references
	clients ||--|| purchases_history : references
	clients_profiles }o--|| clients : references
	clients_profiles }o--|| profiles_leads : references
	leads_monitoring }o--|| campaigns : references
	leads_monitoring }o--|| clients : references
	sales }o--|| products : references
	sales }o--|| campaigns : references
	sales }o--|| clients : references
	sales ||--|| purchases_history : references
	purchases_history }o--|| sales : references

	profiles_leads {
		SERIAL id
		VARCHAR(255) name
		TEXT description
		INTEGER age_group
		INTEGER purchase_history
	}

	campaigns {
		SERIAL id
		VARCHAR(255) title
		TEXT description
		DATE start_date
		DATE final_date
		VARCHAR(255) category
		INTEGER number_sales_made
		INTEGER financial_revenue
		INTEGER cost_price
		VARCHAR(255) path_image
		INTEGER user_id
	}

	campaigns_profiles {
		SERIAL id
		INTEGER campaign_id
		INTEGER profile_lead_id
	}

	purchases_history {
		SERIAL id
		INTEGER total_purchase
		INTEGER average_purchase
		DATE last_purchase
		INTEGER sale
	}

	users {
		SERIAL id
		VARCHAR(255) name
		VARCHAR(255) email
		GENDER gender
		ROLES role
		VARCHAR(255) hash_password
	}

	clients {
		SERIAL id
		VARCHAR(255) name
		VARCHAR(255) email
		VARCHAR(255) telephone
		GENDER gender
		DATE birth
		VARCHAR(255) marital_status
		INTEGER address_id
		INTEGER purchase_history_id
	}

	address {
		SERIAL id
		VARCHAR(255) street
		VARCHAR(255) neighborhood
		VARCHAR(255) city
		VARCHAR(255) state
	}

	leads_monitoring {
		SERIAL id
		VARCHAR(255) telephone
		INTEGER campaign_id
		INTEGER client_id
		STATUS status
		DATE conversion_date
	}

	clients_profiles {
		SERIAL id
		INTEGER profile_lead_id
		INTEGER client_id
	}

	products {
		SERIAL id
		VARCHAR(255) name
		INTEGER price
	}

	sales {
		SERIAL id
		DATE sale_date
		INTEGER amount
		INTEGER product_id
		INTEGER campaign_id
		INTEGER client_id
	}
```
