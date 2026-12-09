---
name: qa-de-criativo
description: Confere um vídeo de anúncio antes de subir - formato, duração, primeiro quadro, quadros pretos, áudio quebrado, volume, fala contra o roteiro e o que a marca proíbe - e devolve PASSA, ATENÇÃO ou NÃO PASSA por item. Use quando o usuário disser "confere o vídeo", "QA do criativo", "pode subir?", "checa antes de publicar".
---

# QA de criativo

## Antes de começar
1. Leia `contas/<slug>/marca.md` e `criativo.md`.
2. Tenha o vídeo final e, se houver, o roteiro ou `falas.json`.

## Checagem técnica
`python scripts/qa_video.py video.mp4 [--roteiro roteiro.txt] [--idioma pt] [--max 90] [--min 5] [--lufs -14]`
O script só lê o arquivo e marca cada item como PASSA, ATENÇÃO ou NÃO PASSA (formato 9:16, largura,
duração, primeiro quadro, quadros pretos, começo do áudio, volume, fala x roteiro).

## Checagem manual
| Item | Problema quando |
|---|---|
| Personagem | rosto, roupa ou detalhe muda entre cenas |
| Física | mão, objeto ou movimento impossível |
| Voz | muda de timbre ou sotaque entre cenas |
| Texto na tela | erro de grafia, fora da área segura, cobre o rosto |
| Marca | promessa, número, depoimento ou palavra proibida no `marca.md` |
| CTA | ausente ou diferente da oferta |

## Saída
- Tabela de itens com o veredito e o segundo exato de cada problema.
- Veredito final: pode subir / corrigir antes (o quê).

## Guardrails
- Só lê: não altera o vídeo.
- NÃO PASSA em marca bloqueia a subida, mesmo com o resto perfeito.
