# Minha Jornada Honesta no Design de Sistemas: Do Zero à Clareza

> *"Design de sistema não é mágica. É uma habilidade que qualquer pessoa dedicada pode aprender."*

## O Despertar: A Entrevista que Mudou Tudo

Deixe-me ser brutalmente honesto com você.

Houve um tempo em que eu pulava todos os vídeos ou blogs sobre "Design de Sistema". Pensava: *"Isso é para engenheiros seniores, arquitetos, não para mim".*

**Eu estava errado.**

Um dia, em uma entrevista, perguntaram: *"Você pode criar um aplicativo de carona como o Uber?"*

E eu congelei. Falei sobre APIs REST, mencionei MySQL... então silêncio. Não tinha ideia de como lidar com escala, filas, ou armazenar localização em tempo real.

**Naquele dia, decidi que isso não aconteceria novamente.**

```mermaid
journey
    title Minha Transformação
    section Antes
      Congelava em entrevistas: 1
      Pensava que era muito complexo: 2
      Falava apenas básico: 1
    section Depois
      Discuto arquitetura com confiança: 4
      Proponho melhorias no trabalho: 3
      Ensino outros: 2
```

## Fase 1: Aceitação - "Não Sei Nada e Tudo Bem"

### O Primeiro Insight Importante
Design de sistema é intimidante no início. As pessoas usam termos como *"sharding"*, *"CQRS"*, *"load balancer"*, *"consistência eventual"*...

No começo, isso me fez sentir burro. Mas então percebi: **todo mundo se sente perdido no início.**

### O Que Realmente é Design de Sistema?
- **Não é um tópico único** - não é um "capítulo" que você conclui em uma semana
- **É uma mistura de**:
  - Como os dados fluem
  - Como serviços se comunicam
  - Como sistemas sobrevivem sob tráfego intenso
  - Como tornar coisas tolerantes a falhas

**Uma vez que aceitei que isso levaria tempo, ficou mais leve.** Parei de buscar perfeição e foquei em pequenas vitórias.

## Fase 2: Divisão em Mini-Tópicos Gerenciáveis

Criei meu próprio mapa mental:

### A) Fundamentos Essenciais
- O que acontece ao digitar uma URL
- DNS, Load Balancer, CDN
- TCP vs UDP, HTTP vs HTTPS

**Descoberta reveladora:** DNS é como uma lista telefônica da internet! CDNs são o motivo do YouTube carregar rápido.

### B) Dados e Armazenamento
- SQL vs NoSQL
- Indexação, Replicação, Sharding
- Quando usar MongoDB vs PostgreSQL

**Aprendi da maneira difícil:** Em um projeto, escolhemos Mongo para dados transacionais. Nos arrependemos depois.

### C) Técnicas de Escalonamento
- Escala horizontal vs vertical
- Cache (Redis, Memcached)
- Load Balancing (Round-robin, IP Hashing)

**Parte favorita:** Finalmente me senti capaz de projetar para milhões de usuários!

### D) Padrões Arquiteturais
- Monólito vs Microsserviços
- Arquitetura orientada a eventos
- Pub/Sub, Message Queues (Kafka, RabbitMQ)

**Entendi por que** Netflix usa microsserviços - não é moda, faz sentido em escala.

## Fase 3: Aprendendo com Pessoas Reais Pensando

**Mudança que transformou tudo:** Parei de assistir tutoriais e comecei a ver **entrevistas simuladas**.

### Canais que Me Salvaram:
- **Gaurav Sen** - explica desde o início
- **Exponent** - entrevistas com candidatos reais
- **ByteByteGo** - abordagem visual narrativa

### O Que Aprendi Assistindo Outros Pensarem:
1. Fazer **perguntas de esclarecimento** certas
2. Definir **requisitos funcionais e não-funcionais**
3. Percorrer API design, opções de banco, lógica de escalonamento
4. Sempre discutir **trade-offs**, não apenas escolhas

## Fase 4: O Poder do Desenho (Mesmo Que Seja Feio!)

**Coisa surpreendente que me ajudou:** Desenhar. Não sou artista, mas esboçar fluxos fez tudo clicar.

```
Cliente → Load Balancer → Servidores → Banco de Dados
```

**Quando desenhei:**
- O fluxo de requisições pareceu real
- Vi onde os gargalos poderiam acontecer
- Entendi onde colocar cache, quando usar filas

**Ainda hoje,** quando estou travado, pego caneta e papel. O esboço me dá clareza que a leitura nunca deu.

## Fase 5: Prática com Problemas Reais

**Parei de assistir e comecei a projetar.** Minha rotina semanal:

### Metodologia de Prática:
1. **Escolher sistema real:** WhatsApp, YouTube, Zomato, Instagram
2. **Escrever requisitos funcionais** (o que o sistema faz)
3. **Adicionar requisitos não-funcionais** (escala, disponibilidade, latência)
4. **Estimativa aproximada** (usuários, QPS, tamanho do BD)
5. **Projetar arquitetura de alto nível**
6. **Aprofundar em:**
   - Esquema de banco
   - APIs
   - Estratégias de escalonamento
   - Tratamento de falhas
   - Casos extremos

**Escrevi um design por semana.** Não apenas uma solução, mas múltiplas possibilidades. Em entrevistas e empregos reais, raramente há resposta perfeita.

## Fase 6: Aplicação no Trabalho Real

**A teoria é inútil sem aplicação.** No trabalho, atuei em serviço de alto tráfego para geração de EMI.

### Onde Apliquei os Princípios:
- **Propus dividir monólito** em serviços
- **Usei filas** para comunicação assíncrona
- **Introduzi retries e dead letter queues**
- **Debati Kafka vs gRPC** (baseado em latência e controle)

Não foi perfeito, mas me deu confiança de que design de sistema **não é só para entrevistas** - é habilidade real que ajuda equipes e produtos.

## Fase 7: Ensinando para Realmente Aprender

**Nível final:** Quando você explica para outros, identifica lacunas no próprio entendimento.

### O Que Fiz:
- **Mentorei juniores** durante onboarding
- **Liderei sessões** sobre cache, design de banco, filas
- **Escrevi artigos** com diagramas
- **Preparei juniores** para entrevistas de design

**Descobri:** Se consigo ensinar de forma simples, realmente entendi bem.

## Meu Conselho Honesto Para Você

Se está começando hoje, ou se falhou na primeira entrevista de design:

### Design de Sistema Não É Mágica
- Não precisa de 10 anos de experiência
- Não precisa memorizar diagramas
- Precisa começar com o básico
- Pensar em casos de uso reais
- Construir estrutura mental
- Praticar semanalmente
- Perguntar "por quê" por trás de cada escolha

**Mesmo 30 minutos diários em 3 meses farão diferença.**

## Pensamento Final: Não São Respostas, É Abordagem

No design de sistema, você se sentirá inseguro. Isso é normal. O que importa é **como aborda problemas**.

### Quando Você Explica:
- Qual é a escala?
- Qual é o gargalo?
- Quais são os trade-offs deste DB vs aquele?
- E se este serviço falhar?

**Isso faz de você um engenheiro forte.** Não o número de diagramas memorizados.

> **Então continue.** Comece com *"Como uma URL funciona?"* e termine projetando um site, tente criar um aplicativo, começe a usar linux isso mesmo linux isso 
é muito louco quando você entra nesse mundo. Você se surpreenderá com o quanto pode alcançar, um sistema de cada vez.

---

** Esta jornada te inspirou? me segue por aqui para mis projetos e idéias**

*"Nunca imaginei que um dia estaria desenvolvendo algo util e melhorando a vida de pessoas."*