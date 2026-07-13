# folder_organizer

Ferramentas e notebooks para organizar pastas de mangás por *scan* e *volume*.

## Notebooks
- [notebooks/build_manga_index.ipynb](notebooks/build_manga_index.ipynb)
	- Objetivo: detectar pastas de capítulos que contenham informações de *scan* (entre colchetes) e *volume* (padrão `Vol.`), e copiar essas pastas para a estrutura alvo em `data/Mangas/<MANGA>`.
	- Documentação adicionada: as duas primeiras células do notebook incluem visão geral, requisitos e instruções rápidas.

## Requisitos
- Python 3.8+
- Pacote: instalar com `poetry install`

## Uso rápido
1. Abra o notebook em Jupyter ou VS Code.
2. Ajuste os caminhos na célula de configuração (Célula 8) — `manga`, `path_manga` e `path_pasta_manga_target`.
3. Execute as células na ordem: imports (Célula 3), conexão DuckDB (Célula 4), definições (Células 5–7), variáveis (Célula 8) e execução final (Célula 9).
4. Verifique a saída em `data/Mangas/<MANGA>`.

## Observações
- Recomendo testar em um subconjunto de pastas ou usar backup antes de rodar em toda a coleção.