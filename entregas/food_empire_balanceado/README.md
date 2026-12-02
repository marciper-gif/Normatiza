# FOOD EMPIRE — Restaurant & Business Tycoon (Pacote Completo: Fases 1 a 5)

Simulador empresarial completo do setor de alimentação em HTML5 autocontido (imagens embutidas em base64, pronto para rodar localmente no navegador ou publicar diretamente no GitHub + Vercel).

## Estrutura do Pacote

- `index.html` — Edição Completa (**Fase 5: Holding S.A., IPO & Conglomerado Global**), reunindo toda a progressão do jogo e pronta como página principal na Vercel.
- `fases/food_empire_fase1.html` — **Fase 1:** Primeiro Restaurante (operação em tempo real, CMV/BCG, estoque, fornecedores, RH, DRE, Balanço e bancos).
- `fases/food_empire_fase2.html` — **Fase 2:** Expansão & Multi-Unidades + Autonomia Executiva (3 cidades, multi-marcas, gerentes por nível com ROP/ABC, Diretor Executivo COO e Reunião Semanal).
- `fases/food_empire_fase3.html` — **Fase 3:** Fábricas Próprias & Logística/CD (6 plantas industriais, venda B2B, 3 CDs, câmara frigorífica, frota refrigerada, combos, vendas por horário e obra do zero).
- `fases/food_empire_fase4.html` — **Fase 4:** Franquias, M&A & Tributação (rede franqueada com royalties, aquisição de concorrentes, regimes tributários, alvarás, Contas a Receber e DFC).
- `fases/food_empire_fase5.html` — **Fase 5:** Holding S.A., IPO & Conglomerado Global (abertura de capital, cotação de ações, dividendos, relatórios trimestrais, expansão internacional e planos de carreira/CEO).
- `vercel.json` — Configuração de deploy estático na Vercel.

## Como Jogar ou Publicar

1. **Localmente:** extraia o `.zip` e abra `index.html` (ou qualquer arquivo dentro de `fases/`) no navegador.
2. **GitHub + Vercel:** envie os arquivos extraídos para um repositório no GitHub e conecte o repositório à Vercel — `index.html` abre a versão completa automaticamente, e cada fase individual também fica acessível em `/fases/food_empire_fase1.html` até `/fases/food_empire_fase5.html`.


## Versão 5.1.0 — Balanceamento Econômico (somente `index.html` e `fases/food_empire_fase5.html`)

Os arquivos das Fases 1–4 em `fases/` permanecem com a economia original (mais fácil). O balanceamento vale para o jogo completo (`index.html`), inclusive ao iniciar nos modos Fase 1, 3 e 5 dentro dele. Saves antigos continuam carregando: aluguel e utilidades já gravados nas lojas existentes não mudam; encargos, capacidade, custo de insumos, M&A e IPO passam a valer para todos.

Principais mudanças: encargos trabalhistas 38% → 72%; capacidade de produção/atendimento ×0,14 (cobertura de turnos: 77 h/semana de operação contra 44 h/funcionário) com equipamentos escalados junto; demanda-base 2,6 → 0,8; aluguel ×2,8 e utilidades ×2,2 nas novas lojas; custo dos insumos +10%; despesas gerais de 7% da receita (+0,4 p.p. por loja acima de 3, até +3 p.p.); M&A por múltiplo de 4–6× EBITDA anual estimado + valor do imóvel; teto de 9× no múltiplo de valuation; IPO exige 12 meses fechados, 6 lojas, receita média ≥ R$ 1,5 mi/mês e EBITDA recorrente positivo nos últimos 6 meses.
