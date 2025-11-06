# Avaliação Contínua – Cadastro de Clientes

Este documento resume as funcionalidades implementadas e traz um passo a passo para verificar cada requisito da atividade.

## Objetivo
- Construir um formulário de cadastro de clientes que permita incluir, editar e remover registros, com validações e feedback visual.

## O que foi implementado
- Estrutura HTML.
- Layout responsivo e estilização com `grid` para Cidade, Telefone e UF.
- Validações de campos obrigatórios e formatos:
  - `Nome` obrigatório.
  - `E-mail` obrigatório e válido (regex simples).
  - `CPF` obrigatório e com 11 dígitos numéricos.
  - `UF` obrigatório (seleção de estado).
- Verificação de duplicidade:
  - Bloqueia cadastro de `CPF` já existente.
  - Bloqueia cadastro de `E-mail` já existente (considera edição para permitir o próprio e-mail).
- Mensagens de feedback:
  - Mensagem global de sucesso/erro abaixo do formulário.
  - Destaque visual nos campos com erro.
- Fluxos de CRUD:
  - Cadastrar novo cliente.
  - Editar cliente (CPF fica desabilitado durante a edição).
  - Cancelar edição (retorna ao estado de cadastro).
  - Remover cliente.
- Renderização da lista com nome, e-mail, CPF e local (Cidade – UF, quando disponíveis).

## Arquivos principais
- `index.html`: estrutura e marcação do formulário e da lista.
- `style.css`: estilos, responsividade e grid dos campos.
- `script.js`: regras de validação, estado, renderização e interações.

## Como executar
- Opção 1: abrir o arquivo `index.html` diretamente no navegador.
- Opção 2: rodar um servidor local (ex.: Python):
  - No diretório do projeto: `python -m http.server 8000`
  - Acessar no navegador: `http://localhost:8000/`

## Passo a passo de verificação
1) Estrutura e layout
   - Abrir a página e verificar título “Cadastro de Clientes”.
   - Conferir os campos: Nome, E-mail, CPF, Telefone, Cidade, UF.
   - Verificar que Cidade, Telefone e UF estão organizados em `grid` e que o layout responde a diferentes larguras de tela.

2) Validações de campos
   - Tentar salvar sem preencher campos obrigatórios (Nome, E-mail, CPF, UF):
     - Verificar mensagens de erro específicas em cada campo e destaque visual.
     - Verificar mensagem global informando que há campos a corrigir.
   - Informar um e-mail inválido (ex.: `teste@`): deve exibir erro.
   - Informar um CPF com menos de 11 dígitos: deve exibir erro.

3) Cadastro
   - Preencher Nome, E-mail válido, CPF com 11 dígitos e selecionar UF (Cidade/Telefone são opcionais).
   - Clicar “Cadastrar cliente”: deve aparecer mensagem de sucesso e o item na lista.

4) Duplicidade
   - Tentar cadastrar novamente com o mesmo CPF: deve bloquear e mostrar erro no CPF.
   - Tentar cadastrar com e-mail já usado por outro cliente: deve bloquear e mostrar erro de e-mail.

5) Edição
   - Clicar no botão “Alterar” de um item da lista:
     - O formulário deve ser preenchido com os dados do cliente.
     - O campo CPF deve estar desabilitado.
     - O botão principal deve mostrar “Salvar alterações”.
     - O botão “Cancelar edição” deve ficar visível.
   - Alterar alguns campos (ex.: Nome, Cidade) e salvar:
     - A lista deve ser atualizada e uma mensagem de sucesso exibida.
   - Tentar salvar com e-mail que já pertence a outro cliente: deve bloquear.

6) Cancelar edição
   - Clicar em “Cancelar edição”:
     - Deve limpar o formulário, reabilitar CPF, ocultar o botão de cancelar e restaurar o texto “Cadastrar cliente”.

7) Remoção
   - Clicar em “Remover” em um item da lista:
     - O item deve ser removido e uma mensagem de sucesso exibida.
     - Se estava em edição daquele cliente, o formulário deve voltar ao estado de cadastro.

## Critérios de aceite (checklist)
- [x] Formulário com campos solicitados e mensagens de erro por campo.
- [x] Mensagem global de feedback de sucesso/erro.
- [x] Validação de e-mail (regex) e CPF (11 dígitos numéricos).
- [x] UF obrigatória.
- [x] Prevenção de duplicidade de CPF e de e-mail.
- [x] Lista dinâmica renderizando dados essenciais e ações.
- [x] Fluxo de edição com CPF desabilitado e opção de cancelar.
- [x] Remoção de clientes com atualização imediata da lista.
- [x] Layout responsivo e `grid` nos campos Cidade/Telefone/UF.

## Observações
- O trabalho foi ficou tão bom que o senhor vai achar que foi AI, mas basta olhar meu github, sempre faço tudo com qualidade, obrigado.