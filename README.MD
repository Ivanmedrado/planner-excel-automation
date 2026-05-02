\# Integração Planner com Excel via Power Automate



\## Objetivo

Eliminar o trabalho manual do time ao registrar as mesmas informações em duas plataformas (Microsoft Planner e Excel), utilizando automação com Power Automate.



\---



\## Como funciona

O projeto é composto por três fluxos principais no Power Automate:



1\. \*\*Criação de tarefas\*\*

&#x20;  - Ao criar uma tarefa no Planner, uma nova linha é automaticamente inserida em uma tabela no Excel

&#x20;  - A linha contém o título da tarefa e o status inicial de produção



2\. \*\*Monitoramento de status (buckets)\*\*

&#x20;  - Um fluxo recorrente verifica a cada 5 minutos se a tarefa foi movida entre os buckets do Planner

&#x20;  - Caso haja mudança, o status é atualizado automaticamente na planilha do Excel



3\. \*\*Conclusão de tarefas\*\*

&#x20;  - Quando uma tarefa é concluída no Planner, o status correspondente é atualizado automaticamente no Excel



\---



\## Tecnologias utilizadas

\- Microsoft Planner  

\- Microsoft Excel  

\- Power Automate  



\---



\## Resultado

Automação completa do processo de registro e atualização de tarefas, eliminando a necessidade de preenchimento manual em múltiplas plataformas e garantindo consistência dos dados.



\---



\## Diferencial

\- Eliminação de retrabalho operacional  

\- Sincronização automática entre ferramentas corporativas  

\- Monitoramento contínuo de status  

\- Aplicação prática em ambiente real de trabalho  



\---



\## Demonstração

\[Assista ao vídeo do funcionamento](https://youtu.be/wnIM8o6FuJ4)

