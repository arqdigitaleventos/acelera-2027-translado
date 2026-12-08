# Acelera 2027 · Confirmação de translado

Página para a equipe confirmar se vai usar o translado para o Acelera 2027 (10 de dezembro, SofTown, SOF Sul, Brasília). Embarque às 12h30.

## Como funciona
- As respostas vão para um script do Google Apps Script, que grava cada uma na planilha "Acelera 2027 - Confirmações de translado" (Google Sheets).
- A URL do script fica na constante `FLOW_URL`, no fim do `index.html`. Se ela ficar vazia, a página roda em modo de teste e não grava nada.
- O ID do evento vem da URL: `?evento=acelera-2027`. Sem parâmetro, vale `acelera-2027`.

## Campos enviados
`evento`, `nome`, `translado`, `observacoes` (a data/hora é registrada pelo script)
