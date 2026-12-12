# 🌦️ WeatherForge

![Versão](https://img.shields.io/badge/vers%C3%A3o-1.0.0-blue)
![Arquivo único](https://img.shields.io/badge/arquivo-%C3%BAnico-green)
![Dependências](https://img.shields.io/badge/depend%C3%AAncias-zero-brightgreen)
![Idioma](https://img.shields.io/badge/idioma-pt--BR-yellow)
![CI](https://github.com/allyxzs/weatherforge/actions/workflows/ci.yml/badge.svg)

**Editor de clima e estações para jogos**, direto no navegador: arquivo único, zero dependências, em pt-BR. É a peça de mundo vivo da família Forge — você define os **climas** (temperatura, chuva, vento, umidade e efeitos de gameplay), as **estações do ano** com seus vieses, a **matriz de transição** entre climas e testa tudo num **simulador de calendário com seed determinística**: rode 365 ou 3650 dias e veja o gráfico, os extremos e os eventos (onda de calor, seca) antes de codar no jogo.

👉 **Use agora:** https://allyxzs.github.io/weatherforge/

![Demonstração: abrindo o Clima de Aurel, simulando 365 dias com gráfico de temperatura e precipitação, conferindo estações e matriz, e rodando outra seed](assets/demo.gif)

## Capturas

![Lista de climas do conjunto com ícones 16×16, temperatura, precipitação, vento, umidade, efeito e modificadores](assets/print-climas.png)

![Simulador de calendário: 365 dias com seed 42, gráfico de temperatura e precipitação, dias por clima e médias por estação](assets/print-simulador.png)

![Estações do ano editáveis e matriz de transição entre climas somando 100 por linha](assets/print-matriz.png)

## Como usar

1. **Comece pelo exemplo** — **Clima de Aurel** (genérico, para brincar sem medo): 8 climas (Ensolarado, Nublado, Chuva, Tempestade, Neve, Neblina, Ventania e Arco-íris pós-chuva), 4 estações somando 365 dias e matriz de transição coerente. Ou crie um **novo conjunto**, guarde conjuntos na **biblioteca** e exporte/importe em JSON.
2. **Crie climas** ✏️ — nome, **ícone 16×16 desenhado por código** (12 ícones: sol, nuvem, chuva, tempestade, neve, neblina, vento, arco-íris, granizo, seca/poeira, lua e onda de calor), temperatura base e variação diária (±°C), precipitação (mm/dia), vento (km/h), umidade (%), **efeito de gameplay em texto livre** (ex.: "fogo -20%, movimento -10%") e **modificadores estruturados** chave/valor % editáveis (ex.: `fogo: -20`). Editar, duplicar e excluir direto na lista.
3. **Ajuste as estações** 🍂 — as 4 estações são editáveis: nome, duração em dias, viés de temperatura (°C) e viés de precipitação (%). Elas se repetem em ciclo na ordem exibida.
4. **Monte a matriz de transição** 🔀 — probabilidade (%) de cada clima de amanhã dado o clima de hoje, em grade editável. Linha que não soma 100 ganha **aviso visível** na hora.
5. **Simule o calendário** 📅 — botões de **1/7/30/365 dias** ou campo livre até **3650**, com **seed** e limiar de onda de calor configuráveis. O gráfico mostra temperatura (linha) e precipitação (barras) por dia; abaixo vêm dias por clima, médias por estação, extremos (dia mais quente, mais frio e mais chuvoso, com número do dia) e os eventos extremos detectados.
6. **Exporte** ⬇ o JSON do conjunto para usar no seu jogo ou guardar de backup. Tudo fica salvo automaticamente no navegador.

## As regras do modelo, sem mistério

- **Dia 1** começa no **primeiro clima** da lista; a estação do dia segue o ciclo das durações (dia 1 = primeiro dia da primeira estação).
- **Temperatura do dia** = temperatura base do clima + viés de temperatura da estação + sorteio uniforme dentro de **±variação diária** do clima.
- **Precipitação do dia** = precipitação do clima ajustada pelo viés da estação em % e por um fator sorteado entre **0,7× e 1,3×**, nunca negativa. Vento e umidade também variam um pouco em torno do valor do clima.
- **Transição:** o clima de amanhã é sorteado pela linha do clima de hoje na matriz. Linha que não soma 100 é **normalizada automaticamente** (cada valor vira sua fração da soma da linha). Linha somando **0** = o clima **permanece o mesmo** no dia seguinte (e a tela avisa). No **import JSON**, linha somando 0 é **recusada**.
- **Seed determinística** (mulberry32): mesma seed + mesmo conjunto = **mesma sequência dia a dia**, sempre — dá para conferir, compartilhar e reproduzir um ano específico. Seed padrão: **42**.
- **Eventos extremos:** 🔥 **onda de calor** = 3+ dias seguidos **acima** do limiar (padrão 32 °C, configurável); 🏜️ **seca** = 7+ dias seguidos com precipitação **< 1 mm**. Os dois são listados com dia inicial, final e duração.

## Limites honestos

- **Modelo probabilístico simples para jogos — NÃO é previsão do tempo real.** Não há dados meteorológicos, física atmosférica nem geografia: é uma cadeia de Markov com vieses sazonais, feita para dar vida a um mundo de jogo e para você calibrar probabilidades ("quero neve rara, mas possível no inverno").
- **JSON próprio:** o export/import usa o formato do WeatherForge (`{app: "weatherforge", version, name, weathers, seasons, transitions}`), validado na importação (outro app, não-JSON, transição para clima inexistente, linha somando 0 e campos obrigatórios faltando são recusados com mensagem clara). **Não é** formato de Godot, Unity ou de nenhuma engine — serve como fonte de dados para você adaptar no seu projeto.
- **localStorage:** conjunto e biblioteca vivem naquele navegador — limpar os dados do site apaga tudo. Exporte o que for importante.
- **Ícones por código:** os 12 ícones são desenhos 16×16 gerados no próprio arquivo (sem imagens externas) — pixel art simples, pensada para protótipo; arte final é com você.
- O exemplo "Clima de Aurel" é **genérico, não-cânone**: um conjunto inventado para demonstrar a ferramenta, não é o clima oficial de nenhum jogo.

## Desenvolvimento

Arquivo único `index.html`, sem build e sem dependências — abra no navegador e pronto. A verificação headless (`verify.py`, Playwright) cobre preset, CRUD de clima pela UI, edição de estação, seed determinística dia a dia, probabilidades em 3650 dias (0% de entrada nunca ocorre; distribuição ~estacionária), viés de estação, extremos e eventos em cenários montados, matriz inválida com aviso e normalização, export/import com rejeições, biblioteca, autosave e responsivo a 390px — **49/49 checks**.
