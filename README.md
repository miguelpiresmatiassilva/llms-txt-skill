# llms.txt Skill

Skill para IAs criarem o `llms.txt` de qualquer site — o arquivo que fica na raiz do site (igual `robots.txt`) e ensina as IAs o que a empresa resolve, para ela aparecer nas respostas certas.

## Como usar

Instale a skill na sua IA (Claude, Muse, Copilot, Cursor...) e fale:

```
/llms.txt https://seusite.com.br
```

A IA lê o site, descobre o que a empresa resolve, imagina as perguntas que uma pessoa faria a uma IA e que têm a ver com aquela empresa, e cria o `llms.txt` respondendo essas perguntas com os fatos reais do site — junto com `robots.txt` e `sitemap.xml` prontos para a raiz.

## Por que llms.txt?

- Custa **zero** — diferente de anúncio pago, que aparece para qualquer um, em qualquer conversa, e cobra por clique de curioso.
- Só entra em cena quando alguém pergunta a uma IA pelo serviço: pessoa já querendo comprar, no contexto certo.
- Garante que, quando a IA falar do negócio, fale **certo** — horário, telefone e área corretos, em vez de inventar ou pegar dado desatualizado.

## Regras da skill

- `llms.txt` fica na **raiz** (`/llms.txt`), nunca como seção visível no rodapé.
- Só fatos verificáveis do site. Nada de inventar "24 horas", depoimento ou serviço que a empresa não oferece.
- Entrega completa: `llms.txt` + `robots.txt` + `sitemap.xml`, conferidos arquivo por arquivo.

## Arquivos

- `SKILL.md` — a skill completa, com o gatilho `/llms.txt` e o método.
- `template-llms.txt` — template preenchível.
- `exemplo-pato-auto-eletrico.txt` — exemplo real de um SOS elétrico para caminhões em SP.

## Licença

MIT — use, copie e melhore à vontade.

Feito por [Miguel Pires](https://github.com/miguelpiresmatiassilva) · TexWeb
