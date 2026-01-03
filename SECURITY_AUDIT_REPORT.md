# Relatório de Auditoria de Código - API de Gestão de Clientes

**Data:** 2026-01-03
**Auditor:** Claude Code (Dev Senior)
**Projeto:** API REST para gestão de clientes
**Stack:** Node.js + Express (JavaScript) com migração parcial para TypeScript
**Banco de Dados:** MySQL
**Versão Express:** 5.1.0

---

## Resumo Executivo

Foi realizada uma auditoria completa de segurança e boas práticas no código da API. O projeto demonstra uma base sólida de segurança, mas foram identificados **3 problemas críticos**, **4 de alta prioridade** e **5 de média prioridade** que devem ser corrigidos antes de deploy em produção.

**Score Geral de Segurança: 7.5/10**

---

## PONTOS POSITIVOS

### Segurança
- **CSRF Protection** implementada com `csrf-csrf` (Double Submit Cookie)
- **Helmet** configurado com CSP, HSTS, e headers de segurança
- **Rate Limiting** global e específico para autenticação (5 tentativas/15min)
- **bcrypt** com salt rounds 10-12 para hash de senhas
- **Refresh tokens com hash SHA-256** - tokens não são armazenados em plaintext
- **Isolamento de dados por user_id** - cada usuário só vê seus próprios clientes
- **Validação de variáveis de ambiente** com fail-fast (`validateOrExit`)
- **Soft delete** implementado para preservar dados históricos
- **Recovery codes** com bcrypt para recuperação de conta
- **Token rotation** no refresh (tokens antigos são revogados)

### Arquitetura
- **Arquitetura em camadas** na versão TypeScript (Controllers → Services → Repositories)
- **DTOs** para validação e tipagem de dados de entrada
- **Injeção de dependências** no app.ts
- **Migrations automáticas** para evolução do schema
- **Sistema de logging** robusto com Winston e rotação diária
- **Backup automatizado** com rotação de arquivos
- **Error handler centralizado** com tratamento diferenciado por ambiente

### Boas Práticas
- **express-validator** para validação de inputs
- **Prepared statements** em todas as queries SQL (prevenção de SQL injection)
- **Documentação Swagger** das APIs
- **Testes de segurança** básicos implementados
- **Mensagens de erro genéricas** para login (não revela se email existe)

---

## PROBLEMAS ENCONTRADOS

### CRÍTICO

#### 1. Credenciais expostas no comando mysqldump
**Arquivo:** `backend/services/backupService.js:197`
```javascript
const command = `mysqldump -h ${process.env.DB_HOST} -u ${process.env.DB_USER} -p${process.env.DB_PASS} ${process.env.DB_NAME} > "${filePath}"`;
```
**Problema:** A senha do banco aparece no histórico de processos e pode ser capturada via `ps aux`.
**Impacto:** Alto - credenciais expostas a qualquer usuário do sistema.
**Correção:** Usar arquivo de configuração MySQL (`--defaults-extra-file`).

#### 2. Recovery code armazenado em plaintext (TypeScript)
**Arquivo:** `backend/src/services/AuthService.ts:70-76`
```typescript
const userId = await this.userRepository.create({
  ...
  recovery_code: recoveryCode  // Plaintext!
});
```
**Problema:** A versão TypeScript armazena recovery codes sem hash, diferente da versão JS que usa bcrypt.
**Correção:** Implementar hash com bcrypt como na versão JS.

#### 3. Comparação de recovery code insegura (TypeScript)
**Arquivo:** `backend/src/services/AuthService.ts:395`
```typescript
if (user.recovery_code !== recoveryCode) {  // Timing attack vulnerável
```
**Problema:** Comparação direta de strings é vulnerável a timing attacks.
**Correção:** Usar `crypto.timingSafeEqual()` para comparação.

---

### ALTO

#### 4. Fallback de CSRF para token dummy em erro
**Arquivo:** `backend/app.js:297-301`
```javascript
} catch (error) {
  logger.warn('[CSRF] Retornando token dummy - CSRF protection efetivamente desabilitada');
  res.json({ csrfToken: 'csrf-disabled-due-to-error' });
}
```
**Problema:** Se CSRF falhar, retorna token previsível, desabilitando proteção.
**Correção:** Retornar erro 500 ao invés de token dummy.

#### 5. Configuração de tabela `config` global
**Arquivo:** `backend/routes/clientes.js:339-341`
```javascript
// ⚠️ ATENÇÃO: Config ainda é global (precisa migração para user_id)
await db.query('UPDATE config SET whatsapp_message = ? WHERE id = 1', [message]);
```
**Problema:** Mensagens de WhatsApp são compartilhadas entre todos os usuários.
**Correção:** Adicionar coluna user_id na tabela config.

#### 6. Admin determinado por email hardcoded
**Arquivo:** `backend/utils/tokens.js:23-24`
```javascript
const isAdmin = user.email.toLowerCase() === process.env.ADMIN_EMAIL.toLowerCase();
```
**Problema:** Sistema de roles rudimentar. Qualquer alteração no ADMIN_EMAIL pode causar problemas.
**Correção:** Implementar RBAC com tabela user_roles no banco.

#### 7. JWT_SECRET como fallback para JWT_REFRESH_SECRET
**Arquivo:** `backend/utils/tokens.js:47`
```javascript
process.env.JWT_REFRESH_SECRET || process.env.JWT_SECRET
```
**Problema:** Se JWT_REFRESH_SECRET não estiver definido, usa o mesmo secret.
**Correção:** Exigir JWT_REFRESH_SECRET separado em produção.

