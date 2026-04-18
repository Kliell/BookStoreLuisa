# BookStoreLuisa
## 🛠️ Conceitos Fundamentais do Projeto

Nesta seção, detalhamos as tecnologias e padrões de arquitetura adotados para garantir a escalabilidade e segurança da aplicação.

### 1. Middleware no Express.js
No framework **Express**, um **Middleware** é uma função que intercepta o ciclo de vida de uma requisição HTTP. Ela atua entre o recebimento do pedido pelo servidor e a entrega da resposta final ao cliente.

* **Por que é vital para Mobile?** Aplicativos móveis (iOS/Android) comunicam-se predominantemente via **JSON**. Por padrão, o Node.js não interpreta o corpo dessas requisições. 
* **A Solução:** Utilizamos middlewares como o `express.json()`. Ele analisa o corpo da requisição (*body-parsing*) e transforma os dados brutos em um objeto JavaScript acessível via `req.body`, permitindo que o servidor entenda o que o aplicativo enviou.


### 2. NoSQL vs. SQL (Caso: Catálogo de Livros)
A escolha por um banco de dados **NoSQL orientado a documentos** (como MongoDB) em vez de um **SQL tradicional** (como PostgreSQL) baseia-se na flexibilidade do esquema:

* **Flexibilidade de Estrutura:** Em um catálogo de livros, novos campos podem surgir frequentemente (ex: novos formatos de mídia, metadados específicos de editoras). No NoSQL, não é necessário realizar migrações complexas de tabelas; cada "documento" de livro pode ter uma estrutura própria.
* **Escalabilidade:** Bancos NoSQL lidam melhor com o crescimento horizontal, facilitando a expansão conforme o volume de buscas por títulos aumenta.
* **Agilidade:** Permite alterações constantes na estrutura de dados sem interromper o funcionamento do sistema (*downtime*).


### 3. Segurança com Hashing (bcryptjs)
Para a proteção de credenciais, implementamos o **Hashing** através da biblioteca `bcryptjs`. Diferente da criptografia (que pode ser revertida), o hash é uma função de via única.

* **Proteção contra Vazamentos:** Se o banco de dados for comprometido, o invasor encontrará apenas sequências aleatórias de caracteres (hashes). É computacionalmente impossível transformar o hash de volta na senha original.
* **Salting:** O `bcryptjs` adiciona um valor aleatório (salt) antes de gerar o hash, o que impede ataques de "Rainbow Tables" (tabelas de senhas comuns pré-computadas).


### 4. Gestão de Ambiente (.env e dotenv)
O arquivo `.env` e o pacote `dotenv` são pilares de segurança e boas práticas de desenvolvimento (Twelve-Factor App).

* **Importância Técnica:** Permite que o projeto utilize diferentes configurações para ambientes de **Desenvolvimento**, **Teste** e **Produção** sem alterar o código-fonte.
* **Segurança (GitHub):** O arquivo `.env` contém dados sensíveis como chaves de API, segredos de tokens JWT e URLs de conexão com o banco de dados. Ele **nunca** é enviado ao GitHub (via `.gitignore`), evitando a exposição de segredos para terceiros.
* **Implantação:** Em produção, essas variáveis são configuradas diretamente na plataforma de hospedagem, garantindo que o código permaneça seguro e funcional.


## 🔄 Workflow de Cadastro (Signup)

Este projeto segue um fluxo de dados estruturado entre o **Frontend (Mobile)** e o **Backend (API + Banco de Dados)** para garantir que as informações do usuário sejam processadas e armazenadas com segurança.

### 1. Captura e Validação no Frontend (React Native)
O processo começa quando o usuário interage com o formulário de cadastro:
* **Coleta de Dados:** O estado do componente (via `useState`) armazena `username`, `email` e `password`.
* **Validação de Interface:** O aplicativo verifica se o e-mail possui um formato válido e se a senha atende aos requisitos mínimos de segurança antes de disparar a rede.
* **Envio da Requisição:** O app utiliza a biblioteca **Axios** ou a API **Fetch** para enviar um objeto JSON via método `POST` para o endpoint `/signup` da API.

