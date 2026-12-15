# Oi, sou Vilson Sampaio 👋

Sou de Camaçari, Bahia, e curso Sistemas de Informação na UFBA. Trabalho como **desenvolvedor front-end na Studio Sol**, no Cifra Club e no Letras.mus.br. Minha stack principal é React, Next.js e TypeScript. Também desenvolvo aplicações full stack como freelancer.

[LinkedIn](https://www.linkedin.com/in/vilsonsampaio/) · [E-mail](mailto:vilson.sampaio04@gmail.com)

## O que desenvolvo

- **Cifra Club** — Implementei a persistência das preferências de leitura entre cifras com React Context. Também mantive as configurações na URL para que quem recebe o link veja a cifra com os mesmos ajustes.
- **Letras.mus.br** — Integrei Apple Pay e Google Pay ao fluxo de assinatura com Stripe. O modal exibe os preços retornados pela API.
- **Projetos freelance** — Criei uma plataforma para uma agência compartilhar posts com clientes e receber feedback antes da publicação. Desenvolvi a API de uma versão anterior com Node.js, Express e Prisma.

## Como automatizei o processamento de vídeos

Na plataforma de aprovação, o envio de um vídeo ao Amazon S3 dispara uma função Lambda que inicia a conversão no MediaConvert. Quando o vídeo fica pronto, o EventBridge aciona uma função que avisa a aplicação por meio de um webhook autenticado. A aplicação registra a versão otimizada no PostgreSQL com Prisma.
