# Introdução

## 1.1 Finalidade
Este documento possui como finalidade a elucidação das questões relacionadas à implementação arquitetural do projeto Controle das Chaves, desenvolvido nas disciplinas de Análise e Projeto de Sistemas, que possui como cliente principal a diretoria da escola.

## 1.2 Escopo
Este artefato documenta assuntos relacionados a visões de casos de uso e de lógica do projeto.

# 2. Visão dos Casos de Uso
![Captura de tela de 2024-08-27 13-38-09](https://github.com/user-attachments/assets/8c43d0ec-5114-48e9-9f6d-8774d1d48d5b)

## 2.1 Atores de Casos de Uso
| Ator      | Descrição                                                                 |
|-----------|---------------------------------------------------------------------------|
| Usuário   | É o perfil comum de acesso ao sistema: alunos e terceirizados.             |
| Servidor  | Docentes e Técnicos Administrativos.                                        |
| Vigilante | Perfil responsável por gerenciar posse das chaves.                          |
CruzSthefanny
## 2.2 Descrições de Casos de Uso
| Caso de Uso                | Descrição                                                         |
|----------------------------|-------------------------------------------------------------------|
| Autorizar a posse da chave | Conceder permissão para que alguém tenha as chaves.                |
| Solicitar autorização      | Pedir autorização para pegar as chaves.                            |
| Transferir posse da chave  | Requisitar a mudança de posse das chaves.                          |
| Cadastrar posse da chave   | Anotar a data e hora em que uma chave foi entregue.                |
| Retirar posse da chave     | Finalizar o cadastro e registrar a retirada.                      |
| Consultar posse das chaves | Identificar o usuário que está com a posse das chaves.             |
| Manter posse das chaves    | Incluir, remover ou atualizar informações sobre a posse das chaves.|

# 3. Visão Lógica
![sthe2 (1)](https://github.com/user-attachments/assets/11d1a310-52d0-448e-a683-6ef43d8fc6cf)


## 3.1 Classe

## 3.2 Colaboração entre Classes
O objetivo deste tópico é apresentarCruzSthefanny as principais colaborações entre as classes para executar suas funções dentro do sistema.

### 3.2.1 Cartão
![Captura de tela de 2024-08-20 16-13-36](https://github.com/user-attachments/assets/ea4e151f-30d6-48c5-a9c8-e79a6a26f320)


| Responder | Encaminhar |
|-----------|------------|

### 3.2.2 Lógica das Responsabilidades 
**Classe**: Posse
**Responsabilidade**: cadastrar() - Cadastrar  a posse de uma chave
para um usuário.CruzSthefanny
- Verificar se o usuário(matrícula) existe.
- Criar objeto usuário
- Verificar  se a chave(código) existe.
- Criar Objetivo usuário
- Verificar se a chave  está disponível.
- Verificar se o usuário tem autorização
- Add data de entrega da chave.
- mudar a chave para indisponível.

CruzSthefanny
** Responsabilidade**: devolver() - Retirar a posse da chave de  um usuario.
- pesquisar  a posse da chave.
- data e hora da devolução da chave.
- mudar a status da posse da chave para disponível
- pesquisar quem autorizou a posse da chave.
- se a chave existe.

-