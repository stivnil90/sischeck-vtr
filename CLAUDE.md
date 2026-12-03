# SisCheck-VTR — instruções para o Claude

App de **vistoria de viaturas (check-in do motorista)** e **gestão da frota** do 39º BPM.
Produção: https://sischeck-vtr.vercel.app · Usuário: Fabricio (stivnil90). Responder sempre em **português**.

## Arquitetura
- **Front estático** em `site/` (sem framework): `index.html`, `js/app.js` (toda a lógica, módulo ES),
  `js/config.js` (URL + chave anon do Supabase — pública por design). Ícones Lucide e supabase-js via CDN com versão fixa.
- **CSS:** Tailwind 3.4.17 compilado no build (`npm run build` → `site/assets/app.css`, não versionado).
  Fonte em `src/input.css`; classes de componente: `.lbl .inp .card .kpi .btn-gold .tab-btn .modal`.
  Classes montadas em JS precisam aparecer **literais** no código (o Tailwind varre `site/**/*.{html,js}`).
- **Vercel** (projeto `sischeck-vtr`, team `stivnil90`): cada push no GitHub publica. `main` = produção;
  qualquer outro ramo gera **prévia**. `vercel.json` define build e headers.
- **Supabase** (projeto `xwfepsiiwukkuragnulb`, região sa-east-1). Fonte da verdade do banco = migrações aplicadas
  no projeto (`list_migrations`). Os arquivos `supabase/schema.sql` e `funcoes_storage.sql` são **referência antiga**;
  `supabase/migrations/` só tem parte do histórico.
- `legado/` (repo) e schema `legado` (banco): versões antigas, só referência. Não publicar nem usar.

## Modelo de acesso (não quebrar)
- **Motorista = anon, sem conta.** Lê `viaturas`, `checklist_itens` e `avisos` ativos; envia fotos para
  `storage/vistorias/envios/...`; grava vistoria **só** pela RPC `finalizar_vistoria(p jsonb)`.
- **Chefe de Transporte = usuário autenticado presente em `public.admins`** (`is_admin()`).
  E-mail pré-autorizado: transporte39batalhao@gmail.com (tabela `admins_convites` + trigger em `auth.users`).
- **RLS ligado em todas as tabelas.** Nada de política "acesso livre". Escritas sensíveis só via RPC `security definer`
  com `set search_path = ''`.
- **Storage privado.** Anon só lê **miniaturas sem carimbo** de avarias em aberto (`miniatura_publica`).
  **Nunca** liberar ao motorista a foto original: o carimbo traz o nome de quem apontou.

## Regras de negócio
- **Vistoria** (4 passos): identificação + VTR + KM + combustível → 4 fotos → checklist → revisão + assinatura.
  O servidor valida tudo, grava a hora oficial, gera o protocolo `VST-AAAA-NNNNNN` e atualiza `viaturas.km_atual`.
- **KM:** não pode diminuir; no máximo +5.000 km por vistoria (exceto VTR com KM 0 = primeira medição).
  No app, salto > 1.000 km pede confirmação ao motorista.
- **Correção de KM:** só o Chefe, pela RPC `corrigir_km_vistoria` (histórico em `km_correcoes`). Vistorias não se editam
  por outro caminho.
- **Avaria não comunicada (`sinistros`):** alteração do checklist que não constava na vistoria anterior, ou avaria nova
  em `avarias` (lataria etc., com foto obrigatória). Responsável a apurar = condutor da vistoria anterior.
  Avaria já registrada → motorista confirma ("Confirmo, ainda presente" → `avaria_confirmacoes`), não duplica.
  O Chefe dá baixa (reparada/descartada com motivo).
- **Óleo:** troca a cada **10.000 km** e também por **tempo** (180 dias por padrão), o que vencer primeiro.
  Sem troca registrada: só orientação pela próxima marca de 10.000 km do odômetro.
  A vistoria **não** conta como troca. Troca é registrada pelo Chefe (`trocas_oleo`).
- **Frota:** 9 Renault Duster (prefixos 8.20331 [Comando], 8.20332–8.20335, 8.20384–8.20387).
  As 4 VTR-xxxx de exemplo estão "baixada" (não apagar).

## Como trabalhar neste repo
1. Mudanças: criar **ramo**, testar na **prévia da Vercel** e só então levar para `main`.
   Antes de começar, conferir se há ramos ou prévias de outras sessões (`git ls-remote --heads`, deploys da Vercel).
2. Banco: mudanças por **migração** (salvar o SQL também em `supabase/migrations/AAAAMMDD_nome.sql`).
   Antes de `create or replace` de uma função, ler a definição atual no banco: outra sessão pode tê-la mudado.
3. Testar RPC e RLS com `begin; set local role anon; ... ; rollback;`. Depois de testes, voltar a sequência
   `vistorias_protocolo_seq` se ela avançou sem gravar.
4. Rodar local: `npm install && npm run dev` e servir `site/` (ex.: `npx serve site`).
5. Nunca pedir nem gravar senhas no código ou no chat. Segredos de Edge Function: o usuário digita no painel do Supabase.

## Pendências
- **E-mail ao Chefe** (Edge Function `notificar-avaria` + trigger `tg_notificar_sinistro` via pg_net): pronto, mas sem
  efeito até o secret `GMAIL_APP_PASSWORD` (senha de app de 16 letras do Gmail) ser configurado. Adiado pelo usuário.
- **Miniaturas** das avarias antigas (registradas antes de 03/12/2026, sem `foto_mini_path`): gerar a partir da original
  cortando a faixa do carimbo.
- Modo offline (PWA com fila de envio).
- Repositório GitHub está **público**: sugerido tornar privado.
