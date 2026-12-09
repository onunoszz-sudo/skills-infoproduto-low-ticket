# Skills de infoproduto low-ticket para o Claude Code

Estrutura de habilidades (skills) para operar infoproduto low-ticket no funil
**Meta Ads → Quiz → Checkout (Hotmart)**. Cobrem a operação: criar o criativo com IA, subir o teste, ler os números e decidir o que pausar e
o que escalar.

É só a carcaça: não vem dado, número nem aprendizado de nenhuma operação. Cada skill lê o contexto da **sua** conta numa pasta
`contas/<slug>/` do seu projeto, que você preenche (veja "Primeiro uso").

## O que tem

### 1. Criativo (vídeo com IA)
| Skill | Para que serve |
|---|---|
| `pesquisa-de-referencias` | Junta referências de anúncios e ganchos que estão rodando. |
| `roteiro-e-copy` | Roteiro cena a cena, falas (`falas.json`), gancho e copy do anúncio. |
| `geracao-de-video-ia` | Gera as cenas no Dreamina (Seedance) ou no Flow do Google com personagem consistente. Tem modo lote (`dreamina_lote.js`, `flow_lote.js`) e confere a pronúncia pelo whisper. |
| `edicao-de-video` | Monta o vídeo por script (ffmpeg): corta silêncio, zoom, música em blocos, legenda palavra por palavra, cartão final, -14 LUFS. |
| `qa-de-criativo` | Confere o vídeo antes de subir (fala x roteiro, formato, áudio, texto na tela). |
| `entrega-de-criativo` | Nomeia, organiza e entrega as versões. |

### 2. Tráfego (Meta Ads, com Google Ads de bônus)
| Skill | Para que serve |
|---|---|
| `numeros-da-conta` | **Comece por aqui.** Monta a pasta da conta e calcula CPA de equilíbrio, CPA alvo e ROAS alvo. Modelos dos arquivos em `modelos/`. |
| `rodada-de-teste` | Planeja a rodada: quantos anúncios cabem na verba, hipótese, métrica que decide e data de leitura. |
| `qa-de-lancamento` | Confere a campanha montada contra o plano antes de ligar. |
| `revisao-meta` | Dá a cada anúncio MATAR, OBSERVAR ou ESCALAR, mostra onde vaza (gancho, retenção, clique, conversão) e roda o radar de fadiga. Usa venda real por anúncio (`sck` da Hotmart) quando tem. |
| `diagnostico-anuncio` | Investiga um anúncio ou um "dia ruim" etapa por etapa e reescreve só a parte fraca. |
| `conferencia-de-rastreamento` | Confere se o pixel conta as vendas certas (pixel x Hotmart). |
| `multiplicador-de-vencedor` | Faz variações do anúncio que venceu. |
| `mapa-de-angulos` | Grade de ângulos a partir das palavras das clientes, com checagem de política. |
| `pacing-de-verba` | Ritmo de gasto contra o planejado. |
| `brief-diario` | Resumo do dia em poucas linhas. |
| `relatorio-semanal` | Relatório da semana. |
| `log-de-aprendizados` | Transforma os resultados em regras da conta. |
| `saude-google-ads`, `termos-de-pesquisa` | Se você também roda Google Ads. |

## Como instalar
1. Instale o [Claude Code](https://claude.com/claude-code).
2. Copie as pastas de `skills/` para `~/.claude/skills/` (no Windows: `C:\Users\<você>\.claude\skills\`).
3. Abra uma sessão nova do Claude Code. As skills aparecem sozinhas quando o pedido combina, ou
   você chama pelo nome (ex.: "roda a revisão do Meta").

No PowerShell, de dentro desta pasta:

```powershell
Copy-Item -Recurse -Force .\skills\* "$env:USERPROFILE\.claude\skills\"
```


## O que você precisa ter
- **Python 3** e **ffmpeg** no PATH (montagem de vídeo e calculadoras).
- **whisper** (`pip install openai-whisper`) para conferir a fala das cenas.
- **Conector oficial da Meta Ads** no Claude (para ler e mexer nas campanhas). Sem ele, as skills
  de tráfego funcionam com o export do Gerenciador em CSV.
- **Claude in Chrome** (extensão), logado nas suas contas, para Dreamina e Flow.
- Conta no **Dreamina** e/ou no **Google Flow** (créditos são seus; as skills sempre mostram o custo
  e pedem "sim" antes de gerar).

## Primeiro uso
1. Crie uma pasta de projeto e, dentro dela, `contas/<seu-produto>/`.
2. Peça ao Claude: "roda os números da conta `<seu-produto>`". A `numeros-da-conta` cria os
   arquivos (`numeros.md`, `marca.md`, `ofertas.md`, `regras.md`, `vencedores.md`, `aprendizados.md`).
3. Para criativo, a `roteiro-e-copy` tem o modelo `modelos/criativo.md`: copie para a pasta da
   conta e preencha (voz, palavras proibidas, personagens, estilo).
4. Nos links dos anúncios, passe o nome do anúncio no `sck` do checkout da Hotmart. É isso que
   permite saber a venda real de cada anúncio e matar pelo número certo.

## Regras que as skills seguem
- Nada muda na conta de anúncio sem você dizer "sim" para aquela ação.
- Pausar, nunca apagar. Verba sobe no máximo 20% a cada 48 h.
- Nunca inventar número, depoimento ou print; métrica que falta aparece como FALTANDO.
- Nunca digitar senha nem comprar crédito por você.
- Teste só sobe com hipótese, métrica que decide e data de leitura escritas antes.
