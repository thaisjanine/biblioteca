# Biblioteca da Thaís

Site com todos os livros da planilha `Biblioteca.xlsx`.

## Como atualizar os dados

1. Salve a planilha com o nome **Biblioteca.xlsx** (exatamente esse nome).
2. No GitHub, abra este repositório → **Add file → Upload files** → arraste o arquivo → **Commit changes**.
3. Em 1–2 minutos o site já mostra os dados novos (se não aparecer, recarregue a página).

O site lê a aba **Biblioteca** e procura as colunas pelo **nome do cabeçalho**.
Mudar a ordem das colunas não quebra nada; renomear uma coluna faz aquele dado sumir do site.
A coluna **Observações** não aparece no site, mas está dentro da planilha, que qualquer pessoa pode baixar daqui.

## Como adicionar uma capa

Suba a imagem na pasta **capas/** com o nome que aparece na coluna **Arquivo da capa** da planilha
(ela é calculada a partir do título; pode escrever outro nome por cima). Exemplos:

| Título na planilha | Nome do arquivo |
|---|---|
| Crônica da Casa Assassinada | `cronica-da-casa-assassinada.jpg` |
| Olhos d’Água | `olhos-dagua.jpg` |
| Memórias do Subsolo - Diário do subsolo | `memorias-do-subsolo-diario-do-subsolo.jpg` |

Ordem que o site usa: capa da pasta `capas/` → capa do Open Library pelo ISBN-13 → capa colorida com o título.
