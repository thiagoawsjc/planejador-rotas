# Planejador de Rotas

App para montar roteiros de visita a clientes no mapa: semanal, quinzenal, mensal e semanas 1 a 4.

**Abrir o app:** https://thiagoawsjc.github.io/planejador-rotas/

## Como usar
1. **Importar:** cole as linhas do Excel (com cabeçalho) ou escolha um .xlsx/.csv. Use o `modelo-clientes.csv` como base.
2. **Coordenadas:** em Clientes, clique em "Localizar endereços sem coordenadas". Ajuste um alfinete com "Mover alfinete" ou "Marcar no mapa".
3. **Montar rota:** em Rotas, "+ Nova rota", depois clique nos alfinetes ou use "+ rota" na lista.
4. **Organizar:** frequência, semanas, dia da semana e cor. Arraste as paradas ou use "Otimizar ordem". A aba Agenda mostra o mês.
5. **Saída:** Google Maps, imprimir, copiar lista ou exportar CSV.

Os dados ficam salvos no navegador. Use "Salvar backup" para guardar ou levar para outro computador.

Mapa: Leaflet + OpenStreetMap/CARTO. Busca de endereços: Nominatim (OpenStreetMap).
