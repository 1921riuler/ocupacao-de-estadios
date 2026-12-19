# Ocupação de estádios

Quanto dos lugares dos estádios da Série A fica vazio, por clube e por estádio, em 2025 e 2026.

Página: https://1921riuler.github.io/ocupacao-de-estadios/

- **Método:** [base-futebol-br/analises/ocupacao](https://github.com/1921riuler/base-futebol-br/tree/main/analises/ocupacao).
- **Dados:** Transfermarkt (público) e API-Football (estádio e capacidade). Só medidas derivadas são publicadas.

## Como atualizar

1. Refaça a coleta de público da temporada nova (ver `fut_data/publico_horario`).
2. Rode `python analises/ocupacao/analise.py ../ocupacao-de-estadios/dados.json` na base.
3. Faça o commit do `dados.json`.
