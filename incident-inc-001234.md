# Incidente INC001234

## BU
ECS

## Plataforma
Pagamentos

## Severidade
Alta (S2)

## Descrição
Falha intermitente no processamento de pedidos via API
durante pico de carga.

## Sintomas
- Timeout nas requisições
- Erros HTTP 504
- Aumento de latência no Redis

## Causa raiz
Configuração inadequada de TTL no cache Redis
durante aumento de volume.

## Resolução aplicada
- Ajuste do TTL de cache
- Reinício controlado dos workers
- Aumento temporário de réplicas

## Workaround
Executar o script de limpeza de cache
antes do restart.

## Status
Resolvido

## Data
2025-01-08
