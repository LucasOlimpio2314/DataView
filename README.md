# DataView

Aplicação Web desenvolvida com Angular para **cadastro e gestão de pessoas**, permitindo o registro de dados pessoais, antecedentes criminais. O sistema é estruturado como uma **Single Page Application (SPA)** e segue boas práticas de modularização, responsividade e versionamento.

## 📌 Funcionalidades

- Cadastro de pessoas
- Registro de antecedentes
- Upload e gerenciamento de arquivos
- Listagem de registros
- Navegação por rotas
- Interface responsiva

## 🛠️ Tecnologias Utilizadas

- [Angular](https://angular.io/) 15+
- TypeScript
- Angular CLI
- Node.js
- HTML + SCSS
- Visual Studio Code
- Git e GitHub

## 📁 Estrutura do Projeto

```
src/app/
├── components/       # Componentes reutilizáveis (ex: navbar)
├── services/         # Serviços (ex: pessoa.service.ts)
├── pages/            # Páginas do sistema (cadastro, listagem, etc.)
└── app.routes.ts     # Rotas do sistema
```

## 🚀 Como Executar o Projeto

1. **Clone o repositório:**
```bash
git clone https://github.com/LucasOlimpio2314/DataView.git
```

2. **Instale as dependências (front-end e API):**
```bash
npm install
cd backend && npm install && cd ..
```

3. **Configure o banco:** copie `backend/.env.example` para `backend/.env` e preencha usuário e senha do MySQL. O `.env` não vai para o Git.
```bash
cp backend/.env.example backend/.env
```

4. **Execute a API e o front-end:**
```bash
node backend/server.js
```
```bash
ng serve
```

5. **Acesse em:**  
`http://localhost:4200/`

## ✅ Requisitos

- Node.js (v16+ recomendado)
- Angular CLI instalado globalmente

## 🤝 Integrantes do Projeto

- **Karen de Moraes Teixeira** – RA: 924113300  
- **Lucas Barreto Olimpio** – RA: 924100328  
- **Lavínia Alves** – RA: 924112295  
- **Viviane Souza** – RA: 924105503  
- **Ana Lucia Soares de Oliveira** – RA: 324101704  
- **Guilherme da Silva Ferreira** – RA: 924111677  
- **Lucas Souza Monção Silva** – RA: 924111289  
- **Heneique Castro dos Santos** – RA: 924117774  

## 📄 Licença

Este projeto é acadêmico e foi desenvolvido como Trabalho de Conclusão de Curso (TCC) para o curso de **Ciência da Computação** da Universidade Nove de Julho - UNINOVE.

## 🎥 Demonstração

Você pode assistir a um vídeo demonstrativo da aplicação rodando no link abaixo:

👉 [Clique aqui para ver o vídeo no Google Drive](https://drive.google.com/file/d/1LBqdmpUO1yzr8KHqYop6U5zIccoP80P1/view?usp=drive_link)

