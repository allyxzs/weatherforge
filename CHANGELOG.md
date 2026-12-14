# Changelog — WeatherForge

Todas as mudanças relevantes deste projeto serão documentadas neste arquivo.
O formato segue, de forma simplificada, a ideia do Keep a Changelog e do
versionamento semântico. A versão atual é a indicada no README.

## [Não publicado]

### Acessibilidade

- Foco visível ao navegar por teclado (`:focus-visible`) em botões, campos,
  seletores, áreas de texto, links e elementos focáveis, com contorno na cor
  de destaque do tema. Antes, a folha de estilos não definia nenhum estilo
  de foco.

## [1.0.0]

### Adicionado

- Editor de clima e estações para jogos em arquivo único (`index.html`),
  zero dependências, em pt-BR, direto no navegador.
- Exemplo inicial “Clima de Aurel”, genérico, com 8 climas, 4 estações
  somando 365 dias e matriz de transição coerente.
- Cadastro de climas com ícone 16×16 desenhado por código (12 ícones),
  temperatura base e variação diária, precipitação, vento, umidade, efeito
  de gameplay em texto livre e modificadores estruturados chave/valor %;
  editar, duplicar e excluir na lista.
- Estações editáveis (nome, duração em dias, viés de temperatura e viés de
  precipitação), repetidas em ciclo na ordem exibida.
- Matriz de transição editável, com aviso visível quando uma linha não
  soma 100.
- Simulador de calendário com seed determinística (1/7/30/365 dias ou
  campo livre até 3650), gráfico de temperatura e precipitação, dias por
  clima, médias por estação, extremos e eventos extremos detectados.
- Biblioteca de conjuntos, export/import em JSON próprio validado e
  autosave no navegador (localStorage).
- Verificação headless com `verify.py` (49/49 checks no README).

### Limites conhecidos

- Modelo probabilístico simples para jogos (cadeia de Markov com vieses
  sazonais); não é previsão do tempo real nem usa dados meteorológicos.
- O JSON é formato próprio do WeatherForge, não de Godot, Unity ou outra
  engine; conjunto e biblioteca vivem no localStorage daquele navegador.
- Ícones são pixel art simples gerada por código, pensada para protótipo.
