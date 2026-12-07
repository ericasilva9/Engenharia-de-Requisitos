# Engenharia de Requisitos — 2026.2

Repositório central da disciplina **Engenharia de Requisitos e Design de Interfaces**, destinado à organização das atividades práticas, estudos e artefatos produzidos ao longo do semestre.

## 🔗 Acessos

| Recurso | Link |
|---|---|
| Repositório no GitHub | [ericasilva9/Engenharia-de-Requisitos](https://github.com/ericasilva9/Engenharia-de-Requisitos) |
| Projeto Clubify publicado | [Acessar página no GitHub Pages](https://ericasilva9.github.io/Engenharia-de-Requisitos/Unidade%205/clubify/) |
| Código-fonte da aplicação | [Pasta Clubify](Unidade%205/clubify/) |
| Protótipo no Figma | [Acessar protótipo](https://www.figma.com/proto/ndmYmNI4wDaGU2mhLOdiZI/Clubify?node-id=0-1&t=66AfOE5Mjmh60eMG-1) |
| Documento consolidado em PDF | [Projeto Engenharia de Requisitos — Clube](Unidade%205/Projeto_Engenharia-de-Requisitos_Clube%20(1).pdf) |
| Avaliação da Comunidade | [Documento/formulário preenchido](https://docs.google.com/document/d/1tb9uMr6w3YE9ZPiW28o3fFvi6VuDddGvyLjPoqFM_rg/edit?usp=sharing) |

## 🎯 Projeto final — Clubify

O **Clubify** é um protótipo web de gestão de sócios desenvolvido como projeto acadêmico. A solução demonstra o cadastro de sócios, consulta de modalidades, inscrição em atividades, acompanhamento de mensalidades e documentos, além da administração de sócios, turmas e valores.

A documentação completa da aplicação está em [Unidade 5/clubify/README.md](Unidade%205/clubify/README.md).

### Documento de Visão

#### Problema

A gestão manual ou dispersa das informações de sócios dificulta o cadastro, o acompanhamento das modalidades, mensalidades e documentos, além de gerar erros, retrabalho e baixa visibilidade sobre a situação dos usuários.

#### Objetivos

- Centralizar as informações dos sócios.
- Simplificar o cadastro e a inscrição em modalidades esportivas.
- Facilitar consultas sobre horários, mensalidades e documentos.
- Apoiar a administração de sócios, modalidades e turmas.
- Demonstrar requisitos de acessibilidade em uma interface clara e responsiva.

#### Escopo

**Dentro do escopo:**

- Página pública com apresentação do clube, modalidades e informações institucionais.
- Cadastro de sócio em etapas.
- Seleção de modalidade e registro de avaliação física/acessibilidade.
- Área do sócio para consulta de dados, mensalidades e documentos.
- Área administrativa para sócios, modalidades, turmas e pagamentos simulados.
- Persistência local com JSON e `localStorage`.

**Fora do escopo:**

- Banco de dados de produção.
- Integração financeira real.
- Autenticação institucional.
- Envio real de documentos.
- Armazenamento real de dados pessoais ou médicos.

#### Proposta de solução

O Clubify é um protótipo estático e responsivo desenvolvido com HTML, CSS e JavaScript. Os dados são simulados para validar os fluxos e a interface sem exigir servidor ou banco de dados.

Documentos relacionados:

- [README da aplicação](Unidade%205/clubify/README.md)
- [Documento consolidado do projeto](Unidade%205/Projeto_Engenharia-de-Requisitos_Clube%20(1).pdf)
- [Lean Canvas](Unidade%205/Lean%20Canvas.jpeg)

### Personas

Os perfis abaixo são uma síntese utilizada no README e devem ser confirmados com o PDF consolidado antes da entrega final.

| Persona | Características | Necessidades | Expectativas |
|---|---|---|---|
| **Sofia — candidata a sócia** | Interessada em praticar esporte no clube e pode usar celular ou computador. | Consultar modalidades, verificar horários e realizar o cadastro. | Processo simples, claro e informado em cada etapa. |
| **Rafael — sócio da piscina** | Sócio cadastrado que acompanha informações esportivas e administrativas. | Consultar inscrições, mensalidades e documentos. | Encontrar rapidamente seus dados e situação atual. |
| **Marina — administradora** | Responsável por sócios, modalidades, turmas e documentos. | Cadastrar sócios, validar documentos e atualizar vagas. | Visão organizada das informações e mudanças rápidas. |
| **Lucas — usuário com necessidade de acessibilidade** | Precisa registrar preferências ou necessidades de acessibilidade. | Informar dados físicos e de acessibilidade durante o cadastro. | Registro correto e sem barreiras no fluxo. |

Evidências no projeto:

- [Documento consolidado com personas](Unidade%205/Projeto_Engenharia-de-Requisitos_Clube%20(1).pdf)
- [Fluxo de cadastro](Unidade%205/clubify/pages/cadastro.html)
- [Painel do sócio](Unidade%205/clubify/pages/painel-socio.html)
- [Área administrativa](Unidade%205/clubify/pages/admin/socios.html)

### Jornada do Usuário

#### Jornada da candidata a sócia

1. Acessa a página inicial e conhece o Clubify.
2. Consulta modalidades, horários e mensalidades.
3. Inicia o cadastro e informa seus dados pessoais.
4. Seleciona modalidade e turma.
5. Registra avaliação física e necessidades de acessibilidade.
6. Simula o envio de documentos.
7. Revisa os dados e recebe a confirmação da inscrição.
8. Acessa a área do sócio para acompanhar a situação.

#### Jornada da administradora

1. Acessa o painel administrativo.
2. Consulta ou cadastra sócios.
3. Consulta dados e documentos.
4. Atualiza modalidades, turmas, horários e vagas.
5. Consulta valores e registra pagamentos simulados.

Evidências:

- [Página inicial](Unidade%205/clubify/index.html)
- [Consulta de modalidades](Unidade%205/clubify/pages/modalidades.html)
- [Cadastro](Unidade%205/clubify/pages/cadastro.html)
- [Painel do sócio](Unidade%205/clubify/pages/painel-socio.html)
- [Gestão de sócios](Unidade%205/clubify/pages/admin/socios.html)
- [Gestão de modalidades](Unidade%205/clubify/pages/admin/modalidades.html)
- [Gestão de valores](Unidade%205/clubify/pages/admin/valores.html)

### Backlog Estimado

Os pontos representam uma estimativa relativa de esforço: **1 = baixa**, **3 = média** e **5 = alta complexidade**.

| ID | Requisito | Prioridade | Estimativa |
|---|---|---|---:|
| RF01 | Cadastro de sócios | Must | 5 pontos |
| RF02 | Consulta de modalidades | Must | 3 pontos |
| RF03 | Consulta de horários e mensalidades | Must | 3 pontos |
| RF04 | Inscrição em modalidade | Must | 5 pontos |
| RF05 | Área do sócio | Must | 5 pontos |
| RF06 | Gestão administrativa de sócios | Must | 5 pontos |
| RF07 | Gestão de modalidades e turmas | Should | 5 pontos |
| RF08 | Validação simulada de documentos | Should | 3 pontos |
| RF09 | Registro simulado de pagamentos | Should | 3 pontos |
| RF10 | Avaliação física e acessibilidade | Could | 3 pontos |
| RF11 | Banco de dados real | Won't | Fora do escopo |
| RF12 | Integração financeira real | Won't | Fora do escopo |

Artefato relacionado:

- [Matriz MoSCoW](Unidade%204/Atividade_Matriz_Moscow.md)

### Avaliação da Comunidade

A avaliação foi realizada por meio de um documento público no Google Docs.

- [Documento/formulário preenchido](https://docs.google.com/document/d/1tb9uMr6w3YE9ZPiW28o3fFvi6VuDddGvyLjPoqFM_rg/edit?usp=sharing)
- [Referência no README da aplicação](Unidade%205/clubify/README.md)

**Ação recomendada:** exportar uma cópia em PDF ou Markdown para o repositório e remover a dependência de acesso externo.

### Rastreabilidade

| Requisito | História de usuário | Critério de aceitação | Evidência |
|---|---|---|---|
| RF01 — Cadastro | Como candidata a sócia, quero criar meu cadastro para me inscrever no clube. | Dados obrigatórios são aceitos e o cadastro fica disponível. | [Cadastro](Unidade%205/clubify/pages/cadastro.html) |
| RF02 — Modalidades | Como usuária, quero consultar modalidades para escolher uma atividade. | Modalidades são exibidas com informações correspondentes. | [Modalidades](Unidade%205/clubify/pages/modalidades.html) |
| RF03 — Horários e mensalidades | Como sócia, quero consultar horários e mensalidades. | Horário e valor correspondem à modalidade selecionada. | [Painel do sócio](Unidade%205/clubify/pages/painel-socio.html) |
| RF04 — Inscrição | Como candidata a sócia, quero realizar minha inscrição. | A inscrição é criada e exibida na área do sócio. | [Cadastro](Unidade%205/clubify/pages/cadastro.html) |
| RF05 — Área do sócio | Como sócia, quero acompanhar minha situação administrativa. | Dados, mensalidades e documentos ficam acessíveis. | [Painel do sócio](Unidade%205/clubify/pages/painel-socio.html) |
| RF06 — Administração | Como administradora, quero gerenciar sócios. | A administradora consulta e altera registros simulados. | [Gestão de sócios](Unidade%205/clubify/pages/admin/socios.html) |
| RF07 — Modalidades e turmas | Como administradora, quero atualizar turmas e vagas. | Alterações ficam disponíveis na consulta pública. | [Gestão de modalidades](Unidade%205/clubify/pages/admin/modalidades.html) |
| RF08 — Documentos | Como administradora, quero consultar documentos. | A situação documental pode ser consultada e alterada. | [Detalhe do sócio](Unidade%205/clubify/pages/admin/socio-detalhe.html) |
| RF09 — Pagamentos | Como administradora, quero registrar mensalidades. | A situação da mensalidade fica disponível ao sócio. | [Gestão de valores](Unidade%205/clubify/pages/admin/valores.html) |

Diagramas relacionados:

- [Diagrama de casos de uso](Unidade%205/Diagrama%20de%20caso%20de%20uso.png)
- [Diagrama de classes](Unidade%205/Diagrama%20de%20classes.png)
- [Do requisito ao diagrama de casos de uso](Unidade%205/Do_Requisito_ao_Diagrama_de_Casos_de_Uso_Unidade5.pdf)

## 📚 Atividades por unidade

| Unidade | Conteúdo | Link |
|---|---|---|
| Unidade 1 | Visão geral da Engenharia de Requisitos | [Pasta da Unidade 1](Unidade%201/) |
| Unidade 2 | Análise de negócio — IIBA e BABOK | [Pasta da Unidade 2](Unidade%202/) |
| Unidade 3 | BPM e CBOK | [Pasta da Unidade 3](Unidade%203/) |
| Unidade 4 | Técnica MoSCoW | [Pasta da Unidade 4](Unidade%204/) — [Matriz MoSCoW](Unidade%204/Atividade_Matriz_Moscow.md) |
| Unidade 5 | Produção de requisitos, UML e projeto final | [Pasta da Unidade 5](Unidade%205/) |
| Unidade 6 | História em quadrinhos | [Pasta da Unidade 6](Unidade%206/) — [História em quadrinhos](Unidade%206/Imagens/historia%20em%20quadrinho.md) |
| Unidade 7 | Gestão ágil de software | [Pasta da Unidade 7](Unidade%207/) — [Documento](Unidade%207/Gest%C3%A3o%20%C3%81gil%20de%20Software.md) |

## 🗂️ Artefatos complementares

- [História em quadrinhos](Unidade%206/Imagens/historia%20em%20quadrinho.md)
- [Quadrinhos — imagens](Unidade%206/Imagens/)
- [Gestão ágil de software](Unidade%207/Gest%C3%A3o%20%C3%81gil%20de%20Software.md)
- [Matriz MoSCoW](Unidade%204/Atividade_Matriz_Moscow.md)
- [Diagrama de casos de uso](Unidade%205/Diagrama%20de%20caso%20de%20uso.png)
- [Diagrama de classes](Unidade%205/Diagrama%20de%20classes.png)
- [Lean Canvas](Unidade%205/Lean%20Canvas.jpeg)
- [Edital do Clubify](Unidade%205/clubify/assets/edital-clubify.pdf)
- [Documento consolidado em PDF](Unidade%205/Projeto_Engenharia-de-Requisitos_Clube%20(1).pdf)

## 🗂️ Estrutura atual do repositório

```text
.
├── Unidade 1/
├── Unidade 2/
├── Unidade 3/
├── Unidade 4/
│   └── Atividade_Matriz_Moscow.md
├── Unidade 5/
│   ├── clubify/
│   ├── Diagrama de caso de uso.png
│   ├── Diagrama de classes.png
│   ├── Do_Requisito_ao_Diagrama_de_Casos_de_Uso_Unidade5.pdf
│   ├── Lean Canvas.jpeg
│   └── Projeto_Engenharia-de-Requisitos_Clube (1).pdf
├── Unidade 6/
│   └── Imagens/
├── Unidade 7/
│   └── Gestão Ágil de Software.md
├── LICENSE
└── README.md
```

## 🛠️ Tecnologias

- HTML5
- CSS3
- JavaScript
- JSON
- `localStorage`
- Markdown
- GitHub Pages
- Figma
- Git
- GitHub

## ✅ Checklist de conformidade

| Item solicitado | Estado | Evidência |
|---|---|---|
| Documento de Visão | Presente no README | Problema, objetivos, escopo e solução documentados. |
| Personas | Presente no README | Perfis, necessidades e expectativas documentados. |
| Jornada do Usuário | Presente no README | Jornadas pública e administrativa documentadas. |
| Backlog estimado | Presente no README | Requisitos priorizados e estimados. |
| Avaliação da Comunidade | Documento externo | Link público identificado. |
| Rastreabilidade | Presente no README | Requisitos, histórias, critérios e entregas relacionados. |
| Matriz MoSCoW | Presente em arquivo dedicado | [Abrir arquivo](Unidade%204/Atividade_Matriz_Moscow.md) |
| Organização do repositório | Presente | Estrutura atual organizada por unidades. |

## 👥 Integrantes

- Adriano Lisarb Guzman Moura Batista
- Erica Pereira da Silva
- Ana Beatriz de Almeida Ramos
- Christian Calebe Ferreira Campos Silva

## 📄 Licença

Este repositório utiliza a licença **Creative Commons Zero v1.0 Universal (CC0-1.0)**. Consulte o arquivo [LICENSE](LICENSE).

**Instituição:** Centro Universitário de Brasília — CEUB  
**Curso:** Bacharelado em Engenharia de Software  
**Ano:** 2026