# Especificações de Regras de Negócio e Mensagens do Sistema 

### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
14/03/2020|1.0|Regras de Negócio e Mensagens do Sistema| Eduarda Martins|

## 1. Regras de Negócio

### RNG001 
Quando o administrador solicita visualizar a lista de inscritos, o sistema apresenta as inscrições mais recentes no topo da lista.
### RNG002
Uma chamada corresponderá ao período de um turno em um local de trabalho durante determinado dia.
### RNG003 
O sistema exibirá para seleção apenas o nome dos voluntários que se disponibilizaram a trabalhar no turno e dia daquela chamada e que não foram previamente alocados em outra chamada no mesmo turno e dia.
### RNG004 
Quando o administrador remove um voluntário de uma chamada, o sistema exibe a mensagem [MSG002](#msg002) e o voluntário passa a estar disponível para todas as chamadas do mesmo turno e dia.
### RNG005 
Quando um voluntário não é atribuído para nenhuma chamada em algum turno em que se disponibilizou, não é possível publicar a distribuição de trabalho. O sistema exibe a mensagem [MSG004](#msg004).
### RNG006 
As solicitações de presença são apresentadas em uma lista e as mais recentes são exibidas no topo.
### RNG007 
A planilha retornada pelo sistema deve conter todas as informações necessárias para a emissão de certificados em sistema externo, seguindo os padrões do mesmo.
### RNG008 
As etapas do evento consistem nos períodos de exibição de diferentes informações aos voluntários e seus períodos devem ser definidos na criação do evento por um coordenador, podendo ser alterados posteriormente por um administrador.
### RNG009 
O sistema exibe apenas os registros de chamadas em que o voluntário esteve presente, apresentando os mais recentes no topo.
### RNG010 
O sistema deve exibir uma lista com todas as chamadas do evento, permitindo que voluntários que tenham trocado de local em uma emergência possam solicitar presença nas chamadas em que estiveram presentes.
### RNG011 
Juntamente com os locais específicos onde o voluntário trabalhará, o sistema apresentará um mapa do campus para auxiliar na pontualidade dos voluntários.
### RNG012 
Os turnos devem conter um limite de voluntários definido pelo coordenador para que exista uma distribuição melhor dos inscritos nas diferentes chamadas. O voluntário deve obrigatoriamente selecionar quatro turnos. No caso de menos de quatro turnos estiverem disponíveis, mais vagas serão disponibilizadas em outros turnos.
### RNG013 
As mensagens mais recentes serão exibidas no topo.

## 2. Mensagens do Sistema  

### MSG001 
Voluntário alocado com sucesso.
### MSG002 
Voluntário removido com sucesso.
### MSG003 
Distribuição de trabalho publicada com sucesso.
### MSG004 
Não é possível publicar a distribuição de trabalho com voluntários não alocados.
### MSG005 
Lista de chamada finalizada com sucesso.
### MSG006 
Lista de chamada editada com sucesso.
### MSG007 
Excluir chamada?
### MSG008 
Lista de chamada excluída com sucesso.
### MSG009 
Deseja $resposta a solicitação?
### MSG010 
Definir um novo período de $etapa?
### MSG011 
Evento cadastrado com sucesso.
### MSG012 
Evento atualizado com sucesso.
### MSG013 
Excluir evento?
### MSG014 
Evento excluído com sucesso.
### MSG015 
Dados de autenticação incorretos.
### MSG016 
As salas onde você ajudará ainda não foram definidas. Todas as atividades acontecem no IFRS - Campus Canoas.
### MSG017 
Definir disponibilidade?
### MSG018 
Disponibilidade definida com sucesso.
### MSG019
Publicar nova comunicação?
### MSG020 
Excluir comunicação?
### MSG021 
Salvar edição?
