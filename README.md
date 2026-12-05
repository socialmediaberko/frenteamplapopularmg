# Central de Operações

Plataforma de organização e acompanhamento das atividades de uma organização. A proposta é reunir projetos, tarefas, pessoas, reuniões, calendário e informações de orçamento em um único ambiente, com um assistente de IA como principal ponto de entrada para registrar e organizar informações.

> **Status:** protótipo de interface (frontend estático). Os dados são fictícios e as integrações com IA, banco de dados e serviços externos ainda não estão implementadas.

## Objetivo

Reduzir informações desencontradas, tarefas esquecidas e conflitos de agenda. A plataforma deverá permitir que os integrantes registrem informações em linguagem natural por meio de um chatbot. A IA deverá interpretar essas informações, relacioná-las aos projetos existentes e, conforme as permissões e regras definidas, organizar tarefas, responsáveis, prazos, reuniões e atualizações.

## Funcionalidades previstas

### Dashboard
- Visão geral dos projetos ativos.
- Tarefas pendentes e demandas urgentes.
- Próximas reuniões e compromissos.
- Alertas para demandas sem responsáveis.
- Sinais de possível sobrecarga de integrantes.
- Atividade recente da organização.

### Projetos
- Cadastro de projetos e descrição geral.
- Responsável pela gestão.
- Pessoas participantes.
- Status e acompanhamento geral.
- Frentes de execução ou subprojetos, conforme a necessidade.
- Tarefas e reuniões relacionadas.

### Tarefas
- Descrição e projeto relacionado.
- Responsável.
- Prazo (deadline).
- Prioridade.
- Status: pendente, em andamento ou concluída.

A proposta é manter o acompanhamento simples, sem transformar a plataforma em uma ferramenta complexa de produtividade.

### Pessoas
- Nome e e-mail.
- Projetos dos quais participa.
- Tarefas atribuídas.
- Disponibilidade para reuniões.
- Perfil com informações complementares acessíveis quando necessário.

### Reuniões
- Data, horário e participantes.
- Pauta.
- Link de videoconferência.
- Ata e decisões.
- Encaminhamentos convertidos em tarefas.
- Lembretes e notificações.

### Calendário
- Visão centralizada de reuniões, eventos e prazos.
- Integração planejada com Google Calendar.

### Orçamentos
- Estimativa por projeto.
- Valor aprovado.
- Gastos registrados.
- Saldo estimado.

O módulo é destinado ao acompanhamento básico de recursos, não à gestão contábil ou financeira completa.

### Chatbot com IA
O chatbot será o principal canal de interação com a plataforma. Os integrantes poderão registrar informações livremente, por exemplo:

> Precisamos organizar uma campanha de arrecadação. Marina ficará responsável pela comunicação, Pedro vai revisar os materiais e precisamos marcar uma reunião com a equipe na próxima semana.

Na versão conectada, a IA deverá:
1. Interpretar a mensagem e identificar projetos, pessoas, tarefas, datas e reuniões.
2. Consultar os registros existentes para localizar relações e evitar duplicidades.
3. Identificar informações ausentes ou ambíguas e perguntar quando necessário.
4. Organizar as informações nos módulos correspondentes.
5. Executar ações externas autorizadas, como criar eventos e reuniões.
6. Informar o que foi criado ou atualizado e o que ainda depende de confirmação.

A IA deverá atuar como **organizadora e executora**, respeitando regras de autorização. Ações externas, convites e alterações relevantes deverão ter controles de confirmação e histórico.

## Integrações planejadas

| Serviço | Finalidade | Situação |
|---|---|---|
| Google Calendar | Consultar disponibilidade e gerenciar eventos | Não implementado |
| Google Meet | Criar reuniões e links | Não implementado |
| Gmail | Enviar convites e notificações | Não implementado |
| Google Drive | Armazenar e consultar atas e documentos | Não implementado |
| WhatsApp Business Platform | Canal futuro de interação e notificações | Não implementado |
| Provedor de IA | Interpretar mensagens e acionar operações | Não implementado |
| Banco de dados | Persistir projetos, pessoas, tarefas e eventos | Não implementado |

As integrações deverão utilizar APIs oficiais e credenciais protegidas no backend. Não armazenar chaves de API, tokens ou senhas no código frontend ou neste repositório.

## Estrutura atual

O protótipo inicial está concentrado em um único arquivo:

```text
central-de-operacoes/
├── index.html
└── README.md
```

O arquivo HTML contém a estrutura da interface, estilos CSS e interações demonstrativas em JavaScript.

> Se o arquivo recebido estiver nomeado como `central_de_operacoes.html`, renomeie-o para `index.html` antes de publicar no GitHub Pages, ou ajuste o nome conforme a configuração de publicação.

## Como executar localmente

