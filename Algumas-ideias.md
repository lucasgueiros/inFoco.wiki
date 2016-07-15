## "Ideia Principal"

Um app que fica por trás:

1. Identifica os problemas e dificuldades do usuário
2. Apresenta e ensina técnicas de estudo, gerência e organização
3. Apresente e ajuda a utilizar aplicativos e outras ferramentas
4. Faz uma ponte entre ferramentas
5. Verifica o progresso e ajuda a se organizar
6. Motiva e incentiva o estudante

## Objetivos/ideias:

* Facilmente extensível
* Não reinvente a roda: use apps que já fazem o necessário
* Focado em estudantes de verdade
* Liberdade (posso faltar aula, me atrasar, deixar pra lá: tudo sem dar erro)
* Início rápido - baixar e começar a usar
* o app não monopoliza o usuário
* Adaptação ao usuário

## Forma de desenvolvimento/arquitetura

* O app proveria uma estrutura básica com:
    * organização básica de estudos (turmas, horário, tarefas, disciplicas etc)
    * conexão com outras ferramentas (app de tarefas, agenda, anotações etc)
    * preferências do usuário
    * notificações e coisas no próprio celular
    * acompanhamento do progresso e adaptação
* Junto com a estrutura básica estaria o RPG:
    * Ele teria os elementos básicos e o mapa
    * Cada extensão adicionaria novos elementos ao mapa
* A partir daí coisas tipo “extensões” seriam colocadas no app, cada uma com uma história de usuário:
    * Essas história serão formadas por:
        * Identificação do problema
        * Soluções possíveis
        * Criação de hábitos
        * Uso de outras ferramentas
        * Motivação e outras coisas
    * De preferência, essas histórias devem estar num nível de abstração maior:
        * Podem estar escritas em arquivos XML que serão executados pelo app, por exemplo

## Metodologia de desenvolvimento

* Basicamente SCRUM
* Falar com o setor pedagógico:
    * eles podem nos dar pessoas problemáticas e utilizarmos o app para ajudá-las
    * eles podem nos ensinar técnicas e ferramentas
* Vamos criar uma versão inicial do App de implemente uma funcionalidade e dar para um grupo de usuários testar
* A cada 1 ou 2 semanas nos encontramos de vemos os problemas: de estudos e do app
* A partir daí elegemos algumas histórias para eles desenvolver
* Apresentamos as histórias desenvolvidas na semana passada 
    * Ou atualizamos o App e deixamos eles descobrirem

## Outras ideias

* Usar o GitHub para organizar e desenvolver o projeto
* Divulgar páginas, sites, canais etc que podem ajudar ou entreter
    * how to study in college
    * universidade capenga
    * etc

## Técnicas de Android

* Pasta do App no Drive: https://developers.google.com/drive/android/appfolder
* Usando o Google Agenda: https://developers.google.com/google-apps/calendar/
* API do todoist: https://developer.todoist.com/
* Material design: https://developer.android.com/design/index.html
* Recursos do android: https://developer.android.com/guide/topics/resources/overview.html
* Notificações:https://developer.android.com/guide/topics/ui/notifiers/notifications.html