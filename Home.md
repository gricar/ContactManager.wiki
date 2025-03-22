Intruções para execução da API Gateway

# Clonar os Repositórios
1. API Gateway
   - ```https://github.com/gricar/ContactManager.git```

2) Micro serviço: ContactPersistence
   - ```https://github.com/gricar/ContactPersistence.git```
   - dentro do mesmo diretório da API Gateway na pasta Services

3) Micro serviço: CreateContact.API
   - ```https://github.com/gricar/CreateContact-API.git```
   - dentro do mesmo diretório da API Gateway na pasta Services

4) Micro serviço: DeleteContact
   - ```https://github.com/gricar/DeleteContact.git```
   - dentro do mesmo diretório da API Gateway na pasta Services

## Gerenciador de Soluções - Modo de Exibição em Pastas (Apenas para entendimento da estrutura dos serviços)
![image](https://github.com/user-attachments/assets/4070ca3f-29c8-49a8-a0c3-f0622a5fb651)


5) Abrir no Visual Studio apenas a API Gateway
   - Iniciar o Docker Compose
   - Aguardar todos os serviços subirem e se conectarem na mesma rede
   - Certificar que foi inicializado o navegador ```https://localhost:6060``` e apresentou a mensagem: **"Hello Api Gateway!"**

6) Abrir o Postman/Insonmia
   - Realizar as requisições de cada micro serviço
      - Create Contact
          - Endereço: https://localhost:6062/api/contacts
	  - Método: POST
          - Body: ```{
  		     "name": "string",
  		     "dddCode": number,
  		     "phone": "string",
  		     "email": "string"
		  }```

   - Realizar as requisições via API Gateway
       - Rotas
          - ```https://localhost:6064/create-contact-service/api/contacts```
          - ```https://localhost:6064/delete-contact-service/api/contacts/{id}```

7) RabbitMq
   - Acompanhar as trocas de mensagens
   - ```http://localhost:15672```

8) SQL Server Management Studio / Azure Data Studio
  - Conectar ao banco de dados
     - host: ```localhost```
