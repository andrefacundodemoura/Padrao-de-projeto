# Padrão de Desenvolvimento de Projetos

 > Manual de referência para conceber, planejar, construir, testar, publicar e manter aplicações de forma consistente.\n\n**English version:** [README.md](README.md) · [Complete English documentation](en/README.md)

Este repositório define **como organizamos e desenvolvemos nossos projetos**. Ele é a fonte de referência que deve ser consultada sempre que um novo projeto for iniciado.

A regra é simples: **não começar pela programação**. Primeiro entendemos o problema, definimos a solução, registramos as decisões de produto, marca e tecnologia e, então, desenvolvemos.

Este padrão orienta o trabalho sem engessar as escolhas. Cada projeto pode ter tecnologias e necessidades diferentes, desde que as decisões sejam justificadas e documentadas.

---

## Objetivos

- Criar um processo repetível para todos os projetos.
- Evitar decisões improvisadas e retrabalho.
- Definir produto, escopo, identidade visual e arquitetura antes da implementação.
- Escolher tecnologias de acordo com o problema, não por moda ou hábito.
- Documentar decisões, custos, segurança e operação.
- Facilitar manutenção, continuidade e apresentação pública dos projetos.

## Fluxo oficial

Siga as etapas na ordem. Uma etapa pode ser revisitada quando surgir informação nova; registre a alteração e seu motivo.

| Etapa | Entrega mínima |
|---|---|
| 01. Ideia | Problema, oportunidade e hipótese de solução |
| 02. Definição do produto | Objetivo, público, proposta de valor e escopo |
| 03. Nome e posicionamento | Nome, descrição curta e domínio/identificadores desejados |
| 04. Identidade visual | Logo, paleta, tipografia e regras de aplicação |
| 05. Requisitos e experiência | Funcionalidades, fluxos, telas e critérios de aceite |
| 06. Arquitetura | Componentes, integrações, comunicação e decisões técnicas |
| 07. Dados e acesso | Banco, modelo de dados, autenticação e autorização |
| 08. Infraestrutura e custos | Hospedagem, serviços, domínio, limites e estimativa de custos |
| 09. Planejamento | Estrutura, tarefas, prioridades e marcos |
| 10. Implementação | Código, versionamento, revisão e documentação |
| 11. Testes e qualidade | Testes, segurança, acessibilidade e validação |
| 12. Publicação | Ambientes, deploy, monitoramento e procedimento de retorno |
| 13. Operação e evolução | Backup, suporte, manutenção e roadmap |

## Política obrigatória de idiomas\n\nTodo projeto deve possuir dois arquivos principais: `README.md` em inglês e `README.pt-BR.md` em português do Brasil. As informações devem permanecer equivalentes e atualizadas. A documentação mantida do projeto também deve estar disponível nos dois idiomas quando fizer parte do escopo documental.\n\n## Como iniciar um projeto novo

1. Consulte este repositório antes de criar a aplicação.
2. Crie o repositório do novo projeto e copie os arquivos de `templates/` para a documentação dele.
3. Preencha primeiro `CHECKLIST-PROJETO.md` e `DEFINICAO-DO-PROJETO.md`.
4. Registre arquitetura e escolhas técnicas em `ARQUITETURA-TECNICA.md`.
5. Não marque uma decisão como concluída sem registrar a justificativa e, quando aplicável, alternativas consideradas.
6. Só inicie a implementação depois de definir o escopo inicial, a arquitetura suficiente para a primeira versão e os critérios de aceite.
7. Crie e mantenha `README.md` em inglês e `README.pt-BR.md` em português do Brasil, com informações equivalentes.\n8. Atualize as duas versões da documentação quando o projeto mudar.

## Princípios obrigatórios

