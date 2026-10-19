# Tutorial de uso — Horários de acesso ao curso

Plugin `local_sis_courseschedule` (versão 0.2.0, **alpha**) para Moodle 4.5 a 5.3. Bloqueia temporariamente o acesso **online** a cursos selecionados fora dos horários configurados, sem alterar matrículas, notas ou progresso.

## 1. Instalação

1. Copie a pasta do plugin para `local/sis_courseschedule` na raiz do Moodle. Em instalações com diretório `public/`, o destino é `public/local/sis_courseschedule`.
2. Acesse **Administração do site > Notificações** e conclua a atualização.
3. Requisito: PHP compatível com a sua versão do Moodle (8.1+ no 4.5; 8.2+ no 5.0 e 5.1; 8.3+ no 5.2 e 5.3).

## 2. Configurar os horários de um curso

1. Abra o curso com uma conta que tenha a permissão de gestão.
2. Nas configurações do curso, clique em **Horários de acesso**. Endereço direto: `/local/sis_courseschedule/edit.php?courseid=ID_DO_CURSO`.
3. Marque **Restringir o acesso aos horários programados** (sem isso a regra fica guardada, mas o acesso segue liberado) e escolha o **fuso horário** do curso (por exemplo, `America/Fortaleza`).
4. Na grade **Horários permitidos**, marque os períodos em que o curso fica aberto (veja abaixo).
5. Clique em **Salvar alterações**. Você volta para a página do curso, com a confirmação do horário salvo. A regra vale a partir das próximas requisições.

### Como usar a grade semanal

A grade tem os dias da semana nas colunas e linhas de 30 minutos.

- **Permitir horários:** clique e arraste sobre as células de um dia. Os horários permitidos ficam em azul.
- **Remover horários:** comece o arraste sobre uma célula azul.
- **Ajuste fino:** a lista **Períodos permitidos**, abaixo da grade, mostra cada período com início e término editáveis em `HH:MM` e o botão **Remover**. Ela também é a alternativa para uso pelo teclado.
- **Adicionar período:** escolha o dia e clique em **Adicionar período (08:00-12:00)**; depois ajuste os horários na lista.
- **Copiar segunda-feira para terça a sexta:** replica os períodos de segunda nos dias úteis.
- **Limpar semana:** remove todos os períodos.
- **Celular:** um toque marca ou desmarca uma célula de 30 minutos; use a lista para minutos exatos.

Exemplo: acesso de segunda a sexta, das 08:00 às 12:00 e das 14:00 às 18:00. Arraste esses dois blocos na segunda-feira e use **Copiar segunda-feira para terça a sexta**.

### Regras dos períodos

- O início é inclusivo e o término é exclusivo: `08:00–18:00` permite às 08:00 e bloqueia às 18:00.
- Dias sem período ficam **fechados**.
- É possível ter vários períodos no mesmo dia; períodos que se tocam ou se sobrepõem são unidos.
- `24:00` só pode ser usado como término.
- Períodos que atravessam a meia-noite devem ser divididos em dois, um em cada dia (segunda 22:00–24:00 e terça 00:00–02:00).
- O fuso é fixo para o curso. Mudar o fuso do perfil do aluno não altera a decisão.
- Uma regra ativa precisa de pelo menos um período selecionado.

### Desativar a regra

Desmarque **Restringir o acesso aos horários programados** e salve. Cursos sem regra, ou com a regra desativada, seguem o acesso normal do Moodle.

## 3. Permissões

| Capability | Efeito | Padrão |
|---|---|---|
| `local/sis_courseschedule:manage` | Permite configurar os horários do curso | Gestor e professor editor |
| `local/sis_courseschedule:bypass` | Ignora a restrição de horário | Gestor e professor editor |

- É possível conceder gestão **sem** bypass. Nesse caso, a pessoa continua acessando a configuração com o curso fechado.
- O plugin não concede matrícula nem substitui as verificações normais do Moodle.
- Administradores seguem a semântica normal de capabilities do Moodle.

## 4. O que o aluno vê

Fora do horário, o navegador mostra **"Não é possível acessar este curso no momento."**, com os dias, os intervalos permitidos e o fuso, além do botão **Ir para Meus cursos**. Os outros cursos do aluno continuam disponíveis.

Nos serviços web e no aplicativo, as funções cobertas devolvem o erro `courseaccessclosed` com o mesmo texto.

## 5. O que é coberto

- Página do curso, atividades e arquivos protegidos dos módulos que verificam o login do curso.
- Serviços web e AJAX que validam o contexto do curso.
- `core_course_get_contents`, que devolve `courseaccessclosed`.
- Eventos de calendário de cursos fechados são removidos das respostas dos serviços de calendário. O filtro roda depois da paginação do Moodle, então uma página pode vir com menos itens que o limite pedido.
- Cada nova operação online é reavaliada, inclusive com um token emitido enquanto o curso estava aberto.

## 6. Limites conhecidos

- **Fora do escopo desta versão:** exportação iCalendar por token, marcação de questões em tentativa já aberta (`toggleflag`) e componentes de terceiros que não passem pelos pontos cobertos.
- **Conteúdo já carregado** no navegador ou baixado no aplicativo pode continuar visível. Cards, listagens e resumos de apresentação do curso podem continuar visíveis.
- **Moodle App oficial 5.2.1:** pode descartar envios offline de tarefa e fórum feitos fora do horário, porque trata a negativa do servidor como erro definitivo. Oriente os alunos a sincronizar enquanto o curso está aberto. Esse comportamento foi analisado no código do app e não foi validado em dispositivo.
- **Questionário em andamento:** navegação, autosave e envio podem ser negados após o fechamento. Não há tolerância automática.
- CLI e cron não recebem o bloqueio. O processamento automático de tentativas continua a cargo do Moodle.
- Os dados são removidos quando o curso é excluído. Cópia e restauração **não** levam a regra: reconfigure o curso resultante.
- O plugin não registra histórico de tentativas de acesso nem a identidade de quem editou a regra.