### 2. Recebimento e Parsing (Express Middleware)
Quando a requisição atinge o servidor Node.js:
* **Middleware de Body-Parsing:** O middleware `express.json()` entra em ação. Ele intercepta o fluxo de dados brutos e converte o corpo da requisição em um objeto JavaScript acessível através de `req.body`.
* **Verificação de Existência:** O servidor consulta o banco de dados para garantir que o `email` ou `username` fornecidos ainda não estão registrados.

### 3. Segurança de Dados (Hashing com bcryptjs)
Antes de salvar qualquer informação sensível:
* **Geração de Salt:** O servidor gera um "salt" aleatório.
* **Criptografia:** A senha em texto puro é processada pelo `bcryptjs`, resultando em um **hash único**. A senha original nunca é armazenada no banco de dados.

### 4. Persistência no Banco de Dados (MongoDB)
Com os dados validados e a senha protegida:
* **Criação do Documento:** O **Mongoose** (ODM) organiza os dados de acordo com o Schema definido e envia para o MongoDB.
* **Armazenamento Flexível:** O MongoDB salva o usuário como um documento JSON-like (BSON), atribuindo automaticamente um `_id` único para o registro.

### 5. Resposta ao Cliente
* **Sucesso:** O servidor retorna um status HTTP `201 (Created)`. Geralmente, um token **JWT** é gerado e enviado de volta para que o usuário seja autenticado imediatamente.
* **Feedback Visual:** O React Native recebe a confirmação, limpa os campos de entrada e redireciona o usuário para a tela principal (Dashboard/Home).


### 📊 Resumo do Fluxo Técnico

| Etapa | Responsável | Ação Principal |
| :--- | :--- | :--- |
| **Input** | React Native | Captura e validação básica do formulário. |
| **Transporte** | HTTP/JSON | Envio dos dados via `POST`. |
| **Tratamento** | Express Middleware | `express.json()` para ler os dados no servidor. |
| **Segurança** | bcryptjs | Transformação da senha em um hash seguro. |
| **Persistência** | MongoDB | Gravação definitiva do usuário no banco de dados. |


## 🧪 Validação de Dados e Constraints no Postman

O **Postman** funciona como uma primeira linha de defesa no desenvolvimento de APIs. Ele permite simular o comportamento de um aplicativo **React Native** e testar se as regras de integridade do servidor estão sólidas antes mesmo da interface mobile estar pronta.

### 1. Tipos de Dados: A Base da Comunicação
Ao configurar uma requisição no Postman, definimos explicitamente a estrutura dos dados (JSON). A API deve ser capaz de validar se o que está recebendo corresponde ao esperado:
* **String:** Para textos (nome, e-mail).
* **Number:** Para valores numéricos (idade, preço).
* **Boolean:** Para estados (ativo/inativo).

**Importância:** Se o React Native enviar uma `string` em um campo que deveria ser `integer`, o Postman ajuda a garantir que o backend rejeite essa entrada com um erro claro, evitando que dados corrompidos cheguem ao banco de dados.

### 2. Constraints (Restrições) como Regras de Negócio
As **Constraints** são regras aplicadas para garantir a lógica e a segurança dos dados. Através do Postman, testamos como a API reage a violações dessas restrições:

* **Check Constraints (Ex: Idade Negativa):** Validamos se o backend impede o cadastro de valores ilógicos, como uma idade de `-5`. O teste garante que o servidor retorne um erro `400 Bad Request`.
* **Unique Constraints (Ex: E-mail Duplicado):** Testamos se o sistema bloqueia a criação de dois usuários com o mesmo e-mail, garantindo a unicidade das contas.
* **Not Null / Required:** Verificamos se a ausência de campos obrigatórios (como a senha no signup) é detectada e interrompida imediatamente.

### 3. Por que isso é vital para o React Native?
Diferente de um navegador, um aplicativo mobile pode sofrer **crashes** ou comportamentos imprevistos se receber dados inconsistentes da API. 

> **A lógica é simples:** Se o Postman "quebrar" a API com um dado inválido, o desenvolvedor pode corrigir o erro no backend antes que o problema chegue ao usuário final no celular. Isso garante que o estado do aplicativo (Redux/Context API) permaneça sempre íntegro e previsível.
