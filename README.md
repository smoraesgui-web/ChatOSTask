# StartHub OS — versão corrigida com banco compartilhado

Esta versão mantém o visual e o login da versão que já funcionou, mas corrige o problema principal:

- antes os dados ficavam no navegador de cada pessoa;
- agora todos os dados principais ficam na tabela `app_state` do Supabase.

## Passos

1. No Supabase, abra o SQL Editor.
2. Rode o conteúdo de `database.sql`.
3. Suba `index.html` no mesmo repositório do GitHub.
4. A Vercel fará o deploy automaticamente.

## Acessos

- admin@starthub.com / 123456
- mirely@starthub.com / 123456
- bianka@starthub.com / 123456
- isabella@starthub.com / 123456

## Importante

Esta é uma correção prática para compartilhar os dados entre computadores.
Ela usa Supabase como banco central para o estado do sistema.
