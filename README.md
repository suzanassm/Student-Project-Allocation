## Aluno
Nome: Suzana Souza Miranda 
Matrícula: 231037020


### Descrição do Algoritmo 
O problema de alocação de alunos a projetos foi modelado como um problema de Emparelhamento Estável com Cotas (Capacidades), utilizando uma variação do algoritmo de Gale-Shapley (GS) conhecida como Student-Project Allocation (SPA), na sua forma Aluno-Proponente.

#### Lógica Implementada (Variação GS Aluno-Proponente)
1.  **Proponentes:** Os alunos propõem aos projetos nas suas ordens de preferência.
2.  **Qualificação:** Um projeto só considera uma proposta de um aluno se a nota for maior ou igual ao requisito mínimo de nota. Propostas de alunos não qualificados são rejeitadas instantaneamente.
3.  **Preferência do Projeto:** A lista de preferência de cada projeto sobre os alunos é determinada em ordem decrescente de Nota do Aluno e, em caso de empate, melhor posição de escolha do aluno pelo projeto.
4.  **Capacidade e Estabilidade:** Os projetos aceitam propostas até a sua capacidade máxima. Se uma nova proposta mais preferida chega quando o projeto está cheio, o projeto rejeita o aluno menos preferido atualmente emparelhado e aceita o novo aluno. O aluno rejeitado volta a ser livre para propor ao seu próximo projeto.
5.  **Terminação:** O processo continua até que todos os alunos estejam emparelhados ou tenham esgotado todas as suas propostas de projetos qualificados. O emparelhamento final é estável no sentido de que não há par aluno-projeto que prefira trocar o seu parceiro atual pelo outro.

O objetivo de máximo de projetos realizados é atendido indiretamente, pois todos os projetos capazes de preencher pelo menos uma vaga com um aluno qualificado e proponente terão a chance de fazê-lo.

