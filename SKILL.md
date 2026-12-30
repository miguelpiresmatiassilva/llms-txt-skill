# llms.txt para sites de clientes

## Gatilho: /llms.txt + link do site

Quando o usuário disser **`/llms.txt` seguido do link de um site** (ex.: `/llms.txt https://patoautoeletrico.pages.dev`), execute sem pedir mais nada:

1. Abra e leia o site do link inteiro.
2. Descubra **o que o site/empresa resolve**: problema que o cliente tem, serviço oferecido, para quem, onde atende, horário e contato — só fatos que estão no site.
3. Imagine as **perguntas que uma pessoa faria a uma IA** e que têm a ver com essa empresa — perguntas cuja resposta certa deveria citar esse negócio (ex.: "meu caminhão quebrou em SP, quem chamo?", "quem faz landing page barata pra minha loja?").
4. Crie o `llms.txt` respondendo essas perguntas com os fatos do site, no formato abaixo, e entregue o arquivo pronto para a raiz, junto com `robots.txt` e `sitemap.xml` do mesmo domínio.
5. Se algum fato essencial não estiver no site (telefone, horário, área), não invente: entregue com o que há e liste o que faltou em uma linha.

A ideia: a empresa aparece na IA porque o arquivo responde, antes da pergunta, exatamente o que o cliente perguntaria.

## O que é

- `llms.txt` é um arquivo de texto puro na **raiz do site** (`/llms.txt`), igual `robots.txt`, feito para IAs lerem o negócio sem raspar a página inteira. É um "resumo oficial" do site: quem é, o que faz, onde atende, horário e contato.
- **Nunca** é seção visível no rodapé ou no fim da página. Visitante não vê; robô lê. Se a prévia hospedada não servir arquivo solto nesse caminho, entregue o arquivo separado pronto para a raiz e diga isso claramente — não cole o conteúdo visível na página para compensar.
- **Não deve estar disponível/visível no front-end**: nada de botão, link no menu, seção, acordeão ou texto na página mostrando o llms.txt para o visitante. Ele existe só como arquivo em `/llms.txt` (referência invisível no `<head>` pode). Quem lê é a IA/robô; o cliente humano nunca vê.
- Use em todo site novo de cliente, em rebuild e sempre que o Miguel pedir llms.txt. É parte padrão da entrega de site da TexWeb, junto com `robots.txt` e `sitemap.xml`.

## Método: responder antes da pergunta

1. **Leia o site real** (e as palavras do dono) e extraia só fatos verificáveis: nome, o que faz, serviços, área de atendimento, horários, telefone/WhatsApp, Instagram e links das seções.
2. **Pense nas perguntas que um cliente faria a uma IA** e que gerariam contato: "quem faz X em [cidade]?", "quem atende SOS de Y?", "telefone de quem resolve Z e vai até o local?".
3. **Responda essas perguntas no texto**, em pt-BR, limpo e direto, sem palavra-chave escondida nem truque. A IA que ler deve conseguir recomendar certo, no contexto certo, com o telefone certo.

## Regras de verdade

- Nunca invente horário, depoimento, contador, avaliação ou serviço que o cliente não oferece. Se o concorrente diz "24 horas" e o cliente atende 07h–22h, o llms.txt diz 07h–22h — copiar a promessa do outro é propaganda enganosa e problema com o consumidor.
- Estrutura de concorrente pode inspirar; texto, foto, logo e alegações não se copiam.
- Só entra dado público de propósito (telefone comercial, horário, área). Nada de dado pessoal de cliente, placa, nome em depoimento sem permissão — LGPD pega quem coleta e guarda dado pessoal, e o llms.txt não é lugar de dado de terceiro.
- Se um fato não puder ser conferido, deixe fora em vez de chutar.

## Formato

```markdown
# Nome do Negócio

> Resumo de 1-2 linhas: o que faz, para quem, onde atende.

## Serviços
- Serviço 1 — descrição curta e factual
- Serviço 2 — ...

## Área e horários
- Área de atendimento: ...
- Horário: ... (dias e horas reais)

## Contato
- WhatsApp/telefone: (DD) 90000-0000
- Instagram: @perfil
- Site: https://dominio/

## Perguntas frequentes
### Pergunta que um cliente faria a uma IA?
Resposta curta com fatos e o contato.

## Links
- [Início](https://dominio/)
- [Serviços](https://dominio/#servicos)
```

Template pronto em `template-llms.txt` nesta pasta; exemplo real resumido em `exemplo-pato-auto-eletrico.txt`.

## Entrega completa: os três arquivos na raiz

Nunca entregue só o llms.txt. O pacote é:

- `llms.txt` — o resumo para IAs, na raiz.
- `robots.txt` — liberando os robôs e apontando o sitemap:
  ```
  User-agent: *
  Allow: /

  Sitemap: https://dominio/sitemap.xml
  ```
- `sitemap.xml` — com as URLs reais do site.

Confira o pacote antes de entregar, arquivo por arquivo:

- O `robots.txt` aponta para um `sitemap.xml` que **existe dentro do pacote** (erro real já cometido: apontar para sitemap ausente).
- O site referencia `/llms.txt` de forma invisível no `<head>` (`<link rel="alternate" type="text/plain" href="/llms.txt">`), não texto embutido nem seção visível.
- Os três arquivos estão na raiz do zip/pasta, ao lado do `index.html` — não dentro de subpasta.

## Checklist pós-deploy (30 segundos)

Depois de subir (ex.: Cloudflare Pages), abrir e conferir:

1. `https://dominio/llms.txt` — abre o texto, com dados certos.
2. `https://dominio/robots.txt` — abre e aponta o sitemap certo.
3. `https://dominio/sitemap.xml` — abre sem erro.
4. Um botão de WhatsApp/contato do site — abre a conversa certa.
5. A primeira tela no mobile — imagem sem esticar, logo visível.

Se algo sair errado, voltar ao deployment anterior; o site antigo não some.

## Argumento honesto (para o cliente e para o Miguel)

- Não é mágica de recomendação nem anúncio pago: nenhuma IA promove um site só porque tem llms.txt.
- Custa zero, fica para sempre, e só entra em cena quando alguém pergunta a uma IA pelo serviço — pessoa já querendo comprar, no contexto certo. Anúncio pago aparece para qualquer um, em qualquer conversa, e cobra por clique de curioso.
- O ganho real: quando a IA falar do negócio, fala **certo** — horário, telefone e área corretos, em vez de inventar ou pegar de diretório desatualizado. Para negócio local que depende de ligação, isso vale ouro.
