# Limits e LimitsRange.
## Limits.
No Kubernetes, o gerenciamento de recursos é fundamental para manter a eficiência e a justiça na alocação de recursos para os pods. Duas ferramentas principais para essa finalidade são "Limites" (Limits) e "LimitRange".  

Vamos entender o que cada um deles faz:  

* **Limites (Limits):** os limites são restrições definidas para o consumo de recursos, como CPU e memória, por contêineres em pods. Eles ajudam a evitar que um contêiner consuma recursos em excesso, o que pode impactar negativamente o desempenho do cluster e a estabilidade dos aplicativos.  
* **LimitRange (LimitRange):** o LimitRange é um objeto que permite definir limites padrão, limites mínimos e máximos para recursos, bem como limites de solicitação para contêineres em um namespace. Ele é usado para garantir que os pods não consumam recursos em excesso e para manter a previsibilidade no uso de recursos.  
<br>

**Criando o primeiro LimitRange.**  
Crie o arquivo **limitrange.yaml** com o conteúdo abaixo:  
