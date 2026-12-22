# Relatório de seleção da resposta LLM

## Método

Foram geradas três respostas independentes para os 16 projetos. Cada resposta foi verificada quanto a: JSON válido e estrutura esperada, presença dos 16 projetos, tamanho exato das equipes, existência dos integrantes na base, ausência de integrantes duplicados e cobertura dos requisitos MUST. A regra de seleção foi usar integralmente a primeira resposta válida, descartando por completo uma resposta inválida e sem combinar equipes entre respostas. AE, GA, equipe histórica e respostas do especialista não foram usados na seleção.

## Verificação em relação às equipes históricas

A composição selecionada na resposta 1 foi comparada, projeto por projeto e sem considerar a ordem dos integrantes, com a respectiva equipe histórica. **Nenhuma das 16 equipes geradas pela LLM foi integralmente idêntica à equipe histórica do mesmo projeto.**

Foram observadas apenas sobreposições parciais, o que é possível porque a LLM seleciona desenvolvedores da mesma base usando competências e evidências de colaboração. As maiores sobreposições foram: P1, com 7 de 9 integrantes (77,8%); P2, com 5 de 8 (62,5%); P7 e P15, com 3 de 5 (60,0%); e P6, com 4 de 7 (57,1%). Em P5 e P13, não houve integrante em comum com a equipe histórica.

Esse resultado confirma a ausência de reprodução exata das equipes históricas, mas não deve ser interpretado como prova de independência total: sobreposições parciais continuam sendo esperadas pela coincidência entre candidatos tecnicamente adequados e colaboradores recorrentes.

## Sobreposição entre os quatro métodos

Para complementar a verificação, foram comparadas, dentro de cada projeto, as equipes histórica (H), do GA uniforme (U), do GA calibrado (G) e da resposta 1 da LLM (L). A tabela informa a quantidade de integrantes em comum entre cada par; `N` representa o tamanho da equipe do projeto.

| Projeto | N | H∩U | H∩G | H∩L | U∩G | U∩L | G∩L |
|---|---:|---:|---:|---:|---:|---:|---:|
| P1 | 9 | 0 | 0 | 7 | 8 | 1 | 1 |
| P2 | 8 | 0 | 0 | 5 | 4 | 0 | 0 |
| P3 | 5 | 0 | 0 | 2 | 4 | 0 | 0 |
| P4 | 9 | 0 | 0 | 2 | 9 | 2 | 2 |
| P5 | 4 | 0 | 0 | 0 | 2 | 1 | 0 |
| P6 | 7 | 0 | 0 | 4 | 7 | 0 | 0 |
| P7 | 5 | 0 | 0 | 3 | 0 | 1 | 0 |
| P8 | 5 | 0 | 0 | 1 | 4 | 1 | 1 |
| P9 | 6 | 0 | 0 | 3 | 0 | 0 | 0 |
| P10 | 8 | 4 | 4 | 4 | 8 | 2 | 2 |
| P11 | 9 | 0 | 0 | 2 | 0 | 0 | 0 |
| P12 | 4 | 0 | 0 | 1 | 2 | 0 | 1 |
| P13 | 4 | 1 | 2 | 0 | 1 | 0 | 0 |
| P14 | 4 | 0 | 0 | 1 | 4 | 0 | 0 |
| P15 | 5 | 0 | 0 | 3 | 3 | 0 | 0 |
| P16 | 9 | 1 | 0 | 2 | 0 | 4 | 0 |

### Equipes integralmente idênticas no mesmo projeto

| Comparação | Quantidade |
|---|---:|
| Histórica × GA uniforme | 0 |
| Histórica × GA calibrado | 0 |
| Histórica × LLM | 0 |
| GA uniforme × GA calibrado | 4 |
| GA uniforme × LLM | 0 |
| GA calibrado × LLM | 0 |

As equipes do GA uniforme e do GA calibrado foram integralmente idênticas em P4, P6, P10 e P14. Ao todo, foram comparados 64 registros de equipes: 16 H, 16 U, 16 G e 16 L. Descontando essas quatro equivalências dentro do mesmo projeto, existem 60 composições distintas por combinação projeto-condição. A resposta 1 da nova execução da LLM não reproduziu integralmente nenhuma equipe histórica, do GA uniforme ou do GA calibrado.

## Resultado da validação

| Resposta | Formato | 16 projetos | Tamanho | IDs existentes | Sem duplicados | MUST | Resultado |
|---|---:|---:|---:|---:|---:|---:|---|
| 1 | Válido | Sim | 16/16 | 16/16 | 16/16 | 16/16 | Selecionada |
| 2 | Inválido | Não avaliável | Não avaliável | Não avaliável | Não avaliável | Não avaliável | Descartada integralmente: não é JSON válido |
| 3 | Válido | Sim | 16/16 | 16/16 | 16/16 | 16/16 | Válida, mas não utilizada |

## Decisão

A **resposta 1** foi selecionada integralmente por ser a primeira resposta completa e válida. Os arquivos finais contêm somente suas 16 equipes. As métricas calculadas aparecem como resultados de avaliação, mas não participaram da seleção da resposta.

Os arquivos finais preservam o esquema dos arquivos antigos: o CSV possui as mesmas 62 colunas e o JSON mantém os campos superiores `meta` e `responses`. Os dados antigos não foram reutilizados.
