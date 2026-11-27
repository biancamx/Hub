<div align="center">

# HUB

**Tudo o que você precisa, em um só lugar.**

Portal corporativo que centraliza o acesso aos sistemas e ferramentas da empresa em um carrossel interativo, com favoritos, atalhos pessoais, perfis de acesso, painel administrativo e auditoria. Disponível na web e como aplicativo desktop.

![Next.js](https://img.shields.io/badge/NEXT.JS-16-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/REACT-19-61DAFB?style=for-the-badge&logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TYPESCRIPT-5-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Tailwind](https://img.shields.io/badge/TAILWIND-4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![MongoDB](https://img.shields.io/badge/MONGODB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![Electron](https://img.shields.io/badge/ELECTRON-44-47848F?style=for-the-badge&logo=electron&logoColor=white)

[Acessar demo](https://hub-biancamx.vercel.app/) · [Reportar bug](https://github.com/biancamx/Hub/issues/new) · [Sugerir melhoria](https://github.com/biancamx/Hub/issues/new)

</div>

---

## Sobre

Em empresas com vários sistemas, cada colaborador acaba guardando dezenas de links, logins e pedidos de acesso espalhados. O **Hub Produção** reúne tudo em um só lugar: o colaborador encontra as ferramentas que pode usar, e a administração controla quem entra, em quê, e deixa tudo registrado.

## Demo

🔗 **https://hub-biancamx.vercel.app/**

> O acesso exige login. Para testar, use a conta de demonstração: `usuario@exemplo.com` / `SENHA-DE-DEMO` <!-- crie uma conta demo sem dados reais, ou escreva: "acesso mediante cadastro e aprovação" -->

## Screenshots

| Hub do colaborador | Painel: Sistemas |
| :--: | :--: |
| ![Hub](docs/screenshots/hub.png) | ![Sistemas](docs/screenshots/sistemas.png) |
| **Painel: Usuários** | **Painel: Auditoria e Logs** |
| ![Usuários](docs/screenshots/usuarios.png) | ![Auditoria](docs/screenshots/auditoria.png) |

## Funcionalidades

**Para o colaborador**
- Carrossel de ferramentas com descrição e acesso direto.
- Favoritos e atalhos de sites de uso frequente.
- Solicitação de acesso a sistemas e pedido de redefinição de credenciais.
- Tutorial integrado ao Hub.
- Versão **desktop** (Electron), além do acesso pelo navegador.

**Para a administração (Painel de Controle)**
- **Sistemas:** cadastro, edição e remoção, com busca por título ou URL e status online.
- **Atalhos de sites:** controle de quais botões ficam visíveis para todos os colaboradores.
- **Usuários:** aprovação de cadastros, pedidos de senha, bloqueio, edição e promoção a administrador.
- **Acessos:** fila de chamados com prioridade (média, alta, urgente) e decisão de liberar ou recusar.
- **Auditoria e logs:** eventos filtráveis por nível (`INFO`, `WARN`, `ERROR`), com usuário, IP e data/hora.

## Perfis de acesso

| Perfil | O que pode fazer |
| :-- | :-- |
| **Matriz** | Conta principal. Acesso total e não pode ser removida pelos demais. |
| **Administrador** | Gerencia sistemas, usuários, acessos e consulta a auditoria. |
| **Usuário comum** | Usa o Hub, favorita ferramentas e solicita acessos. |

## Fluxo de liberação de acesso

```mermaid
flowchart LR
    A[Colaborador solicita acesso] --> B[Pedido entra na fila<br/>com prioridade]
    B --> C{Administrador analisa}
    C -->|Aprova| D[Acesso liberado]
    C -->|Recusa| E[Pedido recusado]
    D --> F[(Log de auditoria)]
    E --> F
```

## Tecnologias

| Área | Stack |
| :-- | :-- |
| Framework | Next.js 16 |
| Interface | React 19 · Tailwind CSS 4 |
| Linguagem | TypeScript 5 |
| Banco de dados | MongoDB |
| Desktop | Electron 44 |
| Deploy | Vercel |

## Como rodar localmente

```bash
git clone https://github.com/biancamx/Hub.git
cd Hub
npm install
cp .env.example .env   # preencha as variáveis
npm run dev
```

Acesse `http://localhost:3000`.

## Roadmap

- [ ] Testes automatizados
- [ ] Notificações em tempo real para novos pedidos de acesso
- [ ] Exportação dos logs de auditoria
- [ ] Pipeline de CI/CD

## Autora

**Maria Bianca Moura** · [LinkedIn](https://www.linkedin.com/in/SEU-LINKEDIN/) · [GitHub](https://github.com/biancamx)
