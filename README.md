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

15. Comunicação via memória compartilhada
- Vantagens: alta velocidade, grande volume de dados


- Desvantagens: exige sincronização rigorosa, mais complexa de implementar

