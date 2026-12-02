# domus-email

Worker da Cloudflare que recebe os e-mails de código de streaming do **[Domus](https://github.com/usedomus/domus)** e manda o código para o app.

Cada compartilhamento de streaming no Domus tem um endereço próprio (`<código>@<seu domínio>`). Quando o serviço de streaming manda o código de login para esse endereço, o **Email Routing** da Cloudflare entrega o e-mail a este Worker. Ele reconhece o remetente, tira o código ou o link do texto e envia para a edge function `streaming-code-intake` do Supabase. Quem tem acesso ao compartilhamento vê o código na tela **Casa › Streaming**.

Como funciona, a configuração completa e a tela do app estão na documentação:

- [Cloudflare](https://docs.usedomus.app/cloudflare): Email Routing, secret e publicação.
- [Streaming](https://docs.usedomus.app/funcionalidades/casa/streaming): a funcionalidade no app.

## Rodar e publicar

```bash
npm install
npm run test:parsers   # testes dos parsers de remetente e código
npm run typecheck
npx wrangler secret put STREAMING_INTAKE_SECRET --config wrangler.toml --name domus-streaming-email
npm run deploy
```

- `STREAMING_INTAKE_URL`, em `wrangler.toml`, aponta para a function `streaming-code-intake` do seu projeto Supabase.
- `STREAMING_INTAKE_SECRET` é o mesmo valor do secret de mesmo nome na function.
- No painel da Cloudflare: Email Routing › Routing Rules › **Catch-all** › Send to a Worker › `domus-streaming-email`.

Remetentes conhecidos ficam em `SERVICE_DOMAINS`, em `src/parsers.ts`. Para um serviço novo, inclua o domínio e um teste em `test/run-parser-tests.ts`.

## Licença

[PolyForm Noncommercial 1.0.0](LICENSE.md), a mesma do Domus.