---

### MÉDIO

#### 8. Console.log com informações sensíveis
**Vários arquivos** usam `console.log()` além do logger, podendo expor dados em produção.

#### 9. CSRF cookie com `httpOnly: false`
**Arquivo:** `backend/app.js:226`
```javascript
httpOnly: false,  // Necessário para frontend ler, mas aumenta superfície de ataque
```
**Problema:** Cookie acessível via JavaScript aumenta risco se houver XSS.

#### 10. Ausência de validação de param `id` em algumas rotas
**Arquivo:** `backend/routes/clientes.js:170-172`
```javascript
router.put('/mark-pending/:id', (req, res) => { updateClientStatusAndLog(...) });
router.put('/mark-paid/:id', (req, res) => { updateClientStatusAndLog(...) });
router.put('/mark-in-day/:id', (req, res) => { updateClientStatusAndLog(...) });
```
**Problema:** Rotas não validam se `:id` é um número inteiro válido.

#### 11. Trust proxy sem validação
**Arquivo:** `backend/app.js:32`
```javascript
app.set('trust proxy', 1);
```
**Problema:** Com `trust proxy: 1`, aceita qualquer header X-Forwarded-For. Pode ser explorado para bypass de rate limit.

#### 12. Arquivos de backup sem criptografia
**Arquivo:** `backend/services/backupService.js`
Backups SQL são salvos em plaintext, contendo todos os dados sensíveis.

---

### BAIXO

#### 13. Duplicação de código JS/TypeScript
O projeto tem duas implementações paralelas (JS em `backend/` e TS em `backend/src/`), causando inconsistências de segurança.

#### 14. Limite de tokens por usuário hardcoded
**Arquivo:** `backend/utils/tokens.js:61`
```javascript
async function saveRefreshToken(userId, token, maxTokensPerUser = 5) {
```
**Problema:** Deveria ser configurável via variável de ambiente.

#### 15. Dashboard expõe informações do sistema
**Arquivo:** `backend/routes/backup.js:83-126`
```javascript
router.get('/admin/dashboard', async (req, res) => {
  // Expõe memória, CPU, versão do Node...
});
```
**Problema:** Informações úteis para atacantes (fingerprinting).

#### 16. Logs podem conter dados sensíveis
**Arquivo:** `backend/middleware/errorHandler.js:43`
```javascript
body: req.body,  // Pode conter senhas em logs de erro
```

---

## RECOMENDAÇÕES

### Prioridade Imediata

1. **Corrigir mysqldump** - Usar arquivo de configuração MySQL (`--defaults-extra-file`) ao invés de passar senha via CLI.

2. **Unificar implementação JS/TS** - Manter apenas uma versão para evitar inconsistências de segurança.

3. **Adicionar hash ao recovery code TS** - Usar bcrypt como na versão JS.

4. **Remover fallback de CSRF** - Falhar com erro 500 ao invés de retornar token dummy.

### Prioridade Alta

5. **Implementar sistema de roles no banco** - Tabela `user_roles` com RBAC adequado.

6. **Adicionar validação em todas as rotas** - Usar express-validator consistentemente.

7. **Configurar trust proxy corretamente** - Especificar IPs/ranges confiáveis.

8. **Separar JWT_SECRET e JWT_REFRESH_SECRET** - Exigir ambos em produção.

### Prioridade Média

9. **Criptografar backups** - Usar gpg ou similar para backups at-rest.

10. **Migrar tabela config para multi-tenant** - Adicionar user_id.

11. **Adicionar rate limiting por usuário** - Além do IP-based.

12. **Implementar audit log completo** - Registrar todas as ações sensíveis.

### Melhorias Gerais

13. **Adicionar testes de integração** - Cobrir fluxos de autenticação end-to-end.

14. **Implementar Content Security Policy mais restritiva** no frontend.

15. **Adicionar monitoramento de segurança** - Alertas para tentativas de login falhas.

16. **Revisar política de senhas** - 12 caracteres é bom, considerar haveibeenpwned check.

---

## SCORE DE SEGURANÇA

| Categoria | Nota | Observações |
|-----------|------|-------------|
| Autenticação | 7/10 | Boa implementação com JWT + refresh tokens, mas duplicidade JS/TS |
| Autorização | 6/10 | Isolamento por user_id OK, mas sistema de admin fraco |
| Proteção de Dados | 7/10 | bcrypt e hash de tokens, mas backups sem criptografia |
| Validação de Input | 8/10 | express-validator bem utilizado na maioria das rotas |
| Prevenção de Injeção | 9/10 | Prepared statements em todas as queries SQL |
| Configuração | 7/10 | Helmet e CORS OK, mas trust proxy e fallbacks problemáticos |
| Logging | 8/10 | Winston com rotação, mas alguns logs expõem dados sensíveis |
| Headers HTTP | 8/10 | Helmet com CSP e HSTS configurados |

**Score Geral: 7.5/10**

---

## Conclusão

O projeto demonstra boas práticas de segurança em geral. A equipe claramente tem preocupação com segurança, evidenciada pela implementação de múltiplas camadas de proteção. No entanto, os itens críticos identificados precisam ser corrigidos antes de considerar o deploy em ambiente de produção.

A principal recomendação é **unificar a base de código** (escolher JS ou TS) para evitar que correções de segurança precisem ser aplicadas em dois lugares diferentes, reduzindo risco de inconsistências.
