

## Diagnóstico: o que já existe vs. o que falta

O projeto **já possui** a maior parte da infraestrutura de convites:

| Componente | Status |
|---|---|
| Edge Function `invite-member` | Existe, mas usa `getClaims()` (API inexistente no supabase-js v2) |
| Tabela `invitations` | Existe com RLS (admins insert/delete, org members select) |
| UI de convite na página `/team` | Existe (campo email + select role + botão) |
| Tracking de aceite (trigger) | Ausente |

**Não faz sentido criar uma segunda Edge Function `invite-user` nem uma tabela `pending_invites`** -- isso duplicaria o sistema existente. O plano corrige e completa o que já existe.

---

## Plano de implementação

### 1. Corrigir a Edge Function `invite-member`

A função atual usa `anonClient.auth.getClaims(token)` que não existe na API do supabase-js v2. Substituir por `anonClient.auth.getUser()` para obter o ID do chamador.

Arquivo: `supabase/functions/invite-member/index.ts`
- Remover as linhas que chamam `getClaims`
- Usar `getUser()` para extrair `user.id` como `callerId`
- Manter toda a lógica de verificação de role via `user_roles` (já correta)
- Manter o registro em `invitations` (já existe)
- Deploy da função após a correção

### 2. Adicionar trigger para marcar convite como aceito

Criar migration com trigger na tabela `profiles` (que é populada pelo `handle_new_user`) para atualizar `invitations.accepted_at` quando um novo perfil for criado com email correspondente a um convite pendente.

```sql
CREATE OR REPLACE FUNCTION public.mark_invitation_accepted()
RETURNS trigger LANGUAGE plpgsql SECURITY DEFINER
SET search_path = 'public' AS $$
BEGIN
  UPDATE public.invitations
  SET accepted_at = now()
  WHERE email = NEW.email
    AND accepted_at IS NULL;
  RETURN NEW;
END;
$$;

CREATE TRIGGER on_profile_created_mark_invite
  AFTER INSERT ON public.profiles
  FOR EACH ROW
  EXECUTE FUNCTION public.mark_invitation_accepted();
```

### 3. Nenhuma alteração no frontend

A página `/team` já possui:
- Card de convite com campo email, select de role (member/admin), botão "Convidar"
- Listagem de convites pendentes com opção de cancelar
- Listagem de membros com alteração de role e remoção
- Verificação `isAdmin` para exibir controles

**Nenhum componente novo é necessário.**

---

## Resumo das mudanças

| Ação | Tipo |
|---|---|
| Corrigir `getClaims` → `getUser` na Edge Function | Edição de arquivo + deploy |
| Trigger `mark_invitation_accepted` | Migration SQL |

Total: 2 alterações pontuais. O fluxo completo (admin convida → email enviado → usuário clica → perfil criado → convite marcado aceito) ficará funcional.

