# SprintFinal_BackEnd: Maique Barber

## 1. Descrição do projeto

O Maique Barber é um sistema de agendamento para barbearia. O cliente cria uma conta, escolhe um serviço e reserva um horário. O barbeiro acompanha a agenda e gerencia serviços, preços, expediente e folgas.

## 2. Tecnologias utilizadas

- **Back-end:** C# e ASP.NET Core (.NET 10).
- **Banco de dados:** PostgreSQL.
- **Autenticação e documentação da API:** JWT e Swagger.
- **Front-end:** Angular.
- **Hospedagem:** Firebase Hosting (front-end), Render (API) e Supabase (PostgreSQL).

## 3. Instruções de execução

Para testar a API localmente, instale o .NET SDK 10 e o PostgreSQL 16 ou superior. O Angular não é necessário para testar pelo Swagger.

1. Clone o repositório:
   ```bash
   git clone https://github.com/NestorGabriel0726/SprintFinal_BackEnd.git
   cd SprintFinal_BackEnd/api/MaiqueBarber.Api
   ```
2. Crie um banco PostgreSQL local vazio, de uso exclusivo para teste. Ajuste a conexão `ConnectionStrings:Barber` em `appsettings.Development.json` para apontar para esse banco, usando um usuário com permissão para criar as tabelas. Não use dados nem credenciais de produção.
3. Execute `dotnet run --launch-profile http`. As migrations são aplicadas automaticamente na inicialização.
4. Abra [http://127.0.0.1:5080/swagger](http://127.0.0.1:5080/swagger). Para testar rotas protegidas, faça login com a conta fictícia de cliente do ambiente local, `cliente.demo@maique.barber` / `Demo@123456`, e informe o token retornado em **Authorize**.

## 4. Endpoints da API

- `POST /api/auth/register`: cadastra uma conta de cliente.
- `POST /api/auth/login`: autentica o usuário e retorna um token JWT.
- `GET /api/servicos`: lista os serviços disponíveis para agendamento.
- `PUT /api/clientes/me`: atualiza o nome e o telefone do próprio perfil.
- `POST /api/agendamentos`: cria uma reserva para o cliente autenticado.
- `DELETE /api/agendamentos/{id}`: cancela uma reserva sem apagá-la do histórico.
