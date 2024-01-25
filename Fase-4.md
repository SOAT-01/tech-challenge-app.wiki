### Fase 4 - Arquitetura
A aplicação desenvolvida nas fases anteriores foi quebrada em 4 serviços independentes, de acordo com o diagrama abaixo. As setas pontilhadas entre os Pods e SVCs representam que existe uma comunição (via HTTP request) entre os serviços.
![image](https://raw.githubusercontent.com/SOAT-01/.github/main/fase-4.drawio.png)