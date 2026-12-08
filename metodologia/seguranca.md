# Segurança

Segurança é requisito desde a concepção, não uma etapa final.

## Checklist mínimo
- [ ] Segredos e credenciais ficam em variáveis de ambiente/gerenciador de segredos.
- [ ] Arquivos de ambiente reais estão ignorados pelo Git; existe apenas exemplo sem valores secretos.
- [ ] Acesso segue o princípio do menor privilégio.
- [ ] Autorização é validada no servidor/banco, não apenas escondendo botões na interface.
- [ ] Entradas são validadas e dados de saída tratados adequadamente.
- [ ] Regras de banco e armazenamento foram revisadas.
- [ ] Dependências são necessárias e têm origem confiável.
- [ ] Logs não expõem senhas, tokens ou dados pessoais desnecessários.
- [ ] Fluxos de recuperação de conta e exclusão foram considerados.
- [ ] Backup e restauração foram avaliados.
- [ ] Dados de clientes não são usados em testes ou demonstrações sem autorização e proteção adequada.

## Aplicações com múltiplos usuários
- Garantir isolamento dos dados por usuário, organização ou perfil.
- Testar tentativas de acessar registros de outra conta.
- Validar permissões em cada operação de leitura, escrita, edição e exclusão.
- Definir papéis administrativos explicitamente e registrar ações críticas quando necessário.

## Publicação e incidentes
- Separar ambientes de desenvolvimento e produção.
- Restringir acesso a painéis e credenciais.
- Atualizar dependências com revisão e testes.
- Definir como revogar chaves, responder a incidentes e restaurar serviço.
- Não publicar informações confidenciais em README, issues, screenshots ou logs.
