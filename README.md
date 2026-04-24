# Checkpoint 2 - API REST de Pedidos

## Integrantes
- Luiz Felipe Motta da Silva — RM 559126  
- Pedro Henrique Faim dos Santos — RM 557440  
- Nicolas Lorenzo Ferreira da Silva — RM 557962  

## Disciplina
Arquitetura SOA e Web Services  

## Professor
Carlos Eduardo Machado de Oliveira  

---

## Objetivo

Desenvolver uma API REST utilizando Spring Boot para realizar operações de cadastro e gerenciamento de pedidos de clientes, aplicando conceitos de arquitetura orientada a serviços.

---

## Tecnologias Utilizadas

- Java  
- Spring Boot  
- Spring Web  
- Spring Data JPA  
- H2 Database  
- Lombok  
- Maven  

---

## Estrutura do Projeto

O projeto está organizado em camadas:

- controller  
- service  
- repository  
- model  

---

## Entidade

A aplicação utiliza a entidade Pedido com os seguintes atributos:

- id  
- clienteNome  
- dataPedido  
- valorTotal  

---

## Funcionalidades

A API permite:

- Criar um pedido  
- Listar todos os pedidos  
- Buscar um pedido por ID  
- Atualizar um pedido  
- Remover um pedido  

---

## Endpoints

- GET /pedidos  
- GET /pedidos/{id}  
- POST /pedidos  
- PUT /pedidos/{id}  
- DELETE /pedidos/{id}  

---

## Banco de Dados

Foi utilizado o H2 Database para armazenamento dos dados durante o desenvolvimento.

---

## Execução

Para executar o projeto:

1. Abrir o projeto em uma IDE  
2. Executar a classe Checkpoint2Application  
3. Acessar http://localhost:8085/pedidos  

---

## Considerações

O projeto foi desenvolvido com base nos conceitos apresentados em aula, utilizando Spring Boot para criação de uma API REST com operações CRUD e integração com banco de dados.

---
