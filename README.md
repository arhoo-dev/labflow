# LabFlow

Gestão de reservas e solicitações para laboratórios acadêmicos, desenvolvida em OutSystems 11 (Reactive Web App).

Autor(a): Adriel Ruda Henrique Ogawa Osorio | RA: 229404 | Curso: Inteligência Artificial e Automação Digital | Disciplina: Desenvolvimento de Aplicações Web Low-Code | Data: 31/12/2026

## 1. Problema

Em laboratórios e salas acadêmicas, as reservas costumam ser combinadas por mensagem, planilha ou papel. Isso gera conflito de horário, falta de registro de quem aprovou o quê e nenhuma visão consolidada do uso dos espaços. O LabFlow centraliza o processo: o estudante consulta e solicita, a equipe decide e o sistema valida, registra e mostra indicadores.

## 2. Funcionalidades

- Catálogo de recursos ativos, com busca por nome e filtro por tipo.
- Solicitação de reserva com recurso, data, horário, finalidade e justificativa.
- Validação de horários e bloqueio de conflitos, feitos no servidor.
- Recursos com confirmação imediata ou com aprovação da equipe.
- Minhas reservas, com filtro por situação e cancelamento de reservas futuras.
- Análise de solicitações: a equipe aprova ou recusa (a recusa exige motivo), com histórico de movimentações.
- Gestão de recursos: cadastro, edição e ativação/desativação, restrita ao administrador.
- Dashboard com filtro de período, indicadores (total, pendentes, aprovadas/concluídas, taxa de aprovação) e gráficos de reservas por situação e horas reservadas por recurso.
- Automações agendadas (Timers): expirar pendências vencidas, concluir reservas já realizadas e preparar lembretes.

## 3. Perfis e controle de acesso

| Perfil | O que pode fazer |
|---|---|
| Estudante | Consultar o catálogo, solicitar, ver e cancelar as próprias reservas |
| Equipe | Tudo do estudante, mais analisar solicitações e ver o Dashboard |
| Administrador | Tudo da equipe, mais gerir recursos |

O acesso é protegido em três camadas. As roles definem quais telas cada perfil pode abrir. As Server Actions do Core verificam a permissão no servidor, de modo que chamar a lógica fora da tela também é barrado. Por fim, o menu mostra apenas os links do perfil logado, por meio da action `ObterPerfilAtual`. Essa terceira camada é apenas conveniência de uso, e a segurança real está nas duas primeiras.

## 4. Arquitetura

O projeto tem quatro módulos:

- **LabFlow_Foundation** (Service): utilitários compartilhados.
- **LabFlow_Core** (Service): entidades, regras de negócio, actions e Timers.
- **LabFlow_Web** (Reactive Web App): telas e menu.
- **LabFlow_Email** (Reactive Web App): módulo dedicado ao envio de notificações, criado porque módulos Service não oferecem a aba de e-mails.

As telas não contêm regra de negócio. Elas coletam dados, chamam as actions do Core e exibem a mensagem devolvida (`Sucesso` e `Mensagem`). Assim, as regras ficam em um único lugar.

### Decisões de projeto

- A reserva e seu registro de histórico são gravados na mesma transação.
- Ao aprovar, o Core checa conflitos de novo, porque outra reserva pode ter sido aprovada no intervalo.
- Recursos são desativados, nunca excluídos, para preservar o histórico das reservas passadas.
- `DuracaoMinutos` é gravado na criação da reserva, para os indicadores de horas não recalcularem na leitura.
- Os Timers processam os registros em lotes.
- Uma falha no envio de e-mail não desfaz a operação principal.

## 5. Modelo de dados

