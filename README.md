# Recibos

Dashboard pessoal de recibos de vencimento: bruto, líquido, subsídios, descontos e taxas por hora, mês a mês.

## Dados

O repo não guarda dados. A página lê a view `mensal_consolidado` do projeto Supabase "Baseline" (antes "Income") com supabase-js e a publishable key. O RLS só deixa ler ao dono, por isso sem login a página não mostra nada. O schema vive no repo `sync_hub` (`supabase/migrations/20261121_043_recibos_payslips.sql`).

Corre na mesma origem do GitHub Pages que a PWA `baseline` e usa a chave de sessão por omissão do supabase-js, por isso partilha o login. Não há keep-alive: o Baseline tem actividade própria.

## Correr

É HTML, CSS e JS sem build. Serve a pasta com qualquer servidor estático:

```bash
python -m http.server 8000
```

Abre `http://localhost:8000` e entra com email e password da conta Supabase.

Em produção corre no GitHub Pages, a partir do branch `main`.

## Licença

MIT
