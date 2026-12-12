# Cardápio Digital – Pizzaria Outro Sabor

Web app 100% frontend (HTML + Tailwind CDN + JS puro). Sem build, sem backend.
Pedidos são enviados já formatados para o WhatsApp da pizzaria.

## Onde editar (tudo no topo do `<script>` em `index.html`)

| O que mudar | Variável / local |
|---|---|
| Número do WhatsApp (formato `55DDDNÚMERO`) | `WHATSAPP_PIZZARIA` |
| Taxa de entrega fixa | `TAXA_ENTREGA` |
| Nome da pizzaria / tempo médio | `NOME_PIZZARIA`, `TEMPO_MEDIO` |
| Preço meia a meia (maior preço ou média) | `REGRA_MEIA` (`"maior"` ou `"media"`) |
| Preços e sabores das pizzas | `MENU_DATA.pizzas` (`prices: { P, G, F }`) |
| Bordas (valor por tamanho) | `MENU_DATA.bordas` |
| Ingrediente extra | `MENU_DATA.ingredienteExtra` |
| Bebidas | `MENU_DATA.bebidas` (**preços de exemplo – ajuste!**) |
| Chaves Pix e mensagens do dono | `CHAVE_PIX`, `MENSAGENS_DONO` |
| Logo | coloque `assets/logo.png` |

## Deploy (GitHub + Cloudflare Pages)
1. Suba esta pasta para um repositório no GitHub.
2. Cloudflare Pages → Create project → conecte o repositório.
3. Build command: *(vazio)* · Output directory: `/` (raiz). Pronto.
