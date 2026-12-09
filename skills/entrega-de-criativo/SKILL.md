---
name: entrega-de-criativo
description: Organiza e entrega os criativos aprovados - nome padronizado, pasta por rodada, versões, legenda/copy junto, e a lista pronta para subir no Gerenciador. Use quando o usuário disser "entrega os criativos", "organiza os vídeos", "prepara para subir", "nomeia os arquivos".
---

# Entrega de criativo

## Antes de começar
1. Confirme que cada vídeo passou na `qa-de-criativo`.
2. Leia a rodada planejada (`testes.md` da conta) para usar os mesmos nomes.

## Nome dos arquivos
`PRODUTO_RODADA_ANUNCIO_variacao.mp4` (ex.: `PRODUTO_R01_AD01-H2.mp4`). O nome do anúncio no
Gerenciador é o mesmo do arquivo e vai no `utm_content` / `sck` do link, para ligar venda a anúncio.
Versão nova ganha sufixo `-v2`, `-v3`; a anterior não é apagada.

## Pasta da entrega
- `entrega/<rodada>/` com os vídeos, `copy.md` (texto principal, título, descrição, CTA por anúncio) e
  `lista.md` (anúncio, arquivo, link com UTM, conjunto onde entra).

## Saída
- Caminho da pasta, tabela da lista e o que falta (se algum vídeo não passou no QA).

## Guardrails
- Não sobe nada na conta de anúncios: subir é ação separada, com "sim" do usuário.
