# Decisões de arquitetura (ADRs)

Um **ADR** (Architecture Decision Record) é um registro curto de **uma** decisão
técnica: qual era o problema, o que foi decidido, o que foi descartado e qual o
preço pago. Um arquivo por decisão, numerado, nunca editado depois de aceito: se
a decisão mudar, cria-se um ADR novo que substitui o anterior.

A pergunta que importa não é "o que eu usei", é "por que não a outra opção".

## Formato

Cada arquivo é `NNNN-titulo-em-kebab-case.md` com estas seções:

```markdown
# NNNN — Título da decisão

- **Status:** proposto | aceito | substituído por NNNN
- **Data:** AAAA-MM-DD

## Contexto
O problema. Fatos, restrições, o que existia antes.

## Decisão
O que foi decidido, em voz ativa: "Usamos X".

## Alternativas consideradas
Cada uma com o motivo real de ter sido descartada.

## Consequências
O que melhorou E o que piorou. Um ADR sem custo listado é propaganda,
não registro técnico.
```

## Índice

| # | Decisão | Status |
|---|---|---|
| [0001](0001-multi-stage-build.md) | Build multi-stage para a imagem de produção | aceito |
