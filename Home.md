Intruções para execução da API Gateway

1. Clonar o Repositório
  * API Gateway
  * https://github.com/gricar/ContactManager.git

2) Clonar o Repositório
  2.1) micro serviço: ContactPersistence
  2.2) https://github.com/gricar/ContactPersistence.git
  2.3) dentro do mesmo diretório da API Gateway na pasta Services

3) Clonar o Repositório
  3.1) micro serviço: CreateContact.API
  3.2) https://github.com/gricar/CreateContact-API.git
  3.3) dentro do mesmo diretório da API Gateway na pasta Services

Gerenciado de Soluções - Modo de Exibição em Pastas (Apenas para entendimento da estrutura dos serviços)
![image](https://github.com/user-attachments/assets/4070ca3f-29c8-49a8-a0c3-f0622a5fb651)


4) Abrir no Visual Studio apenas a API Gateway
  4.1) Iniciar o Docker Compose
  4.2) Aguardar todos os serviços subirem e se conectarem na mesma rede
  4.3) Certificar que foi inicializado o navegador https://localhost:6064 e apresentou a mensagem: "Hello Api Gateway!"

5) Abrir o Postman/Insonmia
  5.1) Realizar as requisições de cada micro serviço
      5.1.1) Create Contact
              - Endereço: https://localhost:6060/api/contacts
	      - Método: POST
              - Body: {
  			"name": "string",
  			"dddCode": number,
  			"phone": "string",
  			"email": "string"
		      }

  5.2) Realizar as requisições via API Gateway
       5.2.1) Rotas
		- https://localhost:6064/create-contact-service/api/contacts

6) RabbitMq
  6.1) Acompanhar as trocas de mensagens
  6.2) http://localhost:15672/

7) SQL Server Management Studio / Azure Data Studio
  7.1) Conectar ao banco de dados
	- host: localhost
