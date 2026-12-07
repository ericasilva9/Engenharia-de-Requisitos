# 📚 Técnica de Estudo: Metodologia Ágil de Gestão de Desenvolvimento de Software (MEC / STIC)

## 🎯 Tema Central
**Gestão Ágil de Software baseada em Scrum na STIC/MEC**

## 🧠

### 1. Objetivos
- Elevar a maturidade em processos ágeis na Subsecretaria de Tecnologia da Informação e Comunicação (STIC) do Ministério da Educação.
- Melhorar a satisfação dos clientes e reduzir o tempo das entregas de software de forma incremental e contínua.
- Estabelecer papéis, fases, artefatos, cerimônias e práticas leves, sem engessar o Scrum como uma "receita" rígida.
- Integrar a gestão ágil às práticas de Engenharia de Software e à cultura DevSecOps.

### 2. Fundamentação Teórica
- **Modelo incremental e iterativo:** entregas de valor contínuas, com produto funcional desde as primeiras entregas e feedback constante.
- **Valores ágeis:** Comprometimento, Coragem, Foco, Abertura e Respeito.
- **Três pilares do processo ágil:** Transparência, Inspeção e Adaptação.
- **Cultura Lean e DevOps/DevSecOps:** foco em eliminação de desperdícios, integração entre áreas e fluxo contínuo de entrega com segurança.

### 3. Fases do Ciclo de Vida
- **Preparação:** identificação/mapeamento de necessidades, definição do Gerente do Produto e criação da Declaração de Visão do Produto.
- **Concepção:** detalhamento da visão em requisitos funcionais (Histórias de Usuário), não funcionais e arquitetura preliminar, gerando o Backlog do Produto.
- **Construção:** desenvolvimento incremental em ciclos chamados Sprints, a partir do Sprint Backlog.
- **Homologação:** validação do incremento pelo Gerente do Produto e formalização do Termo de Aceite antes da implantação (sem acumular Sprints não homologadas).
- **Implantação:** disponibilização do incremento homologado em produção, com apoio de QA, infraestrutura e gerenciamento de serviços.

### 4. Papéis e Artefatos
- **Gerente do Produto (PO):** representante do negócio/produto; define a visão, prioriza e refina o backlog, homologa entregas e decide liberação em produção.
- **Scrum Master:** líder-servidor e guardião do processo; facilita cerimônias, remove impedimentos e acompanha métricas.
- **Time de Desenvolvimento:** equipe multidisciplinar (recomendado de 3 a 9 desenvolvedores; 5 a 11 no total com PO e SM) responsável por planejar e construir incrementos.
- **Artefatos principais:** Backlog do Produto (Histórias de Usuário, Épicos e Temas/Iniciativas), Sprint Backlog, Incremento e Definição de Pronto (DoD).

### 5. Cerimônias e Práticas
- **Cerimônias:** Sprint (timebox de 2 a 4 semanas; Releases com até 4 Sprints), Sprint Planning, Daily Meeting (até 15 min), Sprint Review e Sprint Retrospective.
- **Práticas:** Timeboxing, priorização MoSCoW (*Must have*, *Should have*, *Could have*, *Won't have*), Refinamento do Backlog, Sprint Burndown, Velocity Chart (Capacidade de Produção × Fator de Foco) e Planning Poker.

### 6. Padrões, Demandas e Esteira (Apêndices)
- **Classificação de demandas:** desenvolvimento de software, evolução de software e adaptação de software.
- **Padronização e ferramentas:** GitLab MEC, Git (ou SVN em legados), Design System `gov.br`, padrões de arquitetura (Java/PHP), POSIC e testes/segurança automatizados.
- **Esteira DevSecOps:** fluxo com branches (`Develop`, `Release/versão`, `Master`, `Hotfix`, `Sustentação`), Jenkins, Helm, Nexus, Docker, Kubernetes/Rancher e ambientes de Desenvolvimento, Homologação, Produção e Sustentação.

---

## 📌 Conclusão
A **Metodologia Ágil da STIC/MEC** adapta o Scrum ao contexto institucional do ministério, unindo valores, papéis claros, fases estruturadas, métricas e práticas ágeis com governança, qualidade e automação DevSecOps para gerar entregas de software frequentes, alinhadas ao negócio e orientadas à melhoria contínua.
