# Infraestrutura, publicação e manutenção

## Planejamento da infraestrutura
Mapear cada componente e seu fornecedor:
- Hospedagem de frontend e backend.
- Banco de dados e armazenamento de arquivos.
- Autenticação, e-mail, mensagens e integrações.
- Domínio, DNS e certificados.
- Monitoramento, logs e backup.

Para cada serviço, registrar finalidade, responsável, plano, limites, custo estimado, forma de cobrança e alternativa de saída.

## Ambientes
Quando aplicável, separar:
- **Desenvolvimento:** uso local e dados fictícios.
- **Preview/homologação:** validação antes de produção.
- **Produção:** ambiente real, com acesso e segredos restritos.

Nunca copiar credenciais ou dados reais de produção para ambientes menos protegidos.

## Antes do deploy
- [ ] Build e testes concluídos.
- [ ] Variáveis de ambiente configuradas no provedor.
- [ ] Domínio e HTTPS verificados, quando aplicáveis.
- [ ] Migrações e alterações de dados planejadas.
- [ ] Regras de acesso revisadas.
- [ ] Logs e monitoramento disponíveis.
- [ ] Plano de rollback conhecido.
- [ ] Smoke test preparado para os fluxos principais.

## Após publicar
- Confirmar que a versão publicada corresponde ao commit esperado.
- Testar login, operações críticas e integrações.
- Verificar logs, erros e consumo de recursos.
- Registrar data, versão e mudanças.
- Comunicar limitações ou interrupções relevantes.

## Manutenção
- Monitorar disponibilidade, falhas e custos.
- Manter dependências e runtimes atualizados com cautela.
- Fazer backup conforme criticidade e testar restauração.
- Revisar acessos e credenciais periodicamente.
- Planejar descontinuação de serviços e migrações.
- Preservar compatibilidade para clientes e usuários existentes.
