# Artisan Control · Produção

App de gestão de produção da padaria: produção e lotes, planeamento, farinhas & blending, receitas, dados de ambiente, equipamentos, matéria-prima, relatórios, utilizadores e Calculadora DDT.

- Ficheiro único: `index.html` (sem dependências locais).
- Dados guardados no Google Sheets através do Apps Script (URL definido no fim do `index.html`, secção BOOT).
- Partilha a mesma folha e os mesmos utilizadores com a app **Artisan I&D**; cada app grava só os seus dados.

Publicação: Settings → Pages → Deploy from a branch → `main` / `(root)`.
