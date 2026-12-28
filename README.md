<p align="center">
  <img src="src/assets/images/devlingo-char.png" alt="Mascote do Devlingo" width="140">
</p>
 
<h1 align="center">Devlingo</h1>
 
<p align="center">
  Lições curtas de programação em formato de trilha, no estilo do Duolingo.<br>
  Protótipo de front-end feito com React e TypeScript.
</p>
 
<p align="center">
  <img alt="React 19" src="https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black">
  <img alt="TypeScript 5.9" src="https://img.shields.io/badge/TypeScript-5.9-3178C6?logo=typescript&logoColor=white">
  <img alt="Vite 7" src="https://img.shields.io/badge/Vite-7-646CFF?logo=vite&logoColor=white">
  <img alt="Tailwind CSS 4" src="https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white">
  <img alt="Status: protótipo" src="https://img.shields.io/badge/status-protótipo-orange">
</p>
 
## Sobre
 
O Devlingo é um projeto de estudo que leva a ideia de trilha, XP e lições rápidas para o ensino de JavaScript. O foco até aqui foi a interface e a navegação. **Não há back-end:** as lições são dados locais e o login é simulado.
 
## O que já funciona
 
- Tela de abertura animada e trilha com cinco unidades
- Modal para escolher a lição da unidade
- Tela de lição com pergunta de múltipla escolha, lida pelo id na URL
- Rotas protegidas, que redirecionam para o login
- Sessão simulada, mantida no `localStorage`
 
O conteúdo tem 5 lições e 14 perguntas sobre variáveis, funções, arrays, objetos e condicionais.
 
## Limitações atuais
 
- **Login de demonstração:** qualquer e-mail e senha entram, e a senha não é verificada. Não use uma senha real.
- O formulário de cadastro ainda não cria conta.
- Só a primeira unidade está liberada na trilha.
- Cada lição mostra apenas a primeira pergunta.
- O botão "Verificar" ainda não mostra se a resposta está certa.
- As telas de sucesso e de falha existem, mas não estão ligadas ao fluxo da lição.
- XP, vidas e progresso ainda não mudam.
- `npm run build` e `npm run lint` ainda acusam erros de tipo e variáveis sem uso. O modo de desenvolvimento funciona.
 
## Tecnologias
 
| Camada | Tecnologia |
| --- | --- |
| Interface | React 19 e Tailwind CSS 4 |
| Linguagem | TypeScript |
| Rotas | React Router 7 |
| Estado | Context API e hooks próprios |
| Ícones | Lucide e React Icons |
| Build e lint | Vite 7 e ESLint 9 |
 
## Como rodar
 
Você precisa do [Node.js](https://nodejs.org) 22.12 ou mais recente.
 
```bash
git clone https://github.com/EdineiMZ/Devlingo.git
cd Devlingo
npm install
npm run dev
```
 
Abra o endereço mostrado no terminal, normalmente `http://localhost:5173`, e entre com um e-mail e uma senha quaisquer.
 
| Comando | O que faz |
| --- | --- |
| `npm run dev` | Inicia o servidor de desenvolvimento |
| `npm run build` | Confere os tipos e gera a versão de produção |
| `npm run lint` | Roda o ESLint |
| `npm run preview` | Serve localmente a versão de produção |
 
## Estrutura
 
```text
src/
├── assets/       imagens e estilos
├── components/   trilha, modal, cabeçalho e rota protegida
├── contexts/     autenticação simulada
├── hooks/        perfil do usuário
├── mocks/        lições e perguntas
└── pages/        login, cadastro, início, lição e resultado
```
 
Para criar uma lição, adicione um item em `src/mocks/lessonsData.ts`.
 
## Próximos passos
 
- [ ] Percorrer todas as perguntas da lição
- [ ] Mostrar o resultado e a explicação de cada resposta
- [ ] Ligar vidas, XP e telas de resultado ao desempenho
- [ ] Liberar as unidades conforme o progresso
- [ ] Trocar o login simulado por autenticação real
- [ ] Adicionar testes
 
## Autor
 
Feito por [Edinei Zanol](https://github.com/EdineiMZ).
 
Projeto de estudo, sem vínculo com o Duolingo.