- **Recurso**: Nome, TipoRecursoId, Localizacao, Descricao, Capacidade, ExigeAprovacao, Ativo, DataCriacao.
- **Reserva**: RecursoId, UserId, DataInicio, DataFim, DuracaoMinutos, FinalidadeId, Justificativa, StatusId, MotivoRecusa, DecididoPorUserId, DataDecisao, DataCriacao, LembreteEnviado.
- **HistoricoReserva**: ReservaId, StatusAnteriorId, StatusNovoId, UserId, Data, Observacao.
- **Static Entities**: TipoRecurso (Sala, Equipamento), StatusReserva (Pendente, Aprovada, Recusada, Cancelada, Expirada, Concluída) e Finalidade (Aula, Projeto, Pesquisa, Estudo).

**Os prints se encontram na pasta docs**

## 6. Regras de negócio principais

1. Uma reserva não pode começar no passado, e o término deve ser posterior ao início.
2. Dois horários do mesmo recurso não podem se sobrepor entre reservas ativas.
3. Recurso sem aprovação gera reserva Aprovada na hora. Recurso com aprovação gera reserva Pendente.
4. Só a equipe aprova ou recusa, e a recusa exige motivo.
5. Só o dono cancela a própria reserva, e apenas antes do início.
6. Só o administrador cadastra e altera recursos.
7. A taxa de aprovação considera apenas reservas decididas (aprovadas, concluídas e recusadas). Pendentes, canceladas e expiradas ficam fora do cálculo.

## 7. Automações

Três Timers rodam no Core: expiração de pendências cujo horário já passou, conclusão de reservas aprovadas já realizadas e envio de lembretes para reservas das próximas 24 horas (execução diária às 08:00). 

Notificações por e-mail: 
- A lógica de notificação está implementada, mas o servidor de e-mail não foi configurado nesta entrega. O sistema funciona normalmente sem ele.

## 8. Uso de IA

Foi utilizado um assistente de IA generativa como apoio na modelagem, e na implementação. As decisões de projeto, a montagem no Service Studio, os testes e a validação final foram realizadas por mim. O sistema em si não contém funcionalidade de IA.

## 9. Tecnologias

OutSystems 11 Version 11.55.103  (Service Studio), Reactive Web App, Aggregates, Server Actions, Timers, OutSystems Charts

## 10. Como acessar e testar

Aplicação: [LabFlow](https://personal-p2tzaopo.outsystemscloud.com/LabFlow_Web/Login)

Usuários de teste:

| Usuário | Perfil | Senha |
|---|---|---|
| estudante.teste | Estudante | [estudante.teste] |
| equipe.teste | Equipe | [equipe.teste] |
| admin.teste | Administrador | [admin.teste] |

### Roteiro de teste

1. Como **admin.teste**, abra Gestão de recursos e cadastre um recurso sem aprovação e outro com aprovação.
2. Como **estudante.teste**, abra Recursos, busque e filtre, e solicite uma reserva no recurso sem aprovação. Ela deve nascer Aprovada.
3. Repita o mesmo recurso e horário. O sistema deve informar o conflito.
4. Solicite o recurso com aprovação. Em Minhas reservas, ela deve aparecer como Pendente.
5. Como **equipe.teste**, abra Análise, aprove uma pendência e recuse outra com motivo. Confira o histórico na mesma tela.
6. Volte ao estudante e confira o status e o motivo da recusa. Cancele uma reserva futura.
7. Como **equipe.teste**, abra o Dashboard, confira indicadores e gráficos e altere o período.
8. Como **estudante.teste**, tente abrir Análise ou Dashboard pelo endereço. O acesso deve ser negado.

## 11. Capturas de tela

**Os prints se encontram na pasta docs**

## 12. Limitações e melhorias futuras

- Reservas recorrentes (por exemplo, toda terça-feira).
- Calendário visual de ocupação por recurso.
- Integração com autenticação institucional (SSO).
- Exportação dos indicadores em planilha.
- Regras de antecedência mínima e limite de reservas por usuário.
- [Notificações por e-mail em produção, se não estiverem configuradas.]
- A situação "Concluída" só é atribuída pelo Timer, depois que a reserva termina.
