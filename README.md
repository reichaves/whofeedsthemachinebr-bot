# WhoFeedsTheMachineBR

*[English below](#english)*

Se você encontrou `WhoFeedsTheMachineBR` nos registros do seu site, este é o robô de uma pesquisa sobre jornalismo e inteligência artificial no Brasil.

## O que é

A pesquisa *Who Feeds the Machine?* mede como os veículos jornalísticos brasileiros recusam, ou não, a coleta de conteúdo por robôs de empresas de IA. É conduzida por Reinaldo Chaves no [CTRL+J Research Hub 2026–2027](https://www.ctrl-j.info/news/research-hub-launch), programa da aliança CTRL+J sobre jornalismo e IA. A lista de veículos vem do Atlas da Notícia (Projor).

O robô **não coleta reportagens nem treina modelos de IA**. Ele lê só os sinais que o próprio site publica para robôs.

## O que o robô acessa

Em cada site, no máximo:

- `/robots.txt`;
- a página inicial, para ler cabeçalhos HTTP e metatags (`robots`, `noai`, TDMRep);
- `/.well-known/tdmrep.json`, `/ai.txt` e `/llms.txt`, para saber se existem;
- os redirecionamentos do endereço do site listado no Atlas, para achar o endereço final.

Tudo, menos o `/robots.txt`, só é acessado se o `robots.txt` do site permitir o nosso robô. Se o `robots.txt` não responder, o robô não acessa mais nada naquele site.

## Como o robô se comporta

- Identifica-se sempre como `WhoFeedsTheMachineBR`, com este endereço e um e-mail de contato. Nunca se passa por outro robô, nem por robôs de empresas de IA.
- Faz no máximo 1 pedido a cada 10 segundos por site.
- Diante de erro ou de pedido para esperar (HTTP 429), espera e tenta no máximo duas vezes.
- Os acessos acontecem entre dezembro de 2026 e abril de 2027: uma rodada inicial para achar o endereço de cada site e depois coletas em ondas.

## Como bloquear

Acrescente ao seu `robots.txt`:

```
User-agent: WhoFeedsTheMachineBR
Disallow: /
```

O robô respeita a regra a partir da coleta seguinte. A recusa também é um dado da pesquisa: fica registrado que o site bloqueia este robô.

## Contato

whofeedsthemachinebr@gmail.com

---

## English

If you found `WhoFeedsTheMachineBR` in your site's logs, it is the crawler of a research project on journalism and artificial intelligence in Brazil.

### What it is

The *Who Feeds the Machine?* project measures how Brazilian news outlets refuse, or allow, collection by AI companies' crawlers. It is led by Reinaldo Chaves at the [CTRL+J Research Hub 2026–2027](https://www.ctrl-j.info/news/research-hub-launch), a programme of the CTRL+J alliance on journalism and AI. The outlet list comes from the Atlas da Notícia (Projor).

The crawler **does not collect articles and does not train AI models**. It reads only the signals a site publishes for robots.

### What it requests

On each site, at most:

- `/robots.txt`;
- the homepage, to read HTTP headers and meta tags (`robots`, `noai`, TDMRep);
- `/.well-known/tdmrep.json`, `/ai.txt` and `/llms.txt`, to record whether they exist;
- the redirects of the site address listed in the Atlas, to find the final address.

Everything except `/robots.txt` is requested only if the site's `robots.txt` allows our crawler. If `robots.txt` does not answer, nothing else is requested from that site.

### How it behaves

- It always identifies itself as `WhoFeedsTheMachineBR`, with this address and a contact e-mail. It never pretends to be another crawler, including AI companies' crawlers.
- At most 1 request every 10 seconds per site.
- On errors or a request to slow down (HTTP 429), it waits and retries at most twice.
- Requests happen between December 2026 and April 2027: one initial run to find each site's address, then collection waves.

### How to block it

Add to your `robots.txt`:

```
User-agent: WhoFeedsTheMachineBR
Disallow: /
```

The crawler follows the rule from its next visit. A refusal is also data for the research: the site is recorded as blocking this crawler.

### Contact

whofeedsthemachinebr@gmail.com
