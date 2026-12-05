# \# Exercício 4.1 — API REST de uma TODO List

# 

# \## Contexto acadêmico

# 

# \- Curso: Mestrado Profissional em Administração Pública

# \- Instituição: IDP

# \- Disciplina: Transformação Digital

# \- Módulo 3 — Construindo interfaces

# \- Aula 6 — APIs REST

# \- Exercício: 4.1

# 

# \## Objetivo

# 

# Implementar uma API REST para gerenciamento de uma lista de tarefas, utilizando os métodos HTTP POST, GET e PUT.

# 

# \## Tecnologias utilizadas

# 

# \- Python

# \- FastAPI

# \- Uvicorn

# \- Git e GitHub

# \- Swagger UI

# 

# \## Funcionalidades

# 

# | Método | Rota | Descrição |

# |---|---|---|

# | GET | /health | Verificar o funcionamento da API |

# | POST | /tarefas | Criar uma tarefa |

# | GET | /tarefas | Listar todas as tarefas |

# | GET | /tarefas/{id} | Consultar uma tarefa específica |

# | PUT | /tarefas/{id} | Atualizar uma tarefa |

# 

# \## Regras de funcionamento

# 

# \- Os identificadores das tarefas são gerados automaticamente, começando em 1.

# \- Toda nova tarefa é criada com o campo concluida igual a false.

# \- O PUT permite atualizar o título e a situação da tarefa.

# \- A consulta ou atualização de uma tarefa inexistente retorna HTTP 404.

# \- As tarefas são armazenadas em memória e apagadas quando a aplicação é reiniciada.

# 

# \## Como executar

# 

# Instalar as dependências:

# 

# `python -m pip install -r requirements.txt`

# 

# Iniciar a API:

# 

# `python -m uvicorn app.main:app --port 8000`

# 

# Endereço da API:

# 

# http://localhost:8000

# 

# Documentação interativa:

# 

# http://localhost:8000/docs

# 

# \## Testes realizados

# 

# \- Verificação da disponibilidade da API.

# \- Criação de tarefas.

# \- Listagem de tarefas.

# \- Consulta por identificador.

# \- Atualização de título e situação.

# \- Verificação da resposta para tarefas inexistentes.

# 

# Todos os testes manuais foram realizados com sucesso utilizando o Swagger UI.

# 

# \## Avaliação automatizada

# 

# Com a API em execução e a memória reiniciada, executar em outro terminal:

# 

# `autograde validar 4.1`

# 

# \## Aprendizado

# 

# O exercício permitiu compreender na prática o funcionamento de uma API REST, a comunicação entre cliente e servidor, os métodos HTTP, os códigos de resposta, o formato JSON e o desenvolvimento incremental utilizando Git e GitHub.

