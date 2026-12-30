# ELNY Educação

Conhecimento abre portas. E o melhor: pode ser gratuito

Página inicial da ELNY Educação, que reúne os apps gratuitos de estudo:

- [ELNY Matemática](https://elnyeducacao.com.br/matematica/)
- [ELNY Informática](https://elnyeducacao.com.br/informatica/)
- [ELNY Português](https://elnyeducacao.com.br/portugues/)

Site: https://elnyeducacao.com.br/

## Google
- `robots.txt` aponta para o `sitemap.xml`, que junta o mapa da capa (`sitemap-portal.xml`) e o de cada matéria (`/matematica/sitemap.xml`, `/informatica/sitemap.xml` e `/portugues/sitemap.xml`).
- Matéria nova: acrescentar uma linha no `sitemap.xml`. Página nova no portal: uma linha no `sitemap-portal.xml`.
- `google53b7f25f98b78f47.html`: comprova ao Google que o site é nosso (Search Console). **Não apagar.**

## Contagem de acessos
Cloudflare Web Analytics, com o trecho antes de `</body>` em todas as páginas (as de aula herdam do modelo, pelo gerador). Página nova: copiar o trecho. O serviço está descrito em `/privacidade/`: atualizar lá antes de trocar ou acrescentar outro.
