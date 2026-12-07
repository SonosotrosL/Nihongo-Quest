# Nihongo Quest · 日本語クエスト

Site pessoal para acompanhar os estudos de japonês: missões diárias, sequência, XP, Dojo (kanji, escuta e digitação), mapa de metas e conquistas.

Site estático (sem build). O progresso fica no navegador e, com a conta conectada, também no Supabase.

## Salvamento online (Supabase)

1. Crie um projeto em <https://supabase.com> (plano gratuito).
2. **SQL Editor > New query**: cole o conteúdo de `supabase.sql` e rode.
3. **Authentication > Users > Add user**: crie o seu usuário (e-mail e senha) marcando *Auto Confirm User*.
4. **Authentication > Sign In / Providers**: desligue *Allow new users to sign up* para ninguém mais criar conta.
5. **Project Settings > API**: copie a **Project URL** e a chave **anon public**.
6. Preencha `config.js` com esses dois valores e faça o commit. A Vercel republica sozinha.
7. Abra o site, clique em **Entrar para salvar online** (canto superior direito) e entre com o usuário do passo 3.

A chave `anon` é pública por design. Os dados são protegidos por RLS: cada usuário só acessa a própria linha da tabela `progress`. Nunca use a chave `service_role` no site.

### Como funciona a sincronização
- O navegador guarda uma cópia local e envia as mudanças ao Supabase poucos segundos depois.
- Ao abrir o site (ou voltar para a aba) ele busca a versão online e mescla: os dias mais recentes de cada aparelho prevalecem, conquistas e recordes nunca diminuem.
- Sem internet o site continua funcionando e sincroniza quando voltar.
- **Exportar backup** (rodapé) continua disponível.
