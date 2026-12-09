---
name: roteiro-e-copy
description: Escreve o roteiro de um anúncio em vídeo cena a cena, as falas exatas (falas.json), variações de gancho e a copy do anúncio (texto principal, título, descrição), seguindo a voz e as proibições da conta. Use quando o usuário disser "escreve o roteiro", "faz a copy", "ganchos novos", "falas das cenas", "roteiro do anúncio".
---

# Roteiro e copy

## Antes de começar
1. Leia `contas/<slug>/criativo.md` e `marca.md`. Sem `criativo.md`, copie `modelos/criativo.md` para a pasta da conta e preencha com o usuário.
2. Leia a pesquisa de referências, se houver, e o que já venceu na conta (`vencedores.md`, `aprendizados.md`).
3. Defina duração alvo, formato (mini-novela, avatar falando, demonstração, VSL curta) e idioma.

## Passos
1. **Ângulo:** uma dor ou desejo, dito nas palavras do cliente.
2. **Gancho:** 3 a 5 versões para os primeiros 3 s (frase + imagem + texto na tela).
3. **Estrutura:** blocos com tempo (gancho, problema, virada, prova, oferta, CTA).
4. **Cenas:** uma linha por cena com o que se vê, quem fala e a fala exata.
5. **falas.json:** `{"cena01": "fala exata", ...}`, usado pela geração e pela conferência.
6. **Humanizar:** reler em voz alta, cortar palavra difícil de pronunciar, números por extenso quando a IA erra.
7. **Copy do anúncio:** texto principal (curto e longo), título, descrição e CTA.

## Saída
- `cenas.md` (tabela de cenas), `falas.json`, ganchos alternativos e a copy.

## Guardrails
- Sem promessa, número, depoimento ou print inventado.
- Nada que a `marca.md` proíbe.
- Não declarar IA no anúncio se a conta decidiu assim; seguir as políticas da plataforma.
