# Maré e Vento — como colocar no ar

O app é um site estático (HTML + JavaScript, sem servidor próprio, sem chave de API). Os dados vêm direto do navegador do usuário para a Open-Meteo.

## Por que precisa de um endereço https
- O botão "Usar minha localização" só funciona em páginas https (regra dos navegadores).
- Instalado como app (PWA), ele ganha ícone na tela inicial e abre em tela cheia.
- Aberto direto do computador (duplo clique no index.html), tudo funciona menos, em alguns navegadores, a localização.

## Opção A — GitHub Pages (grátis, permanente)
1. Crie um repositório público no GitHub (ex.: `mare-vento`).
2. Envie todos os arquivos desta pasta para a raiz do repositório ("Add file → Upload files").
3. Settings → Pages → Source: "Deploy from a branch", branch `main`, pasta `/ (root)` → Save.
4. Em 1–2 minutos o app fica em `https://SEU-USUARIO.github.io/mare-vento/`.

## Opção B — Netlify / Cloudflare Pages
Crie uma conta gratuita e arraste esta pasta para a área de deploy manual. O serviço devolve um endereço https.

## Instalar no celular
- Android (Chrome): abra o endereço → menu ⋮ → "Instalar app".
- iPhone (Safari): abra o endereço → Compartilhar → "Adicionar à Tela de Início".

## Fontes de dados
- Previsão do tempo e vento: Open-Meteo Forecast API (combina ECMWF, DWD, NOAA, Météo-France, JMA e outros).
- Marés, ondas, swell, temperatura da água e correntes: Open-Meteo Marine API.
- Busca por nome: Open-Meteo Geocoding (base GeoNames).
- Nome do local: BigDataCloud (GPS) e OpenStreetMap Nominatim (pontos do mapa).
- Mapa: Leaflet + OpenStreetMap.
- Fase da Lua: calculada no aparelho (efeméride simplificada; erro de minutos frente ao INMET).

Uso não comercial da Open-Meteo é gratuito (limite de ~10.000 chamadas/dia por IP). Para uso comercial é preciso plano pago da Open-Meteo.

## Limitações conhecidas
- Maré é de modelo oceânico global (~8 km), relativa ao nível médio do mar; não substitui a tábua oficial (Marinha/DHN) e não serve para navegação.
- Em teste em João Pessoa (17/12/2026) os horários do modelo ficaram 40–50 min antes da tábua publicada (tabuademares.com), com amplitude 15–20% menor.
- Rios, lagos, estuários fechados e o interior não têm maré no modelo: o app avisa e oferece escolher um ponto no mar.