Não é necessário instalar dependências para visualizar o protótipo.

1. Clone ou baixe este repositório.
2. Abra o arquivo `index.html` no navegador.
3. Navegue pelos módulos e teste os elementos interativos.

Também é possível executar um servidor local simples com Python:

```bash
python -m http.server 8000
```

Depois, acesse `http://localhost:8000`.

## Publicar com GitHub Pages

1. Envie `index.html` e `README.md` para a raiz do repositório.
2. No GitHub, abra **Settings → Pages**.
3. Em **Build and deployment**, selecione **Deploy from a branch**.
4. Escolha a branch principal (por exemplo, `main`) e a pasta `/ (root)`.
5. Salve e aguarde a publicação.
6. Acesse o endereço disponibilizado pelo GitHub Pages.

O GitHub Pages hospeda arquivos estáticos. Ele é adequado para testar e publicar a interface, mas não substitui um backend para autenticação, banco de dados, IA ou integrações com APIs.

## Arquitetura desejada

A arquitetura final deverá separar interface, serviços e dados:

```text
Interface web
    |
    v
Backend / API
    |
    +---- Serviço de IA e interpretação
    |
    +---- Regras de negócio e permissões
    |
    +---- Banco de dados central
    |
    +---- Integrações externas
             +---- Google Calendar
             +---- Google Meet
             +---- Gmail
             +---- Google Drive
             +---- WhatsApp Business Platform
```

### Entidades principais previstas

- **Pessoa:** nome, e-mail, disponibilidade e participação em projetos.
- **Projeto:** nome, descrição, status, responsável e orçamento.
- **Frente de projeto:** agrupamento de atividades ou subprojetos.
- **Tarefa:** descrição, projeto, responsável, prazo, prioridade e status.
- **Reunião:** data, horário, participantes, pauta, link, ata e decisões.
- **Evento:** compromissos e atividades no calendário.
- **Registro de orçamento:** valores estimados, aprovados e gastos por projeto.
- **Histórico de ações:** autor, data, ação realizada e alterações.
- **Interação com IA:** mensagem recebida, interpretação, ações propostas e resultado da execução.

## Regras importantes de produto

- A organização dos projetos deve ser flexível, sem exigir uma divisão fixa por setores.
- Os projetos podem ter frentes ou subprojetos quando necessário.
- Qualquer integrante poderá registrar informações pelo chatbot, respeitando as regras de acesso definidas.
- A visão principal deve priorizar tarefas pendentes, demandas urgentes e chatbot.
- Informações detalhadas de pessoas e projetos devem ficar disponíveis em páginas ou áreas expansíveis, sem sobrecarregar o dashboard.
- A IA deve identificar tarefas sem responsáveis e possíveis sobrecargas.
- A IA não deve inventar datas, horários, participantes ou valores.
- Quando faltarem informações essenciais, deverá perguntar antes de executar.
- Alterações relevantes e ações externas devem ter registro de auditoria.
- Dados sensíveis e credenciais devem ser protegidos desde a concepção do sistema.

## Segurança e privacidade

A plataforma poderá tratar dados pessoais de integrantes e informações relacionadas à atuação política da organização. Antes de entrar em produção, será necessário:

- Definir finalidade e necessidade de cada dado coletado.
- Implementar autenticação e controle de acesso.
- Proteger dados em trânsito e em repouso.
- Restringir credenciais e segredos ao backend.
- Registrar ações relevantes e alterações feitas pela IA.
- Definir políticas de retenção, exclusão e acesso aos dados.
- Avaliar os requisitos aplicáveis da LGPD, inclusive o tratamento de dados pessoais sensíveis quando houver.

O protótipo atual não deve ser utilizado para armazenar informações reais ou confidenciais.

## Próximas etapas de desenvolvimento

- [ ] Validar a navegação e a estrutura visual do protótipo.
- [ ] Definir stack do frontend e do backend.
- [ ] Definir banco de dados e modelo relacional.
- [ ] Implementar autenticação e permissões.
- [ ] Criar operações de cadastro, consulta, edição e exclusão dos módulos.
- [ ] Conectar o chatbot a um provedor de IA.
- [ ] Implementar interpretação estruturada e validação das ações propostas pela IA.
- [ ] Criar histórico de alterações e auditoria.
- [ ] Integrar Google Calendar, Meet, Gmail e Drive.
- [ ] Avaliar e implementar integração oficial com WhatsApp.
- [ ] Testar fluxos, permissões, segurança e confiabilidade antes da produção.

## Contribuição e evolução

Este repositório começa como um protótipo para validar a experiência e a organização dos módulos. Decisões de tecnologia, integrações e regras de negócio deverão ser documentadas conforme a implementação evoluir.

---

**Central de Operações** — um único lugar para organizar iniciativas, responsabilidades, prazos e decisões.
