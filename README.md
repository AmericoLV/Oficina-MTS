# Oficina MTS

[![Build](https://github.com/AmericoLV/Oficina-MTS/actions/workflows/build.yml/badge.svg)](https://github.com/AmericoLV/Oficina-MTS/actions/workflows/build.yml)

Sistema de console para gestão de uma oficina mecânica, escrito em Java. Projeto em grupo da disciplina Programação Orientada a Objetos da UFVJM.

O programa cobre o dia a dia da oficina, do login e do cadastro de clientes até as ordens de serviço, as vendas e o balanço mensal. Os dados são lidos e gravados em arquivos JSON com a biblioteca Gson.

## Funcionalidades

- Login com níveis de acesso para administradores e demais funcionários
- Clientes, funcionários e veículos: cadastrar, editar, remover e listar
- Agendamento e cancelamento de serviços, e ordens de serviço
- Estoque de peças, recebimento de fornecedores e vendas
- Despesas e balanço mensal
- Extratos e notas fiscais exportados em arquivos de texto, com o CPF do cliente mascarado
- Persistência em JSON com Gson

## Conceitos de POO

- Herança: `Cliente` e `Funcionario` estendem `Pessoa`
- Interfaces: `Lista` compartilha as coleções em memória, e implementações de `Comparator` ordenam os clientes por ID e por nome
- `Iterator`, `Collections.sort` e `Collections.binarySearch`
- Encapsulamento: comparação entre contadores de instâncias `private static` e `protected static` em `Veiculo`

## Estrutura do projeto

```
src/main/java/com/mycompany/oficinamecanica/
├── OficinaMecanica.java     Ponto de entrada (fluxo guiado no console)
├── Veiculo.java, Servico.java, Elevador.java
├── OficinaDados/            Pessoa, Cliente, Agendamento, Lista
├── OficinaContabilidade/    OrdemServico, Venda, Produto, Despesa
└── OficinaSistema/          Sistema, Funcionario, Json e comparadores
json/                        Dados de exemplo carregados ao iniciar (*Carregar.json)
extrato/                     Extratos gerados durante a execução
notaFiscal/                  Notas fiscais geradas durante a execução
```

## Como rodar

Requisitos: JDK 21 e Maven 3.9 ou mais recente. Rode os comandos na raiz do repositório, porque o programa lê e grava as pastas `json/`, `extrato/` e `notaFiscal/`.

```bash
mvn compile exec:java
```

Login de exemplo: `americoadmin` / `americo123`.

Exemplo de extrato gerado:

```
Extrato de ordem de servico
Cliente: Ana | CPF: ***.***.789-00
Data: 10-06-2025
Problema: Troca de óleo
Status: Agendado
Servicos:
 - Troca de óleo(R$ 89,90)
Valor total: R$185,79
```

## Limitações conhecidas

- As senhas ficam em texto puro nos arquivos JSON. Uma versão para produção guardaria só o hash das senhas (por exemplo, com BCrypt) e usaria um banco de dados.
- O `OficinaMecanica` percorre os requisitos da disciplina em uma ordem fixa, em vez de oferecer um menu livre.

## Equipe

Américo Vilefort, Pedro S. e Rafael M.
