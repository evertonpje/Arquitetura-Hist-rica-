

1. Introdução à Arquitetura de Software
O material utiliza a história de Alex, um desenvolvedor em evolução, para explicar conceitos complexos.


Definição: A arquitetura de software é a estrutura principal de um sistema, definindo a organização dos componentes, sua comunicação e as regras de desenvolvimento.


O Grande Desafio: Decompor sistemas em unidades modulares com responsabilidades bem definidas.


Anti-padrões: Alex aprendeu cedo sobre o architecture sinkhole, um erro onde a camada de apresentação acessa diretamente o banco de dados, ignorando regras de negócio e gerando alto acoplamento.

2. Evolução dos Estilos Arquiteturais (Físicos)
O texto traça a evolução histórica de como o software é implantado e acessado:


Era do Mainframe: Tudo centralizado em um único computador poderoso com "terminais burros", oferecendo baixa flexibilidade.
+1

Cliente-Servidor (2 Camadas): Lógica no cliente (PC do usuário) e dados no servidor. Embora econômico, gerava altos custos de manutenção, pois qualquer atualização exigia reinstalação em cada máquina.
+1

3 Camadas (3-Tier): Introdução do Servidor de Aplicação. A lógica saiu do cliente, facilitando a atualização das regras de negócio sem reinstalar o software em cada usuário.
+1

4 Camadas (Web): A interface passa a ser o navegador (browser), eliminando a necessidade de instalação local. Surge o servidor web para entregar HTML/CSS/JS, garantindo que o usuário sempre acesse a versão mais recente.
+2

3. Padrões Arquiteturais e Qualidade de Código
Alex aprofunda-se na diferença entre estilo (formato macro) e padrão (solução tática).
+1

MVC (Model-View-Controller): Um padrão popular que separa dados, interface e controle. Porém, com o tempo, Alex notou que ele tendia a gerar acoplamento e misturar regras de negócio nos controllers.
+1


Princípios de Design: Para resolver problemas de manutenção e testes, foram adotados conceitos de Alta Coesão (foco único) e Baixo Acoplamento (independência entre partes).


SOLID: O uso do Princípio da Responsabilidade Única (S) e Inversão de Dependência (D) foi crucial para desacoplar o sistema.
+2

4. Arquiteturas Centradas no Domínio
A grande virada na jornada de Alex foi proteger as regras de negócio de detalhes técnicos (banco de dados, frameworks, UI).

Arquitetura em 4 Camadas Lógicas: Separação em Apresentação, Aplicação, Domínio e Infraestrutura. O objetivo era isolar o domínio, mas a dependência ainda apontava para a infraestrutura.
+1

Inversão de Dependência: A regra fundamental onde o núcleo não depende de detalhes externos. A infraestrutura (banco de dados) passa a depender do domínio via interfaces.
+1

Arquitetura Hexagonal (Ports and Adapters): O sistema é visto como um núcleo cercado por portas (interfaces) e adaptadores. Isso permite trocar tecnologias (como banco de dados ou APIs) sem tocar nas regras de negócio.
+2

Clean Architecture: Uma evolução didática que organiza o sistema em círculos concêntricos. As dependências sempre apontam para dentro, garantindo que o núcleo (Entidades e Casos de Uso) permaneça imune a mudanças externas.
+2

5. Infraestrutura, Escala e Sistemas Distribuídos
Ao levar o sistema para produção e lidar com alto volume de usuários, a arquitetura precisou evoluir para além do código:


Deploy e Produção: Uso de Docker para padronização, Nginx como proxy reverso e separação de serviços (Banco, Cache, Filas).
+2

Microserviços: Para escalar times e funcionalidades, o sistema foi dividido em serviços autônomos. Vantagens incluem escalabilidade horizontal e resiliência, mas traz complexidade operacional.
+2

Comunicação Assíncrona (Event-Driven): Para evitar lentidão e acoplamento temporal (esperar resposta imediata), Alex adotou Message Brokers (ex: RabbitMQ). Serviços publicam eventos e outros reagem a eles (Pub/Sub).
+2


Integração e Legado (SOA): Em ambientes corporativos, a Arquitetura Orientada a Serviços (SOA) e o uso de ESB (Enterprise Service Bus) ajudam a integrar sistemas novos com legados.
+1


CQRS: Separação das operações de leitura (Query) e escrita (Command) para otimizar performance e organização em sistemas complexos.

