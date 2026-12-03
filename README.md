# Catálogo de Mídia e Metadados — MongoDB (Banco Orientado a Documentos)

Sistema 2 (Streaming) · Tema 4 · Laboratório de Banco de Dados

## Como rodar

```bash
docker compose up --build            # sobe mongo, popula 5.000 títulos e inicia a API
docker compose --profile ui up -d mongo-express   # (opcional) interface web em http://localhost:8081
```

Em Linux/WSL, use `sudo` antes dos comandos `docker` se o seu usuário não estiver no grupo docker.

- API / Swagger: http://localhost:8000/docs
- Mongo: `mongodb://localhost:27017`, banco `streaming`, coleção `titulos`
- Parar mantendo os dados: `docker compose down`
- Recomeçar do zero (recria schema, índices e dados): `docker compose down -v`

> Os scripts de `mongo-init/` só rodam na **primeira** criação do volume. Se mudar o schema ou os índices, use `down -v`.
> A API é copiada para dentro da imagem: depois de mudar o código, suba com `--build`.

## Estrutura

```
docker-compose.yml
mongo-init/01-schema-e-indices.js   validação $jsonSchema + todos os índices
api/app/seed.py                     gera 5.000 títulos com metadados variáveis
api/app/main.py                     API FastAPI
queries/demo.js                     roteiro de consultas para o mongosh
```

A interface do projeto é a documentação interativa do FastAPI (Swagger, em `/docs`) e, opcionalmente, o mongo-express para ver os documentos JSON.

## Endpoints

| Método e rota | O que faz |
|---|---|
| `GET /saude` | confere a API e conta os documentos |
| `GET /titulos/{slug}` | detalhe completo do título em uma leitura (sem joins) |
| `GET /busca` | busca textual com relevância + filtros (gênero, tipo, idioma de áudio, legenda, ano, nota) |
| `POST /titulos` | cadastra um título com metadados livres; o núcleo é validado |
| `PUT /titulos/{slug}` | edita campos de um título (o `slug` não muda); passa pela mesma validação |
| `DELETE /titulos/{slug}` | exclui um título |
| `PATCH /titulos/{slug}/metadados` | acrescenta metadados novos a um título, sem migração |
| `GET /estatisticas/generos` | agregação: títulos e nota média por gênero |
| `GET /estatisticas/campos` | mostra em quantos documentos cada campo existe (heterogeneidade) |
| `GET /explain/busca` | plano de execução com e sem índice (IXSCAN × COLLSCAN) |
| `GET /autocomplete` | sugestão por prefixo de título (varredura da coleção, sem índice dedicado) |

## Modelagem (decisões para defender na apresentação)

**Um documento por título**, com tudo que a tela de detalhes precisa embutido. O campo `tipo` (`filme`, `serie` ou `documentario`) indica qual ficha técnica esperar.

| Dado | Relacional (normalizado) | Aqui (documento) |
|---|---|---|
| Elenco | tabela `elenco` + `pessoa` (N:N) | array `elenco[]` embutido |
| Gêneros | `genero` + `titulo_genero` (N:N) | array `generos[]` |
| Idiomas de áudio / legendas | 2 tabelas de associação | arrays `idiomas_audio[]`, `legendas[]` |
| Temporadas e episódios | `temporada` → `episodio` | `temporadas[].episodios[]` aninhado |
| Ficha técnica | colunas NULL ou EAV | objeto `ficha_tecnica` diferente por tipo |

Exibir os detalhes de uma série no modelo relacional exige 6 ou mais JOINs; aqui é **1 leitura por índice único (`slug`)**.

**Quando embutir e quando referenciar:** embutimos o que é lido junto e cresce de forma limitada (elenco, episódios, um resumo da avaliação com média e votos). Dados com crescimento ilimitado ou acesso independente (ex.: avaliações individuais de usuários, histórico de exibição) NÃO ficam no documento do título — pertencem a outras coleções/bancos (e a outros grupos). O limite de 16 MB por documento é o argumento técnico.

## Esquema flexível, mas com guarda-corpo

`$jsonSchema` exige só o núcleo (`slug, titulo, tipo, ano, generos, sinopse`) e valida tipos/enums. O restante é livre
(`ficha_tecnica`, `premios`, `trailer`, `acessibilidade`…). Com `validationLevel: "moderate"` documentos antigos nunca quebram.

