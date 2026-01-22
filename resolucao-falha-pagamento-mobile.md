# Resolução Padrão – Falha de Pagamento no App Mobile

## Problema
Falha ou timeout durante a confirmação de pagamento no aplicativo mobile.

## Quando aplicar
- Pico de tráfego
- Lentidão na API de pagamentos
- Erros intermitentes de confirmação

## Passos de resolução
1. Verificar latência da API de pagamentos
2. Ajustar timeout do backend
3. Escalonar pods/instâncias do serviço de pedidos
4. Reprocessar pedidos pendentes

## Incidentes relacionados
- INC-001
