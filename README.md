# 🔑 Keychain

Sistema de gestão para a **Miguel | Chaveiro & Oficina**: estoque, ordens de serviço, vendas, agendamentos e funcionários, além de uma landing page onde o cliente agenda um horário sem precisar de login.

Projeto em equipe do curso de Análise e Desenvolvimento de Sistemas do **SENAC**.
🎨 [Design no Figma](https://www.figma.com/design/DLm3jYu2W6AoZLsEW20pCA/Sem-t%C3%ADtulo?node-id=0-1&p=f)

## ✨ Funcionalidades

- **Site público:** agendamento online com horários livres e confirmação por e-mail
- **Funcionário:** estoque, ordens de serviço (com anexos), vendas e agendamentos
- **Administrador:** tudo isso, mais gestão de funcionários e métricas
- **Segurança:** login com JWT, senhas com hash e rotas protegidas por perfil

## 🔐 Minha contribuição: autenticação

Desenvolvi o backend do login:

- **Login (`POST /auth/login`):** `AuthController`, `AuthService`, `LoginRequest` e `LoginResponse`. Recebe e-mail e senha, confere a senha com **BCrypt** e devolve um token JWT. Se as credenciais estiverem erradas, responde `401`
- **JWT (`JwtUtil`):** gera e valida o token, assinado com HMAC-SHA. Ele carrega o id, o e-mail e o perfil do usuário e expira em 8 horas
- **`AuthInterceptor` + `WebConfig`:** conferem o token (`Bearer`) em todas as rotas, menos no login e no Swagger, e repassam o perfil do usuário para o Spring Security. Também configuram o CORS para o front
- **`AdminSeeder`:** cria o administrador inicial, com a senha salva em hash BCrypt, na primeira vez que o sistema sobe

Também fiz a primeira versão das **ordens de serviço** no backend: entidades, enums, a criação de ordens e o upload de imagens.

## 🛠️ Tecnologias

**Backend:** Java 21, Spring Boot 3.4, JPA, JJWT, Swagger · **Frontend:** Angular 19 · **Banco:** PostgreSQL · **Infra:** Docker, Caddy, GitHub Actions, Oracle Cloud

## 🚀 Como rodar

```bash
# Backend (API em http://localhost:5432)
cd backend
cp .env.example .env   # preencha banco, JWT_SECRET e dados do admin
./mvnw spring-boot:run

# Frontend (http://localhost:4200)
cd frontend
npm install
npm start
```

Ou tudo com Docker: `cd deploy && docker compose up -d --build`. O guia completo de deploy está em [`deploy/DEPLOY.md`](deploy/DEPLOY.md).

## 👥 Equipe

- [Gabriela Barbosa de Souza](https://github.com/gabrielabds)
- [Arthur Vaz](https://github.com/Arthur-V-C)
- [Leonardo Gonçalves](https://github.com/Leo-gsilva)
- [Murilo Torres](https://github.com/zemurilo)
- [Kevyn Felipe Pereira Nascimento](https://github.com/KevynFelipe)
- [Gabriel Quaresma](https://github.com/GabrielQdaSilva)
