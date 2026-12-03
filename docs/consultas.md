# Consultas RQL para a apresentação

Exemplos oficiais em outras linguagens disponíveis em: <https://demo.ravendb.net/>

Banco: `Movies`, coleção: `Movies`.

**Como usar:** no Studio (<http://localhost:8080>), abra **Queries > Query**, cole **uma consulta por vez** e clique em **Run**.

**Validadas em:** 2026-11-24 (RavenDB 7.2.8, 4.803 documentos).

**Antes de apresentar:** rode `just reset` (ou `venv/bin/python scripts/reset_ravendb.py`). Ele apaga o banco `Movies`, reimporta os 4.803 filmes (~3 s) e descarta tudo o que foi criado, alterado ou excluído, inclusive os índices.

---

## Parte 1 — RQL básico

### 1. Filtro, ordenação e paginação

Top 10 filmes mais bem avaliados (com pelo menos 1000 votos). Para ver a página 2, troque para `limit 10, 10`.

```sql
from Movies
where vote_count >= 1000
order by vote_average as double desc
limit 0, 10
```

---

## Parte 2 — Dados aninhados

### 2. Filtro por ator no elenco

```sql
from Movies
where cast[].name = 'Tom Hanks'
select title, release_date, vote_average
limit 0, 10
```

---

## Parte 3 — Agregação

### 3. Filmes e receita por idioma original

```sql
from Movies
group by original_language
order by count() as long desc
select key() as language, count(), sum(revenue) as total_revenue
limit 0, 10
```

### 4. Filmes por gênero

Agrupa pelos itens do array `genres`.

```sql
from Movies
group by genres[].name
order by count() as long desc
select genres[].name as genre, count()
```

---

## Parte 4 — Busca de texto

### 5. Frase exata no resumo

```sql
from Movies where search(overview, '"time travel"')
select title, overview
limit 0, 10
```

---

## Parte 5 — Índices (o diferencial do RavenDB)

### 6. Auto-índice

1. Rode a **consulta 1**.
2. Abra **Indexes** no menu lateral. Aparece um índice `Auto/Movies/By...`, criado sozinho pelo RavenDB.
3. Rode a consulta abaixo (um campo a mais no `where`) e volte em **Indexes**. O auto-índice anterior é substituído por um que cobre os dois campos.

```sql
from Movies
where vote_count >= 1000 and original_language = 'en'
order by vote_average as double desc
limit 0, 10
```

---

## Parte 6 — CRUD no Studio

Usa um filme fictício, `movies/900001`. Rode na ordem.

Complemento em Python (mesmas operações via API HTTP): `just crud` (ou `venv/bin/python scripts/crud_ravendb.py`).

### 7. CREATE — inserir um documento

1. Studio: **Documents > New document**.
2. No campo ID, digite `movies/900001`.
3. Cole o JSON abaixo e clique em **Save**.

```json
{
    "tmdb_id": 900001,
    "title": "Filme de Teste CRUD",
    "original_language": "pt",
    "overview": "Documento criado ao vivo para demonstrar o CRUD no RavenDB.",
    "status": "Planned",
    "budget": 0,
    "revenue": 0,
    "vote_average": 0.0,
    "vote_count": 0,
    "genres": [ { "id": 18, "name": "Drama" } ],
    "cast": [],
    "crew": [],
    "@metadata": { "@collection": "Movies" }
}
```

O `@metadata` com `"@collection": "Movies"` coloca o documento na coleção `Movies`. Diferente de um banco relacional, não há tabela nem esquema: um documento novo pode ter menos campos que os outros (este não tem `keywords`, `homepage` etc.).

### 8. READ — ler o documento criado

Por ID:

```sql
from Movies where id() = 'movies/900001'
```

Por filtro:

```sql
from Movies where title = 'Filme de Teste CRUD'
select title, status, vote_average, genres
```

### 9. UPDATE — alterar alguns campos (patch)

Rode em **Queries > Query** (ou em **Documents > Patch**). Só os campos citados mudam; os demais continuam iguais. O array de gêneros recebe um item novo, sem reescrever o documento inteiro.

```sql
from Movies
where id() = 'movies/900001'
update {
    this.status = 'Released';
    this.vote_average = 8.5;
    this.genres.push({ id: 35, name: 'Comedy' });
}
```

Confira a alteração rodando a **consulta 8** de novo.

### 10. UPDATE em massa

Acrescenta um campo novo só nos filmes em português (9 filmes).

```sql
from Movies
where original_language = 'pt'
update {
    this.language_name = 'Portuguese';
}
```

Conferindo:

```sql
from Movies
where language_name = 'Portuguese'
select title, original_language, language_name
```

### 11. DELETE — excluir o documento

O RQL não tem comando `delete`. No Studio:

- **Documents > Movies >** abra `movies/900001` **> botão Delete**; ou
- na lista de documentos, marque a caixa ao lado dele e clique em **Delete**.

Confira: a consulta abaixo deve voltar sem resultados.

```sql
from Movies where id() = 'movies/900001'
```

### 12. CREATE com RQL

Alternativa à tela de **New document**. O `put()` cria um documento dentro de um script de `update`. O `where` precisa encontrar algum documento (aqui, o Avatar) só para o script rodar uma vez; o Avatar não é alterado.

```sql
from Movies
where id() = 'movies/19995'
update {
    put('movies/900001', {
        tmdb_id: 900001,
        title: 'Filme de Teste CRUD',
        status: 'Planned',
        vote_average: 0.0,
        genres: [ { id: 18, name: 'Drama' } ],
        '@metadata': { '@collection': 'Movies' }
    });
}
```

---

Ao final da demonstração, volte ao estado inicial com `just reset`.
