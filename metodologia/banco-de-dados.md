# Banco de dados, autenticação e autorização

Nem todo projeto precisa de banco de dados ou login. A decisão deve decorrer dos requisitos e ser registrada, inclusive quando a escolha for não utilizar esses recursos.

## Escolha do armazenamento
Avaliar:
- Estrutura dos dados e relações entre entidades.
- Necessidade de transações e consistência.
- Consultas, filtros, relatórios e volume esperado.
- Concorrência, sincronização e uso offline.
- Backup, restauração, retenção e exportação.
- Custo, limites, operação e dependência do fornecedor.

### Orientação inicial
- **SQLite:** aplicações locais, embarcadas, protótipos e sistemas de pequeno/médio porte com arquivo de banco e baixa complexidade operacional. Avaliar concorrência, backup e hospedagem antes de usar em ambiente distribuído.
- **Firebase/Cloud Firestore:** aplicações que se beneficiem de banco documental gerenciado, sincronização e integração com o ecossistema Firebase. Modelar consultas e regras de acesso antes de implementar; acompanhar custos por operação e limites.
- **Outro banco:** escolher quando requisitos relacionais, escala, relatórios, transações ou operação justificarem. Registrar a decisão no documento técnico.

## Modelagem
- Identificar entidades, atributos, identificadores e relações.
- Definir validações, restrições, índices e regras de exclusão.
- Evitar duplicação desnecessária e dados sem finalidade.
- Planejar migrações e compatibilidade com versões anteriores.
- Separar dados de teste de dados reais.

## Autenticação x autorização
- **Autenticação:** comprova quem é o usuário.
- **Autorização:** define o que esse usuário pode fazer.

Firebase Authentication é uma opção de autenticação, não substitui regras de autorização no backend ou no banco. Aplicar menor privilégio e validar permissões em cada operação protegida.

## Ciclo de vida e privacidade
- Coletar apenas dados necessários.
- Definir finalidade, acesso, retenção e exclusão.
- Proteger dados pessoais e sensíveis.
- Planejar exportação e exclusão segura.
- Nunca colocar credenciais administrativas ou chaves privadas no frontend ou no repositório.
