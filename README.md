# Mov.IA — catálogo de filmes, séries e novelas

Projeto da Imersão Dev com Google Gemini. A interface organiza o catálogo de entretenimento por categoria e oferece busca por títulos. A recomendação personalizada por IA é uma ideia para evolução.

A navegação e as interações ficam em [script.js](script.js).

## Executar localmente

Na raiz do projeto, inicie um servidor estático com Python 3:

```sh
python -m http.server 8000
```

Abra http://localhost:8000 no navegador.

## Publicação na Vercel

Importe o repositório, use a raiz como diretório do projeto e selecione o preset **Other**. Deixe o comando de build vazio e use `.` como diretório de saída. O arquivo de entrada é [index.html](index.html).
