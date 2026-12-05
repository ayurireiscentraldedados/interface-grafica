# Autoavaliação — Jorge Leão Salgado Neto

- **Nome:** Jorge Leão Salgado Neto
- **Equipe e trilha:** API Segurança Viária CE — Trilha A, API pública de dados abertos
- **Papel declarado no plano:** Público externo e evidências

> Arquivo preparado antecipadamente. As respostas de reflexão precisam ser escritas pela própria pessoa e conferidas contra o diário; não devem ser preenchidas com realizações futuras inventadas.

## Parte 1 — O que você fez

### 1. Seu papel mudou durante o semestre? Por quê?

O núcleo do meu papel permaneceu focado em Público externo e evidências (divulgação, recrutamento de testadores, acompanhamento dos retornos e apoio na organização de feedbacks). Contudo, na prática, a atuação precisou ser ajustada conforme o amadurecimento do produto e a dinâmica da equipe:

Apoio técnico inicial (Semana 5): Participei da implementação e revisão das primeiras rotas de análise e do registro de logs na branch dev-jorge, antes de o foco migrar totalmente para a validação externa.

Mudança na estratégia de abordagem (Semanas 7 a 11): Como a divulgação apenas por formulário aberto teve baixa adesão espontânea, passei a atuar de forma mais ativa com convites individuais e publicação direcionada em rede profissional (LinkedIn) para garantir o alcance externo tanto da API quanto da interface /explorar.

Divisão na consolidação documental: Parte da condução das entrevistas iniciais e da consolidação formal dos arquivos de evidências (evidencias.csv e marcos) acabou sendo absorvida ou dividida com outros integrantes (especialmente Ayuri e Victor) para cumprir os prazos das entregas.

### 2. As três coisas mais substanciais que você produziu ou conduziu

