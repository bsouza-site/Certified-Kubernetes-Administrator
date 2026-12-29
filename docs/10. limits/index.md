# Limits e LimitsRange.
## Limits.
No Kubernetes, o gerenciamento de recursos é fundamental para manter a eficiência e a justiça na alocação de recursos para os pods. Duas ferramentas principais para essa finalidade são "Limites" (Limits) e "LimitRange".  

Vamos entender o que cada um deles faz:  

* **Limites (Limits):** os limites são restrições definidas para o consumo de recursos, como CPU e memória, por contêineres em pods. Eles ajudam a evitar que um contêiner consuma recursos em excesso, o que pode impactar negativamente o desempenho do cluster e a estabilidade dos aplicativos.  
* **LimitRange (LimitRange):** o LimitRange é um objeto que permite definir limites padrão, limites mínimos e máximos para recursos, bem como limites de solicitação para contêineres em um namespace. Ele é usado para garantir que os pods não consumam recursos em excesso e para manter a previsibilidade no uso de recursos.  
<br>

**Criando o primeiro LimitRange.**  
Crie o arquivo **limitrange.yaml** com o conteúdo abaixo:  
<div align="center"><img width="214" height="387" alt="image" src="https://github.com/user-attachments/assets/501e1b96-7473-4c8d-b3f8-86ca27f29204" /></div>

* **Aplique a configuração**: `kubectl apply -f limitrange.yaml`  
* **Para ver a limitrange criada**: `kubectl get limitrange`  
* **Para ver detalhes da limitrange**: `kubectl describe limitrange`
<div align="center"><img width="820" height="117" alt="image" src="https://github.com/user-attachments/assets/6a3a6ed1-e343-488d-81e5-5ba7ec9491cb" /></div>

Para entender a configuração de LimitRange.

* **apiVersion**: versão da API que estamos utilizando para criar o LimitRange.  
* **kind**: tipo do recurso que estamos criando, no caso, um LimitRange.  
* **metadata.name**: nome da nossa LimitRange.  
* **metadata.namespace**: namespace que a nossa LimitRange será criada. Como esqueci de especificar a namespace, será criada na namespace default.  
* **spec.limits.type**: especifica que as regras serão para Container e serão aplicados individualmente a cada container criado dentro dos Pods dos namespaces.  
    * **default**: define o limite máximo de CPU e memória que um container pode consumir se a definição do Pod não especificar um limite explicito.  
    * **defaultRequest**: define a requisição inicial garantida para o container se a definição do Pod não especificar um valor de requisição.  
    * **min**: impede a criação de qualquer container que tente solicitar ou limitar recursos abaixo destes valores.  
    * **max**: impede a criação de qualquer container que tente solicitar ou limitar recursos acima destes valores.

**Efeitos práticos no cluster.**  

**1. Containers sem limites definidos**: se um desenvolvedor subir um Pod sem declarar requests ou limits, ele automaticamente receberá 128Mi e 0.25 CPU de requisição e 256Mi e 0.5 CPU de limit.  
**2. Containers fora das margens**: se um desenvolvedor tentar criar um container pedindo 1Gi de memória ou 2 CPUs (acima do max), o Kubernetes rejeitará a criação do Pod com um erro de validação. O mesmo acontece se tentar definir valores abaixo do min (como 32Mi de RAM).  

Agora, para testar a configuração do LimitRange, iremos criar um Pod que irá trabalhar dentro desses limits com o conteúdo abaixo:  
<div align="center"><img width="225" height="292" alt="image" src="https://github.com/user-attachments/assets/5fde2629-98e5-4689-8fd4-e95725b67fb3" /></div>

Após aplicar, a configuração foi criada com sucesso pois o pod foi configurado com **limits** e **requests** dentro do que foi especificado no LimitRange.  

Para entender a configuração de **limits** e **requests**:  

* **limits**: representa o limite máximo absoluto de recursos que o container pode consumir durante a execução.  
    * **memory**: o container pode usar até 128 Mebibytes de RAM. Se ultrapassar esse limite, o sistema operacional encerrará o container por falta de memória (erro conhecido como OOMKilled - Out Of Memory Killed).  
    * **cpu**: o container não poderá ultrapassar 0,25 de CPU (250 millicores / 25% de um núcleo). Se tentar usar mais, a CPU sofrerá throttling (estrangulamento/desaceleração).  

* **requests**: representa a quantidade mínima de recursos garantida para o container. O kube-scheduler usa esses valores para decidir em qual nó do cluster o Pod pode ser alocado.  
    * **memory**: o container reserva 64 Mebibytes de memória RAM exclusiva.  
    * **cpu**: o container reserva 0,1 de CPU (equivalente a 100 millicores ou 10% de um núcleo de processador).  

**Efeito**: o Pod só será agendado em um nó que tenha pelo menos 0,1 CPU e 64MiB de RAM livres.  

Como laboratório, configure o manifesto do Pod e altere o **limits** de **CPU** para **1.5** e aplique essa configuração.  
<div align="center"><img width="847" height="46" alt="image" src="https://github.com/user-attachments/assets/7f40cd84-b086-4584-874d-ee6bc30ca721" /></div>

Faça o mesmo teste, porém, alterando o **memory** de **limits** para **520Mi** (que ultrapassa o limite). Abaixo, a informação apresentada.  
<div align="center"><img width="1023" height="40" alt="image" src="https://github.com/user-attachments/assets/5735f0a2-6c83-41d5-b9e3-5fe4efc6f8bc" /></div>
<br>

## Resource Quotas.
Quando vários usuários ou equipes compartilham um cluster com um número fixo de nós, existe a preocupação de que uma equipe possa usar mais recursos do que lhe cabem.  

As quotas de recursos são uma ferramenta que os administradores podem usar para lidar com essa preocupação.  

Uma cota de recursos, definida por um objeto **ResourceQuota**, estabelece restrições que limitam o consumo agregado de recursos por namespace. Um ResourceQuota também pode limitar a quantidade de objetos que podem ser criados em um namespace com base no tipo de API, bem como a quantidade total de recursos de infraestrutura que podem ser consumidos pelos objetos de API presentes nesse namespace. Siga os passos abaixo para o laboratório da criação do ResourceQuota.  