## Índices

| Índice | Tipo | Serve para |
|---|---|---|
| `uq_slug` | único | detalhe do título |
| `txt_catalogo` | texto (pesos 10/5/5/1, português) | busca por título, elenco, direção, sinopse com relevância |
| `idx_generos`, `idx_idiomas_audio`, `idx_legendas` | multikey | filtros em arrays |
| `idx_tipo_genero_ano` | composto (Equality→Sort/Range) | telas "Filmes de Drama recentes" |
| `idx_tipo_nota` | composto | ranking por nota |
| `idx_destaque_parcial` | parcial | só docs com `destaque: true` (índice minúsculo) |
| `idx_audiodescricao` | esparso | campo adicionado depois, só em alguns docs |
| `idx_ano` | simples | filtros e faixas apenas por ano |

São 10 índices além do `_id_` (11 no total).

## Resultado do explain (consulta: filmes de Drama desde 2015, ordem por ano, limite 20)

| | Sem índice (COLLSCAN) | Com índice (`idx_tipo_genero_ano`) |
|---|---|---|
| Documentos examinados | 5.000 | 20 |
| Chaves examinadas | 0 | 20 |
| Plano | SORT → COLLSCAN | LIMIT → FETCH → IXSCAN |
| Tempo | 3 ms | 0 ms |

Com só 5.000 títulos a diferença em milissegundos é pequena; o número que mostra o ganho é o de documentos examinados.

## Roteiro da apresentação (≈10 min)

1. **Subir tudo** com `docker compose up` e mostrar `GET /saude` (5.000 docs).
2. **Um documento JSON** de série: `GET /titulos/o-horizonte-fatal-1`, ou o mongo-express. Mostrar o aninhamento e comparar com os JOINs.
3. **Heterogeneidade:** `GET /estatisticas/campos` — campos presentes em quantidades diferentes de documentos.
4. **Busca textual:** `GET /busca?q=detetive investigar` (relevância) e `GET /busca?genero=Drama&tipo=filme&ano_min=2015&legenda=es`.
5. **Índices:** `GET /explain/busca?sem_indice=true` vs `false` — compare `documentos_examinados` e `tempo_ms` (COLLSCAN × IXSCAN).
6. **Evolução de schema:** `PATCH /titulos/o-farol-fatal-5/metadados` com `{"acessibilidade":{"audiodescricao":true,"libras":true}}` — sem migração, demais docs intactos.
7. **Edição e exclusão:** `PUT /titulos/{slug}` com `{"sinopse":"..."}` e `DELETE /titulos/{slug}`.
8. **Validação:** `POST /titulos` com `{"slug":"x","titulo":"y","tipo":"novela"}` → erro 422 do `$jsonSchema`.
9. **mongosh:** `docker exec -i catalogo-mongo mongosh streaming < queries/demo.js`.

Os dados vêm de `random.seed(42)`, então exemplos como `o-horizonte-fatal-1` (série), `o-farol-fatal-5` (filme) e `o-fronteira-eterno-16` (documentário) existem sempre.

## Integração com os outros módulos

- **Chave dos títulos:** o `slug` identifica cada título de forma única e estável. Outros módulos (grafo de recomendações, "continuar assistindo", telemetria, assinaturas) devem usar o `slug` para se referir a um título.
- **Portas usadas:** 8000 (API), 27017 (Mongo) e 8081 (mongo-express, opcional). Se houver conflito com outro módulo, mude o lado esquerdo em `docker-compose.yml` (ex.: `"8001:8000"`).
- **Nomes de container:** `catalogo-mongo`, `catalogo-api`, `catalogo-seed`, `catalogo-mongo-express`.
- **Entre containers:** em uma mesma rede do Compose, a API é acessada por `http://api:8000` e o Mongo por `mongodb://mongo:27017`. De fora dos containers, use `http://localhost:8000`.

## Limitações honestas

- Busca textual nativa do MongoDB é boa, mas não tem tolerância a erros de digitação; em produção usaria Atlas Search / Elasticsearch.
- Um índice de texto por coleção; mudar os campos exige recriar o índice.
- Dados fictícios gerados com semente fixa (`random.seed(42)`) para resultados reprodutíveis.
- Não há telas próprias: a interface é o Swagger do FastAPI.
