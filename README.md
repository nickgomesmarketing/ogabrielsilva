# Gabriel Silva · Planejador financeiro

Site do Gabriel Silva (@ogabrielmds): quem sou, como ajudo, calculadoras (custo de vida real e liberdade financeira), blog, podcast *Fica com o Troco*, depoimentos e assistente.

Site estático: basta servir `index.html` e a pasta `img/` (GitHub Pages, Hostinger ou qualquer hospedagem estática).

## O que trocar quando chegar o material do cliente

Tudo fica no bloco **CONFIGURAÇÃO** no começo do `<script>` do `index.html`:

| O quê | Onde |
|---|---|
| Número do WhatsApp (ativa as mensagens prontas por página) | `WHATSAPP_NUMERO` (só dígitos, com DDI e DDD) |
| Textos das mensagens prontas | `MSG` |
| Depoimentos do carrossel | `DEPOIMENTOS` (tire `exemplo:true` dos reais) |
| Parâmetros da calculadora de liberdade | `LIBERDADE` (rendimento real e taxa de retirada ao ano) |
| Ligar ou desligar o assistente | `ASSISTENTE_LIGADO` |
| Episódios do podcast | `EPISODIOS` |

Fotos: substitua os arquivos em `img/` mantendo o nome (`gabriel-home.webp` na polaroid da home, `gabriel-quem-sou.webp` no recorte orgânico do Quem sou).

O assistente aqui no site estático responde com textos prontos (sem IA). Ele nunca dá orientação personalizada e toda resposta termina com o convite pro papo inicial.
