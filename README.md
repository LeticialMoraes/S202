# S202 → Banco de Dados II

Repositório contendo exercícios, relatórios e projeto desenvolvidos durante a disciplina **S202 — Banco de Dados II** do Instituto Nacional de Telecomunicações (Inatel).

O foco são os bancos de dados **NoSQL** em **Python**: conexão, operações de CRUD, consultas e agregações em três modelos diferentes.

---

## Tecnologias

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white)
![Neo4j](https://img.shields.io/badge/Neo4j-4581C3?logo=neo4j&logoColor=white)
![Cassandra](https://img.shields.io/badge/Cassandra-1287B1?logo=apachecassandra&logoColor=white)

| Banco | Modelo | Biblioteca |
|---|---|---|
| MongoDB | Documentos | `pymongo` |
| Neo4j | Grafos | `neo4j` |
| Cassandra | Colunas | `cassandra-driver` |

## Projeto da disciplina

**Biblioteca** (`Projeto S202 - Laboratorio`): sistema de linha de comando para cadastrar, listar, buscar, atualizar e remover livros no MongoDB. O código separa a interface, as regras da biblioteca e o acesso aos dados (DAO).

## Estrutura do repositório

| Pasta | Conteúdo |
|---|---|
| `relatorio_01` | Classes e objetos em Python |
| `relatorio_03` | Consultas em uma Pokédex no MongoDB |
| `relatorio_04` | Agregações sobre compras de um mercado no MongoDB |
| `relatorio_05` | CRUD de livros no MongoDB |
| `Relatorio_08` | Jogadores e partidas em grafo no Neo4j |
| `Exercicio Avaliativo 1` | Simulação de sensores de temperatura com threads e MongoDB |
| `exercicio Avaliativo 1-  Laboratorio` | CRUD de motoristas e corridas no MongoDB |
| `Exercicio Avaliativo 2` | Consultas no Neo4j |
| `Exercicio Avaliativo 2 - Laboratorio` | Consultas e CRUD de professores no Neo4j |
| `Exercicio Avaliativo 4` | Controle de estoque no Cassandra |
| `Projeto S202 - Laboratorio` | Sistema de biblioteca no MongoDB |

## Como rodar

```bash
git clone https://github.com/LeticialMoraes/S202.git
cd S202
pip install pymongo neo4j cassandra-driver
```

As credenciais não ficam no código. Defina as variáveis de ambiente do banco que for usar:

| Variável | Uso |
|---|---|
| `MONGODB_URI` | Endereço de conexão do MongoDB Atlas |
| `NEO4J_URI`, `NEO4J_USER` e `NEO4J_PASSWORD` | Conexão com o Neo4j |

Para o Cassandra, coloque na pasta `Exercicio Avaliativo 4` o seu token (`atividade4-token.json`) e o pacote de conexão do Astra (`secure-connect-atividade4.zip`). Não envie esses arquivos para o repositório.

Depois, entre na pasta desejada e execute o arquivo principal, por exemplo:

```bash
cd "Projeto S202 - Laboratorio"
python main.py
```