Desenvolvimento e revisão na branch dev-jorge (Semana 5): Contribuição no código e integração das novas rotas analíticas e logs de acesso (commits 76e3c30, f8cb982, 0dafe8f, fc2ef4f e PRs #1 / #2).

Acompanhamento de testes externos e análise de fricção (Semanas 5 a 8): Envio inicial do link público e do formulário técnico, além da participação no 2º teste externo (evidencias/2026-11-06-teste-externo-02.md), identificando o impacto do cold start (~35s) do Render na percepção de disponibilidade do usuário.

Divulgação ativa em rede social e recrutamento para validação final (Semana 11): Publicação no LinkedIn ([https://lnkd.in/p/e6gjmv6q](https://lnkd.in/p/e6gjmv6q)) e abordagem ativa de pessoas externas para testar a API e a interface /explorar, contribuindo para a obtenção das 12 respostas consolidadas no formulário de usabilidade (evidencias/2026-11-27-forms-usabilidade-anonimizado.csv).

### 3. Quanto tempo a ação consumiu por semana?

Semana 1 (18/09): 1h (alinhamento inicial, estruturação do repositório e diário).

Semana 4 (09/10): 1h (definição de escopo, publicação inicial e definição de perfis externos).

Semana 5 (16/10): 2h (commits na branch dev-jorge, revisão de rotas e abertura do formulário externo).

Semana 8 (06/11): 1h (acompanhamento e registro do 2º teste externo).

Semanas 11 e 12 (27/11 e 04/12):

## Parte 2 — O que aconteceu com a ação

Indicador |	Planejado |	Obtido
consultas úteis bem-sucedidas |	≥ 30	| 41 (consolidadas até 12/11 em evidencias/2026-11-12-resumo-acessos.md, além das verificações posteriores)


pessoas externas testando |	≥ 3	 | 3 testes qualitativos documentados (Marco 2) + 12 respostas no formulário de usabilidade (Marco 3, sujeitas à verificação de unicidade/vínculo)

mudanças motivadas pelo público |	≥ 2	| 4 melhorias implementadas (2 no /docs no Marco 2 + 2 na interface /explorar no Marco 3)

### Onde a diferença entre planejado e obtido foi maior?

Em termos numéricos de produto, todos os indicadores mínimos foram atingidos ou superados (41 consultas úteis contra 30 planejadas; 4 melhorias aplicadas contra 2 planejadas).

A maior diferença entre o planejado e o obtido ocorreu na forma de captação e comprovação das evidências e na carga horária registrada:

Planejávamos obter retorno espontâneo enviando o link da API e o formulário aberto, mas descobrimos que usuários externos raramente testam uma API pura sem convite direto ou sem uma interface visual de entrada (o que motivou a criação da página /explorar na Semana 11).

Além disso, embora tenhamos coletado 12 respostas no formulário final, faltou rigor no protocolo inicial para comprovar documentalmente a unicidade e o vínculo externo de cada respondente (apontado no Marco 3).

### Alguém de fora usou o produto? Como você sabe?

Sim. Sabemos por meio de três tipos de evidências registradas no repositório:

Logs técnicos do servidor: O middleware gravou linhas estruturadas ACESSO no stdout do Render (evidencias/2026-11-12-logs-render.txt), contabilizando 41 consultas úteis bem-sucedidas às rotas /api/v1/* em datas distintas (como 29/10 e 12/11).

Testes observados sem orientação: Três sessões documentadas com perfis externos (estudante de graduação externo em 23/10, estudante de comunicação/jornalismo em 06/11 e desenvolvedor web em 12/11), registradas em evidencias/ e evidencias.csv.

Formulário de usabilidade da interface /explorar: 12 respostas externas coletadas entre 23 e 24/11 após divulgação direta e postagem no LinkedIn (evidencias/2026-11-27-forms-usabilidade-anonimizado.csv).
### O que o público disse que você não esperava ouvir?

Três retornos fugiram do que esperávamos tecnicamente:

Confusão do cold start com site fora do ar: No 2º teste externo (06/11), a espera de ~35 segundos para o servidor gratuito do Render "acordar" fez a testadora achar inicialmente que o link estava quebrado — um problema de infraestrutura gratuita que impacta diretamente a confiança do usuário leigo.

Barreira de entrada do Swagger (/docs) e códigos IBGE: Esperávamos que a documentação automática do FastAPI bastasse, mas o público tentou digitar o nome do município ("Fortaleza") em vez do código IBGE (2304400) e teve dúvidas sobre o formato da rodovia (116 vs. BR-116).

Questionário considerado longo demais: Ao validar o formulário de avaliação antes da divulgação ampla (Semana 11), recebemos o retorno de que ele estava cansativo, o que nos obrigou a reduzi-lo para 7 perguntas objetivas para não perder respondentes.

## Parte 3 — O que aconteceu com você

### O que você não sabia fazer em agosto e sabe agora?

Em agosto, eu não tinha experiência prática em conduzir validação de software com usuários reais sem dar instruções prévias ("teste do estranho"), nem em transformar reclamações informais de uso em requisitos concretos de melhoria e evidências auditáveis em um repositório Git. Também aprendi na prática o fluxo colaborativo com branches individuais (dev-jorge), Pull Requests e acompanhamento de logs em ambiente de nuvem (Render).

### Qual erro custou mais tempo? O que faria diferente?

O erro que mais custou tempo e retrabalho foi subestimar a dificuldade de recrutar testadores externos e deixar a consolidação das evidências para perto dos prazos dos marcos.

Como demoramos a fazer convites diretos e depender apenas de link aberto não gerou engajamento, os testes ficaram concentrados nas vésperas das entregas. Além disso, o atraso na sincronização dos registros no diário e na branch main exigiu revisões retrospectivas da equipe (como na Semana 10 e no fechamento do Marco 3).

O que faria diferente: Iniciaria a abordagem ativa (convites individuais e LinkedIn) logo na primeira semana em que a URL ficou no ar (Semana 4), já utilizando um formulário curto com campos claros de vínculo, e registraria minhas horas e evidências no diário na mesma semana em que ocorreram.

### O que faltou para a ação sair melhor?

Faltou constância semanal no registro do processo (tanto das minhas horas quanto do status das evidências no evidencias.csv) e um ciclo final de reteste com o público externo após aplicarmos as duas últimas melhorias na interface /explorar (validação contextual e busca por prefixo único na Semana 11).

### A disciplina mudou algo sobre como você pensa dados públicos ou para quem programa?

Sim. Ficou claro que "disponibilizar dados abertos" não significa apenas colocar um banco ou uma API no ar. Se o dado exige que o usuário saiba códigos internos (como o código IBGE) ou entenda termos técnicos de API sem exemplos claros, ele continua inacessível para quem realmente precisa dele (como estudantes ou jornalistas). Programar para o público externo exige pensar na experiência de quem não conhece a estrutura interna do sistema.

## Parte 4 — A equipe

### Como o trabalho se distribuiu, honestamente?

O grupo distribuiu bem as tarefas durante o planejamento: abraçamos a proposta inicial do Victor e trabalhamos juntos para aprimorá-la. Assumi a frente de infraestrutura e publicação, mas houve colaboração entre todos para vencer as demandas que surgiam. Mesmo com oscilações de produtividade entre as semanas, essa divisão de responsabilidades foi fundamental para a evolução do produto.

### O que cada integrante fez que você não teria feito sozinho?

Embora as responsabilidades técnicas tenham sido bem definidas desde o início, o ritmo de entrega variou bastante entre os integrantes ao longo do semestre:

Victor: respondeu pela concepção inicial do projeto e pela integração da camada analítica com o DuckDB.

Felipe: desenvolveu as principais rotas de análise e conduziu a refatoração dos testes automatizados.

Eduardo: implementou as rotas temporais e preparou a estrutura inicial de container e deploy.

Eu: Elaboração do formulário de pesquisa técnica no Google Forms.

Ayuri (eu): assumi a estruturação do repositório, a gestão do Git e toda a frente de documentação (README.md, /docs e Swagger), além de conduzir os testes com o público externo, contabilizar os acessos e consolidar os relatórios formais dos Marcos e do Diário de Bordo.

### Houve momento em que a equipe travou? Como saiu?

Sincronização das entregas na main (Semanas 9 e 10): No Marco 2, parte das evidências e do preenchimento documental ficou dispersa entre branches locais e não subiu para a main antes da verificação do professor. A equipe destravou a situação centralizando a revisão documental e consolidando tudo diretamente na main na Semana 10.

Baixa adesão de usuários externos e barreira técnica da API (Semanas 7 e 11): Pessoas de fora da área de computação tinham dificuldade de testar apenas rotas JSON no Swagger e ignoravam formulários longos. Saímos desse impasse mudando a abordagem para convites diretos/LinkedIn, encurtando o formulário para 7 perguntas e criando a interface /explorar para facilitar o acesso visual aos dados.
