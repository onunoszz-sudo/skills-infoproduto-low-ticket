---
name: geracao-de-video-ia
description: Gera as cenas de um vídeo por IA com personagem consistente (Seedance no Dreamina ou Flow do Google) pelo navegador já logado do usuário, com custo em créditos dito antes de gerar, download de cada cena e conferência da fala contra o roteiro. Use quando o usuário disser "gera as cenas", "faz no Dreamina", "gera no Flow", "cria o avatar", "regera a cena", "gera em lote".
---

# Geração de vídeo por IA

## Antes de começar
1. Leia `contas/<slug>/criativo.md`: ferramenta, imagem de referência, prefixo de estilo, formato, duração e custo por cena. Leia `cenas.md` e `falas.json`.
2. **Custo antes de gerar:** cenas x créditos por cena (+30% de margem para regerar). Diga o total e espere o "sim".
3. Use o navegador em que o usuário já está logado. Se a sessão caiu, peça para ele entrar; nunca digite senha.

## Dreamina (Seedance)
- Confira a configuração a cada sessão (modelo, modo de referência, 9:16, duração, custo exibido).
- A imagem dos personagens vai como referência em toda cena.
- Prompt = prefixo de estilo + cena + "diz exatamente esta frase uma vez".
- Limpe o campo antes de colar e confira o texto antes de enviar.
- Modo lote: `scripts/dreamina_lote.js` (injetado na aba: `configurar`, `preencher`, `gerar({limite})`, `listar`, `baixar`). Se a interface mudar, ajuste os rótulos no topo do script.

## Flow (Google)
- **Avatar:** imagem a partir de uma referência de aparência, depois um blueprint de várias vistas. Toda imagem nova sai do blueprint, nunca de outra imagem gerada.
- **Vídeo:** modo Elementos (Ingredients) com a imagem da cena como referência. Gere 2 ou 3 versões e escolha os melhores trechos.
- Modo lote: `scripts/flow_lote.js` (`configurar`, `limpar`, `ingrediente`, `preencher`, `gerar({limite})`, `listar`, `saldo`). Baixe sempre a versão "Original"; upscale só com "sim".

## Conferência de cada cena
1. Transcreva (whisper) e compare com `falas.json`; palavra trocada = reescrever a fala e regerar só aquela cena.
2. Visual: personagem igual à referência, sem texto na tela, sem marca d'água, 9:16.
3. Salve como `cena01.mp4`, `cena02.mp4`...; cena antiga vai para `antigas/`, nunca é apagada.

## Saída
- Tabela: cena, prompt, créditos gastos, fala conferida, arquivo.
- Créditos gastos contra o aprovado.

## Guardrails
- Nada é gerado sem o "sim" para o custo total; nunca comprar crédito.
- Personagem não copia o rosto de pessoa real identificável.
