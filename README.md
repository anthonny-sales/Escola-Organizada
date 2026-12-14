# Escola Organizada

**Organize suas atividades. Priorize suas tarefas. Conclua seus projetos.**

O **Escola Organizada** é uma plataforma desenvolvida para auxiliar estudantes na organização da rotina escolar, oferecendo recursos para gerenciar atividades, acompanhar prazos, estruturar projetos e visualizar o progresso dos estudos.

A proposta vai além de uma simples agenda ou lista de tarefas: transformar as responsabilidades escolares em um **plano de ação organizado por prioridades**, ajudando o estudante a compreender o que precisa ser feito, quando começar e quais atividades merecem maior atenção.

---

## Sumário

- [Visão geral](#visão-geral)
- [O problema](#o-problema)
- [Objetivos](#objetivos)
- [Como funciona](#como-funciona)
- [Sistema de prioridade](#sistema-de-prioridade)
- [Funcionalidades](#funcionalidades)
- [Público-alvo](#público-alvo)
- [Tecnologias utilizadas](#tecnologias-utilizadas)
- [Publicação no GitHub Pages](#publicação-no-github-pages)
- [Diferenciais](#diferenciais)
- [Equipe de desenvolvimento](#equipe-de-desenvolvimento)
- [Status do projeto](#status-do-projeto)

---

## Visão geral

A rotina escolar envolve diferentes responsabilidades: atividades, provas, trabalhos, projetos e prazos que precisam ser administrados ao longo do período letivo.

Nesse cenário, nem sempre é fácil manter tudo organizado. Saber que existem tarefas pendentes é apenas uma parte do desafio; também é necessário identificar quais devem ser realizadas primeiro e como distribuir o tempo disponível.

O Escola Organizada foi idealizado para atender a essa necessidade, reunindo ferramentas de organização e acompanhamento em um único ambiente.

Com a plataforma, o estudante pode registrar suas responsabilidades, definir características para cada atividade e acompanhar sua evolução de maneira mais clara.

## O problema

A dificuldade de organização é uma situação comum entre estudantes que precisam lidar com várias responsabilidades simultaneamente.

Entre os principais desafios estão:

- Esquecer atividades e compromissos escolares;
- Perder o controle dos prazos de entrega;
- Ter dificuldade para identificar prioridades;
- Acumular tarefas próximas da data de entrega;
- Não conseguir dividir projetos maiores em etapas;
- Ter pouca visibilidade sobre o próprio progresso.

O projeto busca oferecer uma solução para esses desafios, tornando a organização da rotina escolar mais simples e estruturada.

## Objetivos

O principal objetivo do Escola Organizada é ajudar estudantes a administrar suas responsabilidades acadêmicas e desenvolver uma rotina de estudos mais organizada.

A plataforma busca:

- Centralizar atividades, provas, trabalhos e projetos;
- Facilitar a identificação das tarefas prioritárias;
- Permitir o acompanhamento de prazos;
- Organizar projetos em etapas menores;
- Acompanhar o progresso das atividades;
- Oferecer uma visão geral da rotina escolar;
- Identificar possíveis acúmulos de tarefas.

## Como funciona

O funcionamento da plataforma parte do cadastro e da organização das atividades escolares.

Ao registrar uma atividade, o estudante informa características que ajudam o sistema a compreender melhor aquela tarefa:

| Informação | Descrição |
|---|---|
| Nome | Identificação da atividade. |
| Matéria | Disciplina relacionada à tarefa. |
| Prazo de entrega | Data limite para conclusão. |
| Dificuldade | Nível de dificuldade da atividade. |
| Importância | Grau de importância atribuído à tarefa. |
| Tempo estimado | Previsão de tempo necessário para realizá-la. |

Com essas informações, o sistema calcula uma prioridade para auxiliar o estudante na organização das tarefas.

Além disso, os projetos podem ser separados em etapas menores, permitindo acompanhar seu desenvolvimento até a conclusão.

## Sistema de prioridade

Um dos principais conceitos do Escola Organizada é a organização baseada em prioridades.

Em vez de apresentar somente uma relação de tarefas pendentes, a plataforma considera diferentes fatores para ajudar o estudante a identificar quais atividades merecem atenção primeiro.

Os fatores considerados são:

**1. Prazo de entrega**

Considera a proximidade da data limite para realização da atividade.

**2. Dificuldade**

Leva em consideração o nível de dificuldade informado pelo estudante.

**3. Importância**

Considera o grau de importância atribuído à atividade.

**4. Tempo estimado**

Leva em conta a previsão de tempo necessário para concluir a tarefa.

A análise desses fatores permite estabelecer uma prioridade para cada atividade, contribuindo para uma organização mais consciente da rotina escolar.

> A proposta central é ajudar o estudante a responder: "O que eu devo fazer primeiro?"

## Funcionalidades

### Gerenciamento de atividades

Permite cadastrar, editar e acompanhar atividades escolares, reunindo suas principais informações em um único ambiente.

### Sistema de prioridade

Analisa prazo, dificuldade, importância e tempo estimado para auxiliar na identificação das atividades que precisam de maior atenção.

### Calendário escolar

Permite visualizar atividades, provas, trabalhos e outros compromissos de acordo com suas datas.

### Gerenciamento de projetos

Possibilita criar projetos e dividi-los em etapas menores, facilitando a organização e o acompanhamento de cada fase.

### Acompanhamento de progresso

Oferece uma visão do andamento das atividades e dos projetos, permitindo acompanhar o que já foi concluído e o que ainda está pendente.

### Alertas de acúmulo

Identifica situações em que várias atividades estão próximas dos respectivos prazos, ajudando o estudante a perceber possíveis concentrações de tarefas.

### Estatísticas

Apresenta informações sobre atividades concluídas, tarefas pendentes e progresso dos projetos.

## Público-alvo

O Escola Organizada foi desenvolvido pensando principalmente em estudantes que precisam administrar diferentes responsabilidades acadêmicas.

A plataforma tem como público-alvo:

- Estudantes do Ensino Fundamental;
- Estudantes do Ensino Médio;
- Estudantes do Ensino Técnico.

Sua proposta é atender diferentes rotinas escolares, oferecendo recursos que auxiliem na organização das atividades e no acompanhamento dos estudos.

## Tecnologias utilizadas

O desenvolvimento da aplicação utiliza as seguintes tecnologias e ferramentas:

| Tecnologia | Aplicação no projeto |
|---|---|
| **React** | Construção da interface e componentes da aplicação. |
| **TypeScript** | Tipagem e organização do código. |
| **Vite** | Ferramenta utilizada no ambiente de desenvolvimento. |
| **Tailwind CSS** | Estilização e construção da interface. |
| **React Router** | Gerenciamento da navegação entre páginas. |
| **Lucide React** | Biblioteca de ícones. |
| **LocalStorage** | Armazenamento de dados no navegador. |

## Publicação no GitHub Pages

Em **Settings > Pages**, defina **Build and deployment > Source** como **GitHub Actions**. O workflow `.github/workflows/deploy.yml` compila a aplicação e publica somente a pasta `dist`, incluindo o fallback necessário para as rotas do React Router. Não use publicação pela raiz do branch nem outro workflow Jekyll em paralelo.

## Diferenciais

O Escola Organizada não foi pensado apenas como uma agenda digital ou uma lista convencional de tarefas.

Seu principal diferencial está na combinação entre gerenciamento de atividades e análise de prioridades.

A plataforma considera características específicas de cada tarefa para oferecer uma visão mais organizada das responsabilidades do estudante.

Dessa forma, o projeto procura contribuir não apenas para o registro das atividades, mas também para o planejamento e a tomada de decisões durante a rotina escolar.

## Equipe de desenvolvimento

O Escola Organizada foi desenvolvido como um projeto acadêmico em equipe.

**Integrantes:**

- Anthonny
- Galvão
- Vitin
- Kauã

## Status do projeto

**Em desenvolvimento.**

O Escola Organizada continua em processo de desenvolvimento, com possibilidades de melhorias, ajustes e novas funcionalidades.

---

## Escola Organizada

**Mais organização para sua rotina. Mais clareza para suas prioridades.**
