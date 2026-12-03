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


## Balanceamento Econômico (versões 1.1.0 a 5.1.0)

Todos os arquivos (`index.html` e `fases/food_empire_fase1` a `fase5`) usam a mesma economia balanceada. Fases 1 a 4: encargos, capacidade, demanda, aluguel/utilidades, insumos e despesas gerais iguais à Fase 5; na Fase 4 o M&A passou a custar ~5× o resultado anual das lojas adquiridas (R$ 265 mil por loja) e a Joint Venture 4× a receita anual. M&A/IPO detalhados abaixo existem só na Fase 5. Na Fase 4 a taxa inicial de franquia deixou de entrar na receita bruta/EBITDA: é uma linha não recorrente no DRE ("Taxas de Franquia"), somada apenas ao lucro antes do IR, como na Fase 5. Saves antigos continuam carregando: aluguel e utilidades já gravados nas lojas existentes não mudam; encargos, capacidade, custo de insumos, M&A e IPO passam a valer para todos.

Principais mudanças: encargos trabalhistas 38% → 72%; capacidade de produção/atendimento ×0,14 (cobertura de turnos: 77 h/semana de operação contra 44 h/funcionário) com equipamentos escalados junto; demanda-base 2,6 → 0,8; aluguel ×2,8 e utilidades ×2,2 nas novas lojas; custo dos insumos +10%; despesas gerais de 7% da receita (+0,4 p.p. por loja acima de 3, até +3 p.p.); M&A por múltiplo de 4–6× EBITDA anual estimado + valor do imóvel; teto de 9× no múltiplo de valuation; IPO exige 12 meses fechados, 6 lojas, receita média ≥ R$ 1,5 mi/mês e EBITDA recorrente positivo nos últimos 6 meses.