- **Problema antes da tecnologia:** a stack deve servir ao produto.
- **Simplicidade consciente:** não adicionar serviços, camadas ou dependências sem necessidade.
- **Segurança desde o início:** menor privilégio, validação de entradas, proteção de segredos e regras de acesso.
- **Dados íntegros:** migrações e mudanças de estrutura precisam ser planejadas; nunca alterar dados de clientes sem estratégia segura.
- **Custos transparentes:** identificar serviços pagos, limites gratuitos, cobrança variável e dependências externas.
- **Documentação viva:** README, configuração, decisões e instruções devem refletir o sistema real.
- **Mudanças conservadoras em sistemas ativos:** preservar compatibilidade, rotas, dados e fluxos existentes.
- **Acessibilidade e responsividade:** considerar diferentes dispositivos e formas de interação.
- **Entrega verificável:** cada funcionalidade deve ter critérios claros e ser testada.

## Critérios para escolher tecnologias

Antes de selecionar uma ferramenta, avaliar:

1. Adequação aos requisitos e à experiência desejada.
2. Conhecimento da equipe e facilidade de manutenção.
3. Segurança, confiabilidade e maturidade.
4. Integração com a arquitetura existente.
5. Custo atual e custo provável com crescimento.
6. Limites, dependência de fornecedor e possibilidade de migração.
7. Documentação, comunidade e suporte.
8. Compatibilidade com hospedagem e operação.

Não existe stack universal. O catálogo em [Catálogo de tecnologias](catalogo/README.md) lista opções já utilizadas e orienta quando avaliá-las.

## Documentação do padrão

### Metodologia
- [Fluxo de desenvolvimento](metodologia/fluxo-de-desenvolvimento.md)
- [Identidade visual](metodologia/identidade-visual.md)
- [Arquitetura e decisões técnicas](metodologia/arquitetura.md)
- [Banco de dados e autenticação](metodologia/banco-de-dados.md)
- [Segurança](metodologia/seguranca.md)
- [Infraestrutura, publicação e manutenção](metodologia/publicacao.md)

### Catálogo tecnológico
- [Catálogo geral](catalogo/README.md)
- [Linguagens e frameworks](catalogo/linguagens-e-frameworks.md)
- [Bancos de dados e serviços de dados](catalogo/bancos-de-dados.md)
- [Infraestrutura e ferramentas](catalogo/infraestrutura-e-ferramentas.md)

### Modelos para copiar para cada projeto
- [Checklist completo](templates/CHECKLIST-PROJETO.md)
- [Definição do projeto](templates/DEFINICAO-DO-PROJETO.md)
- [Arquitetura técnica](templates/ARQUITETURA-TECNICA.md)

## Definition of Ready — pronto para começar a desenvolver

A implementação da primeira versão pode começar quando:

- [ ] O problema e o público estão definidos.
- [ ] O objetivo e o escopo inicial estão documentados.
- [ ] As funcionalidades prioritárias estão identificadas.
- [ ] O nome provisório ou definitivo está registrado.
- [ ] A direção visual está definida ou explicitamente adiada.
- [ ] A arquitetura inicial está documentada.
- [ ] Banco de dados e autenticação foram avaliados, inclusive a decisão de não utilizar algum deles.
- [ ] Hospedagem, integrações e custos conhecidos foram avaliados.
- [ ] Riscos, dados sensíveis e requisitos de segurança foram identificados.
- [ ] Existem critérios de aceite para as funcionalidades prioritárias.

## Definition of Done — pronto para entregar uma versão

- [ ] Funcionalidades entregues atendem aos critérios de aceite.
- [ ] Testes relevantes foram executados.
- [ ] Não há segredos ou credenciais no repositório.
- [ ] Regras de acesso e validações foram verificadas.
- [ ] Interface foi validada em tamanhos de tela relevantes.
- [ ] README e instruções de execução foram atualizados.
- [ ] Configurações de ambiente e deploy foram documentadas.
- [ ] Backup, monitoramento e procedimento de recuperação foram avaliados.
- [ ] Limitações conhecidas foram registradas.

## Governança deste padrão

Este manual é uma referência evolutiva. Ao adicionar uma tecnologia ao catálogo, registrar sua finalidade, vantagens, limitações, custos relevantes e exemplos de uso. Ao alterar o fluxo, atualizar também os templates para que novos projetos recebam a versão vigente.

**Versão:** 1.1  
**Idiomas obrigatórios:** inglês e português (Brasil)  
**Escopo:** projetos de software web, mobile, APIs, automações e ferramentas internas.
