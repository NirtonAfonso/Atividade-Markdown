# 📚 Sistema de Gerenciamento de Biblioteca Escolar - Jurdan

O **Sistema de Gerenciamento de Biblioteca Escolar** é uma aplicação desenvolvida para facilitar o controle de empréstimos, devoluções e cadastro de livros em uma biblioteca escolar.  
Seu objetivo é otimizar o tempo dos funcionários, reduzir erros manuais e oferecer uma interface simples e intuitiva para alunos e administradores.

---

## 🧭 Índice
- [Sobre o Projeto](sobre-o-projeto)
- [1. Funcionalidades](1-funcionalidades)
- [2 Tecnologias Utilizadas](#2-tecnologias-utilizadas)
- [3. Instalação e Execução](#3-instalação-e-execução)
  - [3.1 Pré-requisitos](#31-pré-requisitos)
  - [3.2 Passo a Passo](#32-passo-a-passo)
- [4. Exemplo do Bloco de Código](#4-exemplo-do-bloco-de-codigo)
- [5. Interatividade](#5-interatividade)
  - [5.1 Próximas Atualizações](#51-proximas-atualizações)
  - [5.2 Repositórios Relacionados](#52-repositorios-relacionados)
  - [5.3 Contribuidores](#53-contribuidores)
- [6. Colaboração](#6-colaboração)
- [7. Lincença](#7-lincenca)
- [8. Contato](#8-contato)
---

🏫 Sobre o Projeto

O sistema foi desenvolvido com foco em organização e acessibilidade dos processos bibliotecários, permitindo que professores, alunos e bibliotecários interajam de forma eficiente. Nosso sistema visa tornar o acesso à leitura mais democrático, mais eficiente e menos burocrático.

Objetivos Principais
- Automatizar o processo de empréstimo e devolução de livros.  
- Manter um registro atualizado do acervo disponível.  
- Facilitar o cadastro e gerenciamento de usuários.  
- Emitir relatórios para controle e tomada de decisões.

Logo: https://cdn.ome.lt/aB8Vhrm3aABm3JW4hQ7h8nmbY-A=/1200x630/smart/extras/conteudos/New_Project_77.jpg
---

## 1. ⚙️ Funcionalidades

- 📖 Cadastro, edição e exclusão de livros  
- 👩‍🎓 Gerenciamento de alunos e funcionários  
- 🔄 Controle de empréstimos e devoluções  
- 📅 Notificações de prazos e atrasos  
- 📊 Geração de relatórios administrativos  

---

## 2. Tecnologias Utilizadas
- **Frontend:** HTML5, CSS3, JavaScript  
- **Backend:** Node.js (Express)  
- **Banco de Dados:** MySQL  
- **Controle de Versão:** Git e GitHub  

---

## 3. 🚀 Instalação e Execução

### 3.1 Pré-requisitos
Antes de começar, você precisará ter instalado em sua máquina:
- [Node.js](https://nodejs.org/)
- [MySQL](https://www.mysql.com/)
- [Git](https://git-scm.com/)

### 3.2 Passo a Passo
1. Clone o repositório;
2. Acesse a pasta de projetos;
3. Instale as dependências;
4. Configure no banco de arquivos .env;
5. Inicie o servidor.

---

## 4. 💻 Exemplo do Bloco de Código

// Exemplo de requisição POST para cadastrar um novo livro
fetch("http://localhost:3000/api/livros", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({
    titulo: "Dom Casmurro",
    autor: "Machado de Assis",
    genero: "Romance",
    ano: 1899
  })
})
  .then(res => res.json())
  .then(data => console.log("📘 Livro cadastrado com sucesso:", data))
  .catch(err => console.error("❌ Erro ao cadastrar livro:", err));

---

## 5. 🌐 Interatividade

### 5.1 ✅ Próximas Atualizações

 Implementar autenticação de usuários;
 Criar painel administrativo;
 Adicionar sistema de notificações por e-mail;
 Implementar modo escuro (dark mode);
 Desenvolver aplicativo mobile;

### 5.2 🔗 Repositórios Relacionados

API da Biblioteca Escolar;
Interface Web da Biblioteca;
App Mobile (em desenvolvimento);

### 5.3 👥 Contribuidores

Agradecimentos especiais aos contribuidores do projeto:
@usuario1 – Desenvolvimento Backend
@usuario2 – Design da Interface e UX
@usuario3 – Documentação e Testes

---

## 6. Colaboração
Contribuições são bem-vindas!
Se você deseja melhorar este projeto:
 - Faça um fork do repositório
 - Crie uma nova branch: git checkout -b minha-feature
 - Faça suas alterações e commit: git commit -m "minha contribuição"
 - Envie um pull request

---
## 7.  Licença
Este projeto está licenciado sob a MIT License

---

## 8. Contato

Caso tenha dúvidas, sugestões ou queira contribuir:

📧 E-mail: jurdan.biblioteca@gmail.com
🌍 Website: https://biblioteca-escolar-jurdan.dev
🐙 GitHub: https://github.com/esthermarins

“Conhecimento só é verdadeiro quando é compartilhado.” ✨
