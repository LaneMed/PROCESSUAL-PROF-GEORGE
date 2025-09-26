Acadêmica: Islaine De Almeida Medeiros
Curso: Engenharia de Software
Período: 2º Noturno

Exercícios Teóricos – Processos


1. Diferença entre Programa e Processo
- Programa: conjunto de instruções estático armazenado em disco.
- Processo: instância de um programa em execução, incluindo código, dados, pilha, registradores e contexto.

2. Estados de um Processo e Transições
- Novo: processo criado.
- Pronto: aguardando CPU.
- Executando: em execução na CPU.
- Esperando/Bloqueado: aguardando evento (ex: I/O).
- Finalizado: execução concluída.
Transições comuns:
- Novo → Pronto: carregado na memória.
- Pronto → Executando: escalonado pela CPU.
- Executando → Esperando: aguarda I/O.
- Executando → Pronto: preemptado.
- Esperando → Pronto: I/O concluído.
- Executando → Finalizado: término do processo.

3. PCB (Process Control Block)
Contém:
- PID (Identificador do processo)
- Estado do processo
- Registradores da CPU
- Ponteiros para arquivos abertos
- Gerenciamento de memória
- Estatísticas e contabilidade
- Controle de I/O

4. Recursos após o término de um processo
- Memória e arquivos liberados.
- PCB removido da tabela de processos.
- Se houver filhos, pode gerar processo zumbi até o pai coletar o status via wait().

5. fork() vs exec()
- fork(): cria novo processo duplicando o atual.
- exec(): substitui o processo atual por um novo programa.

6. Hierarquia de processos no UNIX
- Estrutura em árvore: cada processo tem um pai e pode ter filhos.
- Permite herança, controle e comunicação via sinais.

7. Memória Compartilhada vs Troca de Mensagens
- Memória compartilhada: rápida, precisa de sincronização.
- Troca de mensagens: mais segura, mas mais lenta devido ao overhead.

8. Exemplos de chamadas de sistema para IPC
- Memória compartilhada: shmget(), shmat(), shmdt()
- Filas de mensagens: msgget(), msgsnd(), msgrcv()
- Pipes: pipe(), read(), write()
- Sockets: socket(), send(), recv()

9. Importância do gerenciamento de processos
- Coordena CPU, memória e I/O
- Garante eficiência, segurança, isolamento, comunicação e escalonamento

10. Processos independentes x cooperativos
- Independentes: não compartilham dados, não influenciam outros processos
- Cooperativos: compartilham dados, exigem sincronização

11. Processo zumbi
- Processo terminado, mas aguardando que o pai leia seu status (wait())
- Não consome CPU ou memória, mas ocupa tabela de processos

12. Chamadas bloqueantes x não bloqueantes em IPC
- Bloqueantes: aguardam operação completar
- Não bloqueantes: retornam imediatamente, podendo continuar outras tarefas

13. Processo pesado x Thread
- Processo pesado: espaço de memória próprio, comunicação mais complexa
- Thread: compartilha memória, comunicação rápida, exige sincronização

14. Necessidade de troca de contexto
- Permite alternar entre processos, essencial para multiprogramação e utilização eficiente da CPU


Questões sobre Ferramentas de Monitoramento de Sistema


1. Comparação de Finalidade e Acesso
- Monitor de Atividade (Mac) e Gerenciador de Tarefas (Windows): ferramentas gráficas para monitoramento de desempenho do sistema e processos. Acesso via interface visual.
- top (Linux): ferramenta de linha de comando, orientada a administradores, focada em monitoramento em tempo real.
- Alinhamento: Gerenciador de Tarefas é similar ao Monitor de Atividade, top é mais técnico e textual.

2. Monitoramento de CPU
- Monitor de Atividade (Mac): abrir aba CPU, ordenar processos pelo uso de CPU (% CPU), identificar maior consumidor.
- Gerenciador de Tarefas (Windows): aba "Processos" ou "Desempenho", ordenar pelo uso de CPU, monitoramento em tempo real.
- top (Linux): executar `top`, processos listados com coluna %CPU, ordenar com tecla P se necessário.

3. Análise de Memória
- Monitor de Atividade / Gerenciador de Tarefas: mostram memória física, virtual, uso por processo, gráficos do sistema.
- top (Linux): colunas RES (memória residente), VIRT (memória virtual total), SHR (compartilhada); RES é relevante para avaliar consumo.

4. Processos e PIDs
- Importância: PID identifica unicamente cada processo, essencial para gerenciamento e encerramento.
- Exibição: Monitor de Atividade / Gerenciador de Tarefas: coluna PID; top: coluna PID.
- Encerramento por PID: Mac `kill -9 PID`; Windows `taskkill /PID <PID> /F`; Linux `kill -9 PID`.

5. Diferença na Interface
- Monitor de Atividade / Gerenciador de Tarefas: interface gráfica, menus, gráficos, visual.
- top: interface baseada em texto, comandos e atalhos.
- Conclusão: top orientado a texto, os outros visuais.

6. Monitoramento de Rede
- Monitor de Atividade / Gerenciador de Tarefas: tráfego de rede por processo, colunas de envio/recebimento.
- Linux: `nethogs` para consumo de rede por PID, `netstat -p` ou `ss -p` para detalhes de conexões.

7. Análise de Disco
- Monitor de Atividade / Gerenciador de Tarefas: leitura/escrita de disco por processo, identificar gargalos de I/O.
- Importância: evitar lentidão por saturação de I/O.
- Linux: `iotop` exibe leitura/escrita por processo, top não detalha I/O sozinho.

8. Hierarquia de Processos
- Monitor de Atividade / Gerenciador de Tarefas: mostram pai-filho de forma limitada, visualização de árvore ou detalhes.
- Linux: top não exibe hierarquia por padrão; usar `pstree` para visualizar árvore de processos.

9. Uso em Servidores vs. Desktops
- Desktop: Monitor de Atividade e Gerenciador de Tarefas ideais por GUI intuitiva.
- Servidor: top preferido, funciona em terminais sem GUI, consome poucos recursos e permite automação via scripts.



15. Comunicação via memória compartilhada
- Vantagens: alta velocidade, grande volume de dados


- Desvantagens: exige sincronização rigorosa, mais complexa de implementar

