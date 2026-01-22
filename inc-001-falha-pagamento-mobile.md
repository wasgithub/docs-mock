# Incidente INC-001 – Falha de Pagamento no App Mobile

## Data
10/01/2026

## Canal afetado
- Aplicativo Mobile (Android e iOS)

## Impacto
Clientes não conseguiam concluir pedidos após confirmação de pagamento.

## Sintomas
- Erro genérico na tela de confirmação
- Pedidos com status "Pagamento pendente"

## Causa raiz
Timeout na comunicação entre o backend do Pede Pronto e a API da plataforma de pagamentos
durante pico de tráfego.

## Ação corretiva aplicada
- Aumento temporário do timeout
- Escalonamento horizontal do backend

## Resolução relacionada
- resolucao-falha-pagamento-mobile.md

## Status
Encerrado
