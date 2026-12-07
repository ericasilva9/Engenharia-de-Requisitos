# Clubify — Artefatos do Projeto Final

Repositório acadêmico do projeto **Clubify — Sistema de Gestão de Sócios**, desenvolvido na disciplina de Engenharia de Requisitos e Design de Interfaces do curso de Bacharelado em Engenharia de Software do Centro Universitário de Brasília (CEUB).

## Índice

- [Acessos ao projeto](#acessos-ao-projeto)
- [Documento de Visão](#documento-de-visão)
- [Personas](#personas)
- [Jornada do Usuário](#jornada-do-usuário)
- [Backlog Estimado](#backlog-estimado)
- [Avaliação da Comunidade](#avaliação-da-comunidade)
- [Rastreabilidade](#rastreabilidade)
- [Checklist de conformidade](#checklist-de-conformidade)
- [Documentos complementares](#documentos-complementares)

## Acessos ao projeto

| Recurso | Localização |
|---|---|
| Aplicação publicada | [Clubify no GitHub Pages](https://ericasilva9.github.io/Engenharia-de-Requisitos/Unidade%205/clubify/) |
| Código-fonte | [Pasta da aplicação](Unidade%205/clubify/) |
| Documentação técnica | [README do Clubify](Unidade%205/clubify/README.md) |
| Protótipo no Figma | [Protótipo interativo](https://www.figma.com/proto/ndmYmNI4wDaGU2mhLOdiZI/Clubify?node-id=0-1&t=66AfOE5Mjmh60eMG-1) |
| Documento consolidado | [Projeto final em PDF](Unidade%205/Projeto_Engenharia-de-Requisitos_Clube%20(1).pdf) |
| Avaliação da comunidade | [Formulário/documento preenchido](https://docs.google.com/document/d/1tb9uMr6w3YE9ZPiW28o3fFvi6VuDddGvyLjPoqFM_rg/edit?usp=sharing) |

## Documento de Visão

### Descrição do problema

A gestão manual ou dispersa das informações de sócios dificulta o cadastro, o acompanhamento das modalidades, mensalidades e documentos, além de gerar erros, retrabalho e baixa visibilidade sobre o atendimento e a administração do clube.

### Objetivos

- Centralizar as informações dos sócios.
- Simplificar cadastro e inscrição em modalidades esportivas.
- Facilitar consulta de horários, mensalidades e documentação.
- Apoiar administradores no gerenciamento de sócios, modalidades e turmas.
- Proporcionar uma experiência clara para sócios com diferentes necessidades de acessibilidade.

### Escopo

**Dentro do escopo:**

- Área pública com apresentação do clube, modalidades, horários e edital.
- Cadastro de sócio em etapas.
- Inscrição em modalidades e registro de avaliação física/acessibilidade.
- Área do sócio para consulta de dados, mensalidades e documentos.
- Área administrativa para sócios, modalidades, turmas e pagamentos simulados.
- Persistência local simulada por JSON e `localStorage`.

**Fora do escopo:**

- Banco de dados de produção.
- Integração financeira real.
- Autenticação institucional.
- Envio real de documentos.
- Registro médico ou armazenamento real de dados pessoais sensíveis.

### Proposta de solução

O Clubify é um protótipo web responsivo que demonstra o fluxo completo de inscrição e administração por meio de uma interface HTML, CSS e JavaScript. Os dados são simulados, permitindo validar requisitos e apresentar o funcionamento sem depender de servidor ou banco de dados real.

Documentação relacionada:

- [Descrição completa do projeto](Unidade%205/clubify/README.md)
- [Lean Canvas](Unidade%205/Lean%20Canvas.jpeg)
- [Documento consolidado do projeto](Unidade%205/Projeto_Engenharia-de-Requisitos_Clube%20(1).pdf)

## Personas

Os perfis abaixo representam os principais usuários previstos no projeto. Eles devem ser confirmados com o PDF consolidado antes da entrega final.

| Persona | Características | Necessidades | Expectativas |
|---|---|---|---|
| **Sofia, candidata a sócia** | Pessoa interessada em praticar esporte no clube; pode utilizar smartphone ou computador. | Consultar modalidades, verificar horários e realizar cadastro com orientações claras. | Processo simples, informação atualizada e confirmação imediata da inscrição. |
| **Rafael, sócio da piscina** | Sócio já cadastrado que acompanha informações esportivas e administrativas. | Consultar inscrições, mensalidades, documentos e dados cadastrados. | Autonomia para acompanhar sua situação e editar dados sem intermediários. |
| **Marina, administradora do clube** | Responsável pelos cadastros, modalidades, turmas e documentos dos sócios. | Localizar sócios, validar documentos e manter horários e vagas atualizados. | Visualização organizada, ações rápidas e redução de erros operacionais. |
| **Lucas, usuário com necessidade de acessibilidade** | Pessoa que precisa registrar preferências ou necessidades de acessibilidade no cadastro. | Informar suas necessidades durante o processo e manter esses dados visíveis no perfil. | Respeito às informações informadas e comunicação clara sobre atendimento disponível. |

Representação disponível no projeto:

- [Documento consolidado com personas](Unidade%205/Projeto_Engenharia-de-Requisitos_Clube%20(1).pdf)
- [Fluxo de cadastro e perfil do sócio](Unidade%205/clubify/pages/cadastro.html)
- [Página do painel do sócio](Unidade%205/clubify/pages/painel-socio.html)
- [Página administrativa](Unidade%205/clubify/pages/admin/)

> Atenção: as personas acima são uma síntese proposta. Se o PDF consolidado apresenta perfis diferentes ou nomenclaturas específicas, esses perfis deverão ser substituídos pela versão validada do documento acadêmico.

## Jornada do Usuário

### Jornada 1 — Candidata a sócia

1. **Descoberta:** acessa a página inicial e conhece o Clubify.
2. **Exploração:** consulta modalidades, horários e mensalidades.
3. **Cadastro:** informa dados pessoais.
4. **Escolha:** seleciona modalidade e turma.
5. **Acessibilidade:** informa avaliação física e necessidades de acessibilidade.
6. **Documentação:** envia os documentos em fluxo simulado.
7. **Confirmação:** revisa os dados e recebe a confirmação da inscrição.
8. **Acompanhamento:** acessa a área do sócio para verificar situação e dados.

### Jornada 2 — Administradora

1. Acessa o painel administrativo.
2. Localiza ou cadastra sócios.
3. Consulta dados e documentos.
4. Valida ou identifica pendências.
5. Atualiza modalidades, turmas, horários e vagas.
6. Registra pagamentos ou mensalidades simuladas.

Documentação relacionada:

- [Etapas do cadastro no README da aplicação](Unidade%205/clubify/README.md)
- [Tela de cadastro](Unidade%205/clubify/pages/cadastro.html)
- [Tela da área do sócio](Unidade%205/clubify/pages/painel-socio.html)
- [Área administrativa](Unidade%205/clubify/pages/admin/)
- [Documento consolidado](Unidade%205/Projeto_Engenharia-de-Requisitos_Clube%20(1).pdf)

## Backlog Estimado

Os pontos abaixo representam uma estimativa documental em níveis relativo de esforço: **1 ponto = baixa complexidade**, **3 pontos = média complexidade**, **5 pontos = alta complexidade**.

| ID | Funcionalidade/requisito | Prioridade MoSCoW | Estimativa | Critério resumido |
|---|---|---|---:|---|
| RF01 | Cadastro de sócios | Must | 5 pontos | Sócio consegue cadastrar dados pessoais válidos. |
| RF02 | Consulta de modalidades | Must | 3 pontos | Informações são exibidas de forma clara. |
| RF03 | Consulta de horários e mensalidades | Must | 3 pontos | Horário e valor correspondem à modalidade selecionada. |
| RF04 | Inscrição em modalidade | Must | 5 pontos | Inscrição é criada e apresentada na área do sócio. |
| RF05 | Área do sócio | Must | 5 pontos | Dados, mensalidades e documentos ficam acessíveis. |
| RF06 | Gestão administrativa de sócios | Must | 5 pontos | Administrador consulta, cria e altera sócios. |
| RF07 | Gestão de modalidades e turmas | Should | 5 pontos | Administrador mantém modalidades, horários e vagas. |
| RF08 | Validação simulada de documentos | Should | 3 pontos | Estado do documento pode ser consultado ou alterado. |
| RF09 | Registro simulado de pagamentos | Should | 3 pontos | Situação da mensalidade é atualizada. |
| RF10 | Avaliação física e acessibilidade | Could | 3 pontos | Dados são registrados e exibidos no perfil. |
| RF11 | Banco de dados real | Won't | — | Fora do protótipo acadêmico. |
| RF12 | Integração financeira real | Won't | — | Fora do protótipo acadêmico. |

Material de priorização relacionado:

- [Matriz MoSCoW](Unidade%204/Atividade_Matriz_Moscow.md)
- [Projeto final em PDF](Unidade%205/Projeto_Engenharia-de-Requisitos_Clube%20(1).pdf)
- [Gestão ágil e artefatos](Unidade%207/Gest%C3%A3o%20%C3%81gil%20de%20Software.md)

## Avaliação da Comunidade

O projeto possui um link público para o formulário/documento utilizado na avaliação da comunidade.

- [Avaliação da Comunidade — documento/formulário](https://docs.google.com/document/d/1tb9uMr6w3YE9ZPiW28o3fFvi6VuDddGvyLjPoqFM_rg/edit?usp=sharing)
- [Referência no README do Clubify](Unidade%205/clubify/README.md)

**Situação:** identificado e preenchimento/linkado. Recomenda-se manter uma cópia exportada em PDF ou Markdown no repositório para evitar perda de acesso e garantir preservação acadêmica.

## Rastreabilidade

| Requisito | História de usuário | Critério de aceitação | Artefato/entrega |
|---|---|---|---|
| RF01 — Cadastro | Como candidata a sócia, quero criar meu cadastro para me inscrever no clube. | Dados pessoais obrigatórios são aceitos e o cadastro fica disponível. | [Cadastro](Unidade%205/clubify/pages/cadastro.html), [README](Unidade%205/clubify/README.md) |
| RF02 — Modalidades | Como usuária, quero consultar modalidades para escolher uma atividade. | Modalidades são exibidas com informações correspondentes. | [Modalidades](Unidade%205/clubify/pages/modalidades.html) |
| RF03 — Horários e mensalidades | Como sócia, quero consultar horários e mensalidades para planejar minha participação. | Horário e valor aparecem associados à modalidade correta. | [Código da aplicação](Unidade%205/clubify/) |
| RF04 — Inscrição | Como candidata a sócia, quero realizar minha inscrição para reservar uma vaga. | Inscrição é concluída e exibida na área do sócio. | [Cadastro](Unidade%205/clubify/pages/cadastro.html), [Painel do sócio](Unidade%205/clubify/pages/painel-socio.html) |
| RF05 — Área do sócio | Como sócia, quero acompanhar meu cadastro e situação administrativa. | Dados, mensalidades e documentos são consultáveis. | [Painel do sócio](Unidade%205/clubify/pages/painel-socio.html) |
| RF06 — Administração | Como administradora, quero gerenciar sócios para manter o clube organizado. | Administradora consegue consultar e alterar registros simulados. | [Área administrativa](Unidade%205/clubify/pages/admin/) |
| RF07 — Modalidades e turmas | Como administradora, quero atualizar turmas e vagas. | Alterações afetam a consulta pública e o registro da turma. | [Área administrativa](Unidade%205/clubify/pages/admin/) |
| RF08 — Documentos | Como administradora, quero consultar documentos. | Situação documental pode ser consultada e validada. | [Área administrativa](Unidade%205/clubify/pages/admin/) |
| RF09 — Pagamentos | Como administradora, quero registrar mensalidades. | Situação da mensalidade pode ser consultada pelo sócio. | [Área administrativa](Unidade%205/clubify/pages/admin/) |

Diagramas e modelos:

- [Diagrama de casos de uso](Unidade%205/Diagrama%20de%20caso%20de%20uso.png)
- [Diagrama de classes](Unidade%205/Diagrama%20de%20classes.png)
- [Do requisito ao diagrama de casos de uso](Unidade%205/Do_Requisito_ao_Diagrama_de_Casos_de_Uso_Unidade5.pdf)

## Checklist de conformidade

| Item solicitado | Estado | Evidência |
|---|---|---|
| Documento de Visão | Presente neste README | Problema, objetivos, escopo e solução documentados. |
| Personas | Presente neste README | Perfis, necessidades, características e expectativas descritos. |
| Jornada do Usuário | Presente neste README | Jornadas do usuário público e administrativo descritas. |
| Backlog Estimado | Presente neste README | Lista priorizada com estimativa relativa de esforço. |
| Avaliação da Comunidade | Documento externo identificado | Link presente; manter cópia no repositório para maior rastreabilidade. |
| Rastreabilidade | Presente neste README | Requisitos, histórias, critérios e entregas relacionados. |
| Organização e atualização | Presente | Artefatos consolidados neste README com navegação por hiperlinks. |

## Documentos complementares

- [Matriz MoSCoW](Unidade%204/Atividade_Matriz_Moscow.md)
- [Diagrama de casos de uso](Unidade%205/Diagrama%20de%20caso%20de%20uso.png)
- [Diagrama de classes](Unidade%205/Diagrama%20de%20classes.png)
- [Lean Canvas](Unidade%205/Lean%20Canvas.jpeg)
- [História em quadrinhos](Unidade%206/Imagens/historia%20em%20quadrinho.md)
- [Gestão Ágil de Software](Unidade%207/Gest%C3%A3o%20%C3%81gil%20de%20Software.md)
- [Edital do Clubify](Unidade%205/clubify/assets/edital-clubify.pdf)

---

**Projeto:** Clubify — Sistema de Gestão de Sócios  
**Instituição:** Centro Universitário de Brasília (CEUB)  
**Disciplina:** Engenharia de Requisitos e Design de Interfaces  
**Ano:** 2026
