# Postmortem – Pico de Tráfego Black Friday

## Data
29/11/2025

## O que aconteceu
Aumento de 300% no volume de pedidos causou degradação no tempo de resposta.

## Impacto
- Lentidão
- Pequeno volume de pedidos cancelados

## O que funcionou
- Escalonamento automático
- Comunicação rápida entre times

## O que não funcionou
- Timeout subdimensionado
- Falta de testes de carga recentes

## Ações preventivas
- Revisar limites
- Executar testes de estresse trimestrais
