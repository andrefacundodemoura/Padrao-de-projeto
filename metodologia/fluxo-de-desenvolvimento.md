# Fluxo de desenvolvimento

Este documento detalha as etapas do padrão. As entregas podem ser proporcionais ao tamanho e ao risco do projeto, mas decisões importantes não devem ficar implícitas.

## 1. Ideia e oportunidade
- Descrever o problema em linguagem simples.
- Identificar quem sente o problema e em qual contexto.
- Registrar como a pessoa resolve isso hoje.
- Explicar por que a solução proposta seria melhor.
- Separar fatos, hipóteses e dúvidas a validar.

**Saída:** resumo da ideia e hipótese de valor.

## 2. Definição do produto
- Definir objetivo, público-alvo e proposta de valor.
- Listar funcionalidades essenciais e desejáveis.
- Definir o que não fará parte da primeira versão.
- Identificar regras de negócio e restrições.
- Definir indicadores de sucesso, quando aplicável.

**Saída:** documento de definição do projeto e escopo da primeira versão.

## 3. Nome e posicionamento
- Criar alternativas e escolher um nome.
- Verificar conflitos relevantes, disponibilidade de domínio e identificadores sociais.
- Definir descrição curta, posicionamento e tom de comunicação.
- Registrar se o nome é provisório ou definitivo.

**Saída:** nome e apresentação do projeto.

## 4. Identidade visual
- Definir conceito e referências.
- Criar logotipo e versões necessárias.
- Definir cores primária, secundária, terciária, neutras e cores de estado.
- Definir tipografia, ícones, espaçamentos e estilo de componentes.
- Testar contraste, legibilidade e aplicação em telas pequenas.
- Documentar códigos HEX/RGB e regras de uso.

**Saída:** guia de identidade visual.

## 5. Requisitos e experiência
- Mapear jornadas e perfis de usuário.
- Descrever telas, estados vazios, erros e carregamento.
- Priorizar requisitos funcionais e não funcionais.
- Definir permissões por perfil.
- Escrever critérios de aceite testáveis.

**Saída:** backlog priorizado e fluxos principais.

## 6. Arquitetura
- Definir tipo de aplicação e limites entre componentes.
- Identificar frontend, backend, APIs, integrações e tarefas assíncronas.
- Escolher linguagem, framework e bibliotecas essenciais.
- Definir estrutura de pastas, padrões de código e tratamento de erros.
- Registrar alternativas e motivos da escolha.

**Saída:** arquitetura técnica inicial.

## 7. Dados, autenticação e autorização
- Identificar quais dados serão armazenados e por quê.
- Avaliar banco relacional, documental, local ou ausência de persistência.
- Modelar entidades, relações, índices e ciclo de vida dos dados.
- Definir autenticação e autorização separadamente.
- Planejar backup, retenção, exportação e exclusão de dados.
- Definir migrações e estratégia para alterações de esquema.

**Saída:** modelo de dados e política de acesso.

## 8. Infraestrutura e custos
- Escolher hospedagem e ambientes (desenvolvimento, teste/preview e produção).
- Mapear serviços externos, limites, dependências e custos.
- Definir domínio, DNS, armazenamento e envio de mensagens, se necessários.
- Planejar variáveis de ambiente e gestão de segredos.
- Definir monitoramento e alertas proporcionais ao risco.

**Saída:** mapa de infraestrutura e estimativa de custos.

## 9. Planejamento
- Criar repositório e documentação inicial.
- Definir convenção de branches e commits adequada ao projeto.
- Dividir o trabalho em entregas pequenas.
- Priorizar riscos técnicos e validar cedo as integrações críticas.
- Definir marcos e critérios de conclusão.

**Saída:** backlog executável.

## 10. Implementação
- Desenvolver em incrementos pequenos.
- Manter código legível e modular.
- Evitar duplicação e abstrações prematuras.
- Revisar dependências e permissões.
- Atualizar documentação junto com as mudanças.
- Não inserir dados reais ou segredos em exemplos e commits.

**Saída:** funcionalidades implementadas e revisáveis.

## 11. Testes e qualidade
- Testar regras de negócio e fluxos críticos.
- Testar permissões e isolamento entre usuários/contas.
- Testar validação de entradas, erros e estados de rede.
- Verificar responsividade, acessibilidade e desempenho relevante.
- Corrigir regressões antes de publicar.

**Saída:** evidências de validação e lista de limitações conhecidas.

## 12. Publicação
- Revisar configurações de produção.
- Configurar domínio, HTTPS, variáveis e serviços.
- Executar deploy e smoke tests.
- Confirmar logs, monitoramento e procedimento de rollback.
- Registrar versão e mudanças publicadas.

**Saída:** versão publicada e instruções operacionais.

## 13. Operação e evolução
- Monitorar erros, custos, disponibilidade e feedback.
- Manter dependências atualizadas com cautela.
- Testar restauração de backup quando aplicável.
- Priorizar correções e melhorias.
- Documentar mudanças arquiteturais e decisões relevantes.

**Saída:** histórico de evolução e plano de manutenção.
