---
name: edicao-de-video
description: Monta e edita o vídeo final por script (ffmpeg), sem abrir editor - corta o silêncio de cada cena, zoom alternado, música por bloco, legenda palavra por palavra, faixa no topo, cartão final, velocidade e áudio a -14 LUFS - a partir de uma receita JSON; guarda o estado de cada vídeo num arquivo. Use quando o usuário disser "monta o vídeo", "junta as cenas", "corta os silêncios", "põe música", "põe legenda", "acelera", "troca o cartão final".
---

# Edição de vídeo por script

## Antes de começar
1. Leia `contas/<slug>/criativo.md` (formato, música, cartão) e confira a pasta de cenas e o `falas.json`.
2. Precisa de Python 3 e ffmpeg no PATH (whisper para a legenda).

## Scripts
| Script | Para que serve |
|---|---|
| `scripts/montar.py receita.json` | monta o vídeo inteiro a partir da receita (campos documentados no cabeçalho) |
| `scripts/cartao_final.py` | desenha o cartão final com a cara do produto (`receitas/cartao-exemplo.json`) |
| `scripts/nivelar_lufs.py ENTRADA SAIDA` | iguala o volume das falas entre takes |
| `scripts/estado.py PASTA status` | etapa, pendências e próxima etapa de cada vídeo; `lote` resume a pasta do dia |

## Receita
Uma receita é um JSON com: pasta de cenas, falas, idioma, cortes de silêncio, zoom, música por bloco,
legenda, faixa no topo (opcional), cartão final, velocidade e nome de saída. Monte uma receita por
formato do seu negócio e reaproveite.

## Passos
1. Copie a receita para a pasta do vídeo e ajuste caminhos e textos.
2. Rode `montar.py` e assista ao resultado inteiro.
3. Ajuste e rode de novo; registre pendências no `estado.py`.

## Regras que valem sempre
- Áudio final em -14 LUFS; música abaixo da voz.
- Legenda dentro da área segura (não cobrir rosto nem botão).
- Corte depois da última palavra, nunca no meio.
- Versão nova não apaga a anterior.

## Saída
- Vídeo final, receita usada e a lista do que mudou.
