# Documento de Fluxo de Trabalho - GitFlow Equipe Sistemas Tracker

## Objetivo
Este documento define o fluxo de trabalho que será adotado pela equipe para organização, versionamento e controle de qualidade do código-fonte nos repositórios da **Equipe Sistemas Tracker**.  

Nosso GitFlow é baseado em boas práticas de mercado, mas adaptado para as necessidades do time e dos projetos.

---

## Estrutura de Branchs

### Branchs principais
- **`main/master`**
  - Fonte primária do código.
  - Nunca recebe commits diretos.
  - Serve como “linha base” para criar novas branchs.
  - Utilizada para resetar ou recriar branchs (`develop`, `producao`) em caso de problemas.
  - Toda PR que chega nesta branch **precisa de aprovação do **Tech Lead** ou **dentro do Grupo de Aprovação**.

- **`develop`**
  - Ambiente de homologação.
  - Recebe apenas PRs aprovadas.
  - Contém o código pronto para testes internos antes de ir para produção.

- **`producao`**
  - Ambiente de produção.
  - Sempre contém a versão ativa em produção.
  - Atualizada apenas por PRs aprovadas a partir de `main/master`.

- **`producao_bkp`**
  - Cópia da versão anterior em produção.
  - Utilizada como rollback rápido em caso de problemas.
  - Atualizada a cada deploy em produção.

---

## Criação de Branchs

### Prefixos obrigatórios
- **`feat/descricao-breve`**
  - Para novas funcionalidades ou implementações.
- **`bugfix/descricao-breve`**
  - Para pequenas correções ou ajustes.

### Regras de nomenclatura
- Sempre utilizar letras minúsculas.
- Palavras separadas por hífen (`-`).
- Exemplo: `feat/login-social-google`, `bugfix/corrige-layout-header`.

### Contextos maiores
- Quando um projeto ou grande feature precisar de múltiplas branchs, criar uma branch principal de contexto:
  - Exemplo: `feat/projeto-x`
  - Sub-branchs: `feat/projeto-x/front`, `feat/projeto-x/api`.

---

## Pull Requests (PRs)

### Regras gerais
- **Ninguém faz merge direto.**  
  Todos os merges são feitos via PR.
- PRs devem conter **descrição clara** do que foi alterado.
- Pelo menos **1 aprovação obrigatória** antes do merge.

### Origem das PRs
- Apenas **`feat/*`**, **`bugfix/*`** ou branchs de **contexto** podem abrir PRs.
- Essas branchs podem abrir PR apenas para:
  - `develop`
  - `main/master`

### Resumo
- Toda PR para `main/master` **precisa de aprovação do Tech Lead** ou **dentro do Grupo de Aprovação**.
- Apenas branchs `main/master ou producao_bkp` podem abrir PR para `producao`.
- `develop`, `main/master` e `producao` só podem receber código via PR aprovada.
- `producao_bkp` é atualizada manualmente (backup da versão anterior ao deploy).

---

## Fluxo de Trabalho

1. Criar branch a partir de `main/master`:
   
   ```bash
   git checkout main
   git pull origin main
   git checkout -b feat/nome-da-feature
   ```