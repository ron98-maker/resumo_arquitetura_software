# Resumo: Arquitetura e História de Software

**Aluno:** Ronald Oliveira de Souza

## Introdução

A arquitetura de software define a estrutura principal de um sistema, estabelecendo como os componentes são organizados, como se comunicam e quais regras guiam seu desenvolvimento. Um dos principais desafios é decompor sistemas em unidades modulares com responsabilidades bem delimitadas.

## Conceitos Fundamentais

### Camadas de Isolamento

Em um sistema bem estruturado, cada camada possui função clara e comunica-se apenas com camadas adjacentes. A sequência correta de camadas é: Apresentação, Negócios, Persistência e Banco de Dados. Violar essa ordem configura o anti-padrão architecture sinkhole, onde camadas intermediárias são ignoradas, resultando em código altamente acoplado, difícil de testar e com escalabilidade prejudicada.

### Princípios de Qualidade

Alta coesão significa que cada componente tem responsabilidade única e bem definida. Baixo acoplamento indica que os módulos são independentes, permitindo mudanças locais sem impactos sistêmicos. Esses princípios são fundamentais para alcançar manutenibilidade e escalabilidade.

## Evolução Histórica das Arquiteturas

### Era do Mainframe

Modelo centralizado e monolítico onde programas, banco de dados e sistema de arquivos ficavam acoplados em uma única máquina. Os usuários acessavam por terminais com baixa flexibilidade.

### Modelo Cliente-Servidor

Introduziu separação de responsabilidades, com clientes fazendo requisições e servidores respondendo. Permitiu maior flexibilidade e escalabilidade inicial.

### Arquitetura em Duas Camadas (2-Tier)

O cliente continha lógica de negócio embutida e conectava-se diretamente ao banco de dados. Era econômica para sistemas pequenos, mas apresentava alta dificuldade de manutenção, pois cada alteração nas regras de negócio exigia reinstalação em todas as máquinas.

### Arquitetura em Três Camadas (3-Tier)

As regras de negócio foram transferidas para um servidor de aplicações intermediário, deixando o cliente responsável apenas pela interface gráfica. Isso simplificou manutenção e reduziu custos operacionais.

### Arquitetura em Quatro Camadas (4-Tier)

A interface passou a ser acessada via navegador, eliminando a necessidade de instalação de programas. Surgiu o servidor web como nova camada, permitindo atualizações centralizadas e custos operacionais menores.

## Estilos e Padrões Arquiteturais

### Distinção Conceitual

Estilos arquiteturais definem a estrutura geral do sistema, respondendo como ele é dividido e como os componentes se relacionam. Exemplos incluem Monolítico, Cliente-Servidor, Em Camadas, Microsserviços e Event-Driven.

Padrões arquiteturais são soluções reutilizáveis para problemas específicos dentro de um estilo, organizando responsabilidades e dependências. Exemplos incluem MVC, MVVM, Hexagonal, Clean Architecture e Onion Architecture.

### Padrão MVC (Model-View-Controller)

O MVC separa o sistema em três componentes: Model (acesso e manipulação de dados), View (interface com usuário) e Controller (coordenação entre Model e View). Embora facilite desenvolvimento inicial e padronização, apresenta limitações em sistemas complexos, como dificuldade de reuso, controle transacional disperso, testes automatizados complexos e escalabilidade limitada.

## Arquiteturas Modernas

### Arquitetura em Quatro Camadas Lógicas

Estrutura mais organizada com Apresentação, Aplicação, Domínio e Infraestrutura. A aplicação de princípios SOLID, especialmente responsabilidade única e inversão de dependência, permite maior testabilidade e flexibilidade.

### Inversão de Dependência

Técnica fundamental onde o núcleo do sistema não depende de detalhes externos. Utiliza-se interfaces para definir contratos, com implementações concretas na camada de infraestrutura. As dependências apontam para o núcleo, não para detalhes técnicos.

### Arquitetura Hexagonal (Ports and Adapters)

