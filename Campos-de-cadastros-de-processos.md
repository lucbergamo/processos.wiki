## Tabela: Processo
| Campo                        | Tipo                                 | Descrição                                                |
| ---------------------------- | ------------------------------------ | -------------------------------------------------------- |
| **id**                       | Inteiro / GUID                       | Identificador único do processo                          |
| **nome_processo**            | Texto                                | Nome do processo (ex: “Aprovação de Reembolso”)          |
| **descricao**                | Texto longo                          | Descrição geral do objetivo e escopo                     |
| **categoria**                | Escolha / Texto                      | Ex: Financeiro, RH, Comercial, etc.                      |
| **departamento_responsavel** | Relacionamento (tabela Departamento) | Área dona do processo                                    |
| **responsavel_processo**     | Relacionamento (Pessoa)              | Dono do processo (process owner)                         |
| **status**                   | Escolha                              | Em elaboração, Em execução, Suspenso, Encerrado          |
| **data_criacao**             | Data/Hora                            | Quando foi cadastrado                                    |
| **data_ultima_atualizacao**  | Data/Hora                            | Última modificação                                       |
| **versao**                   | Texto                                | Controle de versão do processo                           |
| **documentacao**             | Anexo / URL                          | Link ou arquivo da documentação (fluxograma, BPMN, etc.) |
| **indicadores_chave**        | Texto / JSON                         | KPIs associados (tempo, custo, satisfação, etc.)         |
| **frequencia_execucao**      | Escolha                              | Diária, Semanal, Mensal, Sob demanda                     |
| **objetivo**                 | Texto longo                          | Finalidade do processo                                   |
| **risco_associado**          | Texto longo / Enum                   | Principais riscos (opcional)                             |
| **conformidade**             | Texto / Lista                        | Requisitos normativos (ex: ISO, LGPD, SOX)               |

## Tabela: Etapa do Processo
| Campo                 | Tipo                     | Descrição                              |
| --------------------- | ------------------------ | -------------------------------------- |
| **id**                | Inteiro / GUID           | Identificador da etapa                 |
| **processo_id**       | FK (Processo)            | Ligação com o processo pai             |
| **nome_etapa**        | Texto                    | Nome da etapa                          |
| **descricao**         | Texto longo              | O que ocorre nessa etapa               |
| **responsavel_etapa** | Pessoa / Cargo           | Responsável pela execução              |
| **ordem**             | Número                   | Sequência da etapa                     |
| **tipo_etapa**        | Escolha                  | Manual, Automática, Decisão, Aprovação |
| **tempo_previsto**    | Número                   | Prazo em horas/dias                    |
| **entrada_requerida** | Texto / Lista            | Insumos necessários                    |
| **saida_gerada**      | Texto / Lista            | Resultados esperados                   |
| **dependencias**      | Relacionamento (ou JSON) | Outras etapas das quais depende        |
| **status**            | Escolha                  | Ativa, Em revisão, Descontinuada       |

## Tabela: Stakeholder / Participante
| Campo                 | Tipo           | Descrição                                    |
| --------------------- | -------------- | -------------------------------------------- |
| **id**                | Inteiro / GUID | Identificador                                |
| **processo_id**       | FK (Processo)  | Ligação com o processo                       |
| **nome_pessoa**       | Texto / Pessoa | Nome do envolvido                            |
| **cargo_funcao**      | Texto          | Papel no processo                            |
| **tipo_participacao** | Escolha        | Executor, Aprovador, Cliente interno, Gestor |
| **nivel_acesso**      | Escolha        | Leitura, Edição, Aprovação                   |

## Indicador de Desempenho (KPI)
| Campo                   | Tipo                | Descrição                      |
| ----------------------- | ------------------- | ------------------------------ |
| **id**                  | Inteiro / GUID      | Identificador                  |
| **processo_id**         | FK (Processo)       | Ligação com o processo         |
| **nome_indicador**      | Texto               | Ex: “Tempo médio de aprovação” |
| **descricao**           | Texto               | O que o indicador mede         |
| **meta**                | Número / Percentual | Valor objetivo                 |
| **valor_atual**         | Número / Percentual | Última medição                 |
| **periodicidade**       | Escolha             | Mensal, Trimestral, Anual      |
| **responsavel_medicao** | Pessoa              | Quem mede                      |
| **data_ultima_coleta**  | Data/Hora           | Última atualização             |

## Tabela: Documento / Artefato
| Campo                       | Tipo           | Descrição                                 |
| --------------------------- | -------------- | ----------------------------------------- |
| **id**                      | Inteiro / GUID | Identificador                             |
| **processo_id**             | FK (Processo)  | Ligação com o processo                    |
| **tipo_documento**          | Escolha        | Procedimento, Formulário, Relatório, etc. |
| **nome_arquivo**            | Texto          | Nome do arquivo                           |
| **link_arquivo**            | URL / Anexo    | Local onde o arquivo está                 |
| **versao**                  | Texto          | Versão do documento                       |
| **responsavel_atualizacao** | Pessoa         | Quem atualiza o documento                 |
| **data_atualizacao**        | Data/Hora      | Última revisão                            |


