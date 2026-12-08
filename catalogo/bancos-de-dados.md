# Bancos de dados e serviços de dados

## SQLite
**Tipo:** banco de dados relacional embarcado.  
**Uso típico:** aplicações locais, ferramentas, protótipos e sistemas em que um banco em arquivo seja adequado.  
**Pontos fortes:** simples de distribuir, sem servidor separado e compatível com SQL.  
**Limitações a avaliar:** concorrência de escrita, armazenamento em disco, backup, compartilhamento entre instâncias e ambiente de hospedagem.  
**Decisão:** não escolher automaticamente para aplicações distribuídas ou com múltiplas instâncias gravando no mesmo arquivo.

## Firebase
**Tipo:** plataforma de serviços gerenciados para aplicações.  
**Uso típico:** autenticação, banco documental, armazenamento e outros serviços integrados.  
**Pontos fortes:** integração entre serviços e infraestrutura gerenciada.  
**Limitações a avaliar:** custos por uso, limites, regras de segurança, modelagem orientada às consultas e dependência do fornecedor.

## Cloud Firestore
**Tipo:** banco de dados NoSQL documental do Firebase.  
**Uso típico:** dados organizados em coleções e documentos, aplicações que aproveitam SDKs e recursos gerenciados.  
**Cuidados:** modelar consultas antes, planejar índices, controlar leituras/escritas, estruturar regras e evitar exposição de dados entre usuários.

## Firebase Authentication
**Tipo:** serviço de autenticação.  
**Uso típico:** cadastro, login e gestão de identidade.  
**Importante:** autenticação não define sozinha as permissões de acesso aos dados. Combinar com regras de segurança e autorização no backend.

## Quando avaliar outro banco
Considerar PostgreSQL, MySQL ou outra solução quando requisitos relacionais, transações, consultas, escala, portabilidade ou operação indicarem vantagem. A adoção exige registrar custos, hospedagem, backup, migração e manutenção.