Criada por Alistair Cockburn, protege o núcleo da aplicação de mudanças externas. Organiza-se em núcleo central (domínio e casos de uso), portas de entrada (interfaces que permitem chamadas à aplicação), portas de saída (interfaces para mundo externo) e adaptadores (implementações concretas). Promove testabilidade e resistência a mudanças tecnológicas.

### Clean Architecture

Proposta por Robert C. Martin, organiza o sistema em círculos concêntricos onde dependências sempre apontam para o centro. As camadas são: Frameworks e Infraestrutura, Interfaces (Adaptadores), Casos de Uso e Entidades. Oferece maior clareza na separação, regras de dependência explícitas, foco em casos de uso e melhor didática.

## Arquiteturas Distribuídas

### Microsserviços

Cada serviço é autônomo, focado em domínio específico, com banco de dados próprio e deploy independente. Oferece escalabilidade horizontal, implantações independentes, resiliência e autonomia de times. Desafios incluem complexidade de infraestrutura, gestão de dependências e necessidade de observabilidade robusta.

### Arquitetura Publish-Subscribe (Pub/Sub)

Serviços publicadores emitem eventos que são consumidos por assinantes de forma independente. Promove alta modularidade, desacoplamento total e facilidade para adicionar novos comportamentos. Permite que sistemas reajam a eventos sem dependências diretas.

### Arquitetura Orientada a Serviços (SOA)

Organiza sistemas em serviços corporativos reutilizáveis com contratos bem definidos, frequentemente integrados via ESB (Enterprise Service Bus). Adequada para ambientes corporativos com sistemas legados, oferece alta reutilização e governança forte. Desafios incluem possível gargalo no barramento e overhead de governança.

## Estratégias de Comunicação

### APIs REST

Comunicação síncrona via HTTP com formato JSON. Simples de implementar e amplamente suportada, mas depende de disponibilidade imediata do serviço.

### GraphQL

Permite que cliente especifique exatamente quais dados deseja receber, reduzindo overfetching e underfetching. Oferece flexibilidade para frontend, mas aumenta complexidade no backend.

### Message Brokers

Comunicação assíncrona usando filas (RabbitMQ, Apache Kafka). Promove desacoplamento, resiliência a falhas temporárias, escalabilidade e facilidade de reprocessamento.

## Padrões Avançados

### CQRS (Command Query Responsibility Segregation)

Separa operações de escrita (commands) das operações de leitura (queries). Escritas seguem regras de negócio rigorosas, enquanto leituras são otimizadas para desempenho, podendo usar modelos diferentes. Melhora performance em cenários com alto volume de leitura e validações complexas de escrita.

### TDD (Test-Driven Development)

Prática de escrever testes antes da implementação, orientando design de código mais simples, desacoplado e com menos bugs. Os testes funcionam como ferramenta de design que promove código limpo e sustentável.

## Design de Software

O design trata de decisões sobre implementação interna: classes, interfaces, métodos, estrutura de código e organização de responsabilidades. Princípios fundamentais incluem composição sobre herança, encapsular variações, programar contra abstrações, SOLID, DRY e YAGNI. Padrões de projeto (Design Patterns) oferecem soluções reutilizáveis categorizadas em criacionais, estruturais e comportamentais.

## Arquitetura de Produção

Uma arquitetura completa de produção inclui componentes como load balancer (distribuição de carga), API gateway (porta de entrada única), cache (dados em memória), fila de mensageria (processamento assíncrono), batch processing (tarefas em segundo plano), object storage (arquivos grandes) e serviços externos (integrações com terceiros). Cada componente resolve problemas específicos de desempenho, disponibilidade e escalabilidade.

## Conclusão

A jornada pela arquitetura de software demonstra que não existe solução universal. Cada decisão arquitetural deve equilibrar simplicidade, desempenho e evolução, considerando o contexto específico do projeto. Boas arquiteturas conectam código bem organizado, princípios de design sólidos, infraestrutura planejada e estratégias adequadas de deploy. O conhecimento evolui continuamente, exigindo estudo constante de novos padrões, práticas e tecnologias.
