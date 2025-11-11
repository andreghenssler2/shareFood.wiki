
## 📌 Problema

O desperdício de alimentos é um dos maiores desafios sociais e ambientais da atualidade. Todos os dias, toneladas de alimentos em bom estado são descartadas, enquanto milhares de pessoas passam fome.  
Além disso, muitas ONGs e instituições têm dificuldade em **gerenciar doações**, **controlar entregas** e **manter a comunicação com parceiros** e voluntários de forma eficiente.

O projeto **ShareFood** busca resolver essa lacuna ao criar uma plataforma digital simples, moderna e acessível, que conecte **doadores, parceiros e ONGs**, promovendo o reaproveitamento de alimentos e a solidariedade.

---

## 💡 Justificativa

A fome e o desperdício caminham lado a lado: enquanto há sobra em alguns lugares, há escassez em outros.  
Com o uso da tecnologia, é possível criar **pontes entre quem pode doar e quem precisa receber**, tornando o processo de doação mais ágil, transparente e organizado.  

O **ShareFood** surge para:
- Reduzir o desperdício de alimentos.
- Facilitar o gerenciamento de doações.
- Promover responsabilidade social e sustentabilidade.
- Integrar ONGs e parceiros em uma rede colaborativa.

---

## 🎯 Objetivos

### 🎯 Objetivo Geral
Desenvolver um aplicativo mobile que conecte doadores (parceiros) e ONGs para o gerenciamento e controle de doações de alimentos.

### 🎯 Objetivos Específicos
- Criar um sistema de **cadastro e autenticação de usuários (ONGs e parceiros)**.  
- Permitir o **registro de alimentos doados** com informações como nome, marca, validade e quantidade.  
- Disponibilizar uma área onde as ONGs possam **visualizar, aceitar ou recusar doações**.  
- Manter um **histórico de doações realizadas**.  
- Facilitar a **comunicação e interação** entre ONGs e parceiros.  
- Implementar **filtros e buscas** para agilizar a navegação.  
- Permitir o **gerenciamento de perfil e dados institucionais**.  

---

## 🔍 Trabalhos Similares

Existem plataformas que também buscam conectar doadores e instituições, mas o **ShareFood** se diferencia pela simplicidade, foco em acessibilidade e integração com Firebase:

- **Mesa Brasil (SESC)** – Programa nacional de combate ao desperdício de alimentos.  
- **Banco de Alimentos** – Organização que arrecada e distribui alimentos a entidades sociais.  
- **Food Rescue US** – Aplicativo americano que conecta doadores a voluntários para entrega.  

O ShareFood traz uma **solução local e digital**, fácil de adotar por ONGs regionais e pequenos comerciantes.

---

## 📱 Instruções de Uso e Navegação

### 🔐 Acesso e Autenticação
- Ao abrir o app, o usuário escolhe se deseja **entrar ou se cadastrar**.
- O login é realizado com **email e senha** (Firebase Authentication).
- Há opção de **recuperar senha** caso o usuário a esqueça.

### 🧑‍🤝‍🧑 Perfis de Usuário
O aplicativo possui dois perfis principais:
1. **Parceiro (Doador)** – Cadastra alimentos e gerencia suas doações.
2. **ONG (Receptor)** – Visualiza e aceita/recusa doações disponíveis.

### 🍞 Funcionalidades Principais

#### Para Parceiros:
- Cadastrar alimentos com:
  - Nome, descrição, marca, validade e quantidade.
- Visualizar lista de doações enviadas.
- Acompanhar o status (pendente, aceita, recusada).

#### Para ONGs:
- Listar todas as doações disponíveis.
- Visualizar detalhes de cada doação.
- Aceitar ou recusar doações.
- Consultar histórico de doações recebidas.
- Gerenciar perfil da instituição.

### 🧭 Navegação
- **Menu lateral (Drawer)** com atalhos para:
  - Perfil  
  - Doações  
  - Parceiros  
  - Histórico de doações recebidas  
  - Sair  

- **Botões principais** facilitam o fluxo entre telas, sempre com foco em clareza e simplicidade.

---

## ⚙️ Tecnologias Utilizadas

- **Flutter** – Interface mobile moderna e responsiva.  
- **Firebase Authentication** – Autenticação segura de usuários.  
- **Firebase Firestore** – Armazenamento em nuvem em tempo real.  
- **Firebase Storage** – Armazenamento de imagens (se houver).  
- **Dart** – Linguagem principal de desenvolvimento.  

---

## Baixe o APP
[[text](https://sharefoodfaccat.web.app/download.html)](https://sharefoodfaccat.web.app/download.html)

## 🧑‍💻 Como Rodar o Projeto

1. **Clone o repositório**
   ```bash
   git clone https://github.com/andreghenssler2/sharefood.git
   cd sharefood
   ```

2. **Instale as dependências**
   ```bash
   flutter pub get
   ```

3. **Configure o Firebase**
   - Adicione o arquivo `google-services.json` (Android) ou `GoogleService-Info.plist` (iOS) conforme seu projeto no Firebase.

4. **Execute o app**
   ```bash
   flutter run
   ```

---

## 🤝 Contribuição

Quer ajudar o projeto?  
1. Faça um fork.  
2. Crie uma branch:  
   ```bash
   git checkout -b minha-feature
   ```
3. Faça suas alterações e commit:  
   ```bash
   git commit -m "Adiciona nova funcionalidade"
   ```


4. Envie um Pull Request.

---

## 🏆 Equipe

Projeto desenvolvido por estudantes e colaboradores do **ShareFood**, com o objetivo de promover solidariedade e sustentabilidade através da tecnologia.

---

## 📚 Resumo Geral (para Wiki)

O **ShareFood** é um aplicativo desenvolvido em **Flutter** integrado ao **Firebase**, com o propósito de conectar doadores e ONGs para facilitar a doação de alimentos.  
Ele oferece autenticação de usuários, cadastro de doações, histórico, filtros, e navegação intuitiva via menu lateral.  

Com o ShareFood, buscamos unir tecnologia e empatia para combater o desperdício e a fome.

---

## 🔗 Repositório Oficial

👉 [https://github.com/andreghenssler2/sharefood](https://github.com/andreghenssler2/sharefood)