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

* **Crie um namespace de exemplo**: `kubectl create ns limited`  
* **Crie a Quota com o comando**: `kubectl create quota qtest --hard pods=3,cpu=100m,memory=500Mi -n limited`  
* **Veja a Quota criada nesse namespace**: `kubectl get quota -n limited`  
* **Veja detalhes da Quota no namespace**: `kubectl describe ns limited`
<div align="center"><img width="220" height="137" alt="image" src="https://github.com/user-attachments/assets/ce2432d0-fa5f-4efe-9ce0-826169741f7a" /></div>

Para entender a configuração realizada na Quota:  

* **--hard**: a flag que define os limites rígidos (hard limits) que não podem ser ultrapassados. Os valores passados a ela são:  
    * **--pods**: o número máximo de Pods que podem existir simultaneamente neste namespace é **3**;  
    * **--cpu**: o limite total de CPU (soma dos requests ou limits dependendo da configuração, mas geralmente o consumo total máximo) para todos os pods no namespace é de **100Mi**;  
    * **--memory**: o limite total de memória para todos os pods no namespace é de **500Mi**.  
<br>

**Criando um Deployment.**  
Agora, crie um Deployment nesse namespace com o comando **`kubectl create deployment nginx --image=nginx --replicas=3 -n limited`**  

Esse comando será executado, mas os Pods não vão iniciar. Isso ocorre por que os recursos desse Deployment não foram definidos. Após criar um Deployment, é possível definir os recursos com o comando **`kubectl set resources`**  
<br>

**kubectl set resources**  
O comando **`kubectl set resources`** serve para atualizar os limites e as solicitações de recursos de computação (como CPU e memória) em objetos do Kubernetes que definem modelos de pods, como Deployments ou StatefulSets.  

* **Para esse caso, defina os recursos do Deployment com o comando**: `kubectl set resources deploy nginx --requests cpu=100m,memory=5Mi --limits cpu=200m,memory=20Mi -n limited`  

No caso desse laboratório, apenas um Pod já está usando todos os recursos de CPU disponíveis, com isso, apenas esse Pod foi implantado.  
<div align="center"><img width="233" height="140" alt="image" src="https://github.com/user-attachments/assets/ceaa6525-91ec-42ad-a8d5-dabbfbbb7d9c" /></div>

Com o comando **`kubectl get quota -n limited`**, é possível visualizar os limites de Quota disponíveis.  
<div align="center"><img width="563" height="36" alt="image" src="https://github.com/user-attachments/assets/12d70633-c35b-4975-9ed0-4ebc1ca216d1" /></div>

Você pode editar os valores de Quota, aumentando ou diminuindo os valores de Pods, CPU e memória com o comando **`kubectl edit quota -n limited`**  

Após aumentar os valores, os Pods do Deployment não escalam automaticamente, mas é possível escala-los com os comandos:  

* `kubectl rollout restart deployment nginx -n limited`  
* `kubectl scale -n limited deployment nginx --replicas=3`  
<br>

## PriorityClass.
O PriorityClass é um recurso do Kubernetes usado para definir a prioridade de agendamento (scheduling) de um Pod em relação a outros. Ele permite que o scheduler (agendador) do cluster saiba quais aplicações são mais críticas e devem ter preferência caso falte CPU ou memória nos nós (nodes). Siga os passos abaixo para iniciar um PriorityClass.  

* **Crie o PriorityClass de alta prioridade**: `kubectl create priorityclass high-priority --value=1000 --description="high priority" --preemption-policy="Never"`  
* **Crie o PriorityClass de prioridade média**: `kubectl create priorityclass mid-priority --value=125 --description="mid priority" --global-default=true`  

Para entender os parâmetros dos comandos acima:

* **--value**: define a prioridade numérica dos Pods que utilizarem essa classe;  
* **--description**: uma descrição da PriorityClass;  
* **--preemption-policy**: impede que esses Pods expulsem (preempt) Pods de prioridade menor;  
* **--global-default=true**: indica que essa PriorityClass será usada como prioridade padrão para Pods que não especificarem nenhuma priorityClassName.  

Após isso, execute um Pod. As informações de Priority irão aparecer nos campos **Priority** e **Priority Class Name**.
<div align="center"><img width="330" height="41" alt="image" src="https://github.com/user-attachments/assets/0dee9dfa-b7d5-415d-8f7f-1efc678ae60b" /></div>

Conforme informado um pouco acima, se no arquivo de manifesto do Pod não for informado um **Priority Class Name** específico, o Pod irá usar o Priority Class Name com a flag **--global-default=true**  

Para indicar um **priorityClassName**, adicione esse campo e o nome do **PriorityClass** no arquivo de manifesto do Pod, Deployment (ou outro recurso) ...  
<div align="center"><img width="326" height="171" alt="image" src="https://github.com/user-attachments/assets/f84249ca-5b6d-401a-a45f-bc89f08e4d16" /></div>

Para ver os **PriorityClass** existentes, execute **`kubectl get priorityclass`**  
<div align="center"><img width="775" height="97" alt="image" src="https://github.com/user-attachments/assets/937a29b1-4acd-43bd-8c94-02c5ebc4de86" /></div>
<br>

## Jobs.
Um Job é um controlador de objeto no Kubernetes que cria um ou mais pods para realizar uma tarefa e garante que a tarefa seja executada com êxito. Os Jobs são usados para tarefas que precisam ser executadas uma vez, como processamento em lote, tarefas de manutenção, ou qualquer trabalho que não seja contínuo.  

As principais características dos Jobs são:  

* **Execução Única**: um Job cria um ou mais pods para executar uma tarefa e, assim que a tarefa é concluída, o pod é encerrado.  
* **Conclusão bem-sucedida**: o Kubernetes monitora a execução do Job e considera o trabalho concluído com sucesso quando todos os pods do Job são bem-sucedidos.  
* **Repetição opcional**: você pode configurar um Job para ser executado apenas uma vez ou para ser executado periodicamente, embora a execução única seja mais comum.  

A seguir, irei realizar o primeiro pod para Job. Para isso, crie o arquivo **job1.yaml** com o conteúdo abaixo:  
<div align="center"><img width="287" height="270" alt="image" src="https://github.com/user-attachments/assets/e2ec8112-3669-4f9a-8825-0382f722c522" /></div>

* **Aplique a configuração**: `kubectl apply -f job1.yaml`  
* **Para ver os Jobs existentes**: `kubectl get jobs`  
* **Para deletar o Job**: `kubectl delete jobs`  
* **Ver as Jobs de todos os namespaces**: `kubectl get jobs -A`  
* **Para ver detalhes do Job**: `kubectl describe jobs`
<div align="center"><img width="471" height="41" alt="image" src="https://github.com/user-attachments/assets/8046c097-087a-4533-9660-74ce152d3361" /></div>

Para ver os logs desse job, é necessário pegar o Pod que foi criado por esse Job, após isso, execute **`kubectl logs hello-job-tb4xg`**  

Para entender as configurações criadas para o Job:  

* **apiVersion**: define a versão da API do Kubernetes usada para criar este recurso.  
* **kind**: especifica o tipo de objeto que está sendo criado, nesse caso, **Job**.  
* **metadata.name**: nome do recurso, nesse caso, **hello-job**  
* **spec**: bloco que define o comportamento esperado do Job.  
* **template**: define o modelo do Pod que o Kubernetes irá instanciar.  
    * **containers.name**: nome do container.  
    * **containers.image**: nome da imagem que será utilizada.  
    * **command**: o comando que será executado assim que o contêiner inicia. Nesse caso, ele apenas imprime "Hello, World!" no terminal (stdout) e finaliza o processo.  
* **restartPolicy**: política de reinicialização do Pod. Em um Job, os valores válidos são **OnFailure** ou **Never**.  
    * O valor **OnFailure** indica que, se o contêiner falhar (retornar um código de erro diferente de 0), o Kubernetes tentará reiniciar o contêiner dentro do mesmo Pod. Se o processo terminar com sucesso (código 0), ele finaliza sem reiniciar.
<br>

## CronJobs.
Um CronJob é um controlador de objeto no Kubernetes que cria Jobs baseados em agendamento em um cluster. Ele permite que você agende a execução de tarefas em intervalos regulares, semelhante ao agendador cron no sistema Unix.  

As principais características dos CronJobs são:  

* **Agendamento cron**: os cronJobs usam uma expressão cron para agendar quando as tarefas devem ser executadas.  
* **Execução recorrente**: os CronJobs criam Jobs de maneira recorrente com base no agendamento definido.  
* **Histórico de execução**: os Jobs criados pelos CronJobs podem ser monitorados para verificar se a execução foi bem-sucedida.  

Para iniciar a criação do primeiro Cronjob, crie o arquivo **cronjob.yaml** com o conteúdo abaixo:  
<div align="center"><img width="320" height="403" alt="image" src="https://github.com/user-attachments/assets/efb828c7-38c2-4dcb-ba38-92bf0919a54b" /></div>

* **Aplique a configuração**: `kubectl apply -f cronjob.yaml`  
* **Para ver os CronJobs existentes**: `kubectl get cronjobs`

Esse mesmo Cronjob pode ser criado com o comando **`kubectl create cronjob-1 cronjob --image=busybox --schedule='*/1 * * * *' -- /bin/sh -c date`**

Abaixo, o Cronjob criado. Para cada execução, é criado um novo Pod, e após a execução da cron, o Pod fica como **Completed**.  
<div align="center"><img width="784" height="174" alt="image" src="https://github.com/user-attachments/assets/ed85ebcf-eb18-4413-9c18-178a47b90e73" /></div>

Para ver a execução do Cronjob, execute **`kubectl logs`** em um dos Pods.  
<div align="center"><img width="412" height="38" alt="image" src="https://github.com/user-attachments/assets/8a269d64-e4e1-4f5e-98b6-988d1c5c7062" /></div>

Para entender a configuração do Cronjob:  

* **apiVersion**: define a versão da API do Kubernetes usada para criar este recurso.  
* **kind**: especifica o tipo de objeto que está sendo criado, nesse caso, **Cronjob**.  
* **metadata.name**: nome do recurso, nesse caso, **cronjob-1**  
* **spec**: bloco que define o comportamento esperado do Cronjob.  
* **jobTemplate**: o modelo que define a estrutura do Job que será gerado a cada ciclo do agendamento.  
    * **spec**: especificação do Job a ser criado.  
    * **template**: o modelo do Pod que executará a tarefa do Job.  
    * **spec**: as especificações internas do Pod.  
    * **containers**: lista dos contêineres que sobem dentro do Pod.  
    * **command**: comando enviado para o contêiner ao iniciar. A sintaxe abre a shell Linux (/bin/sh), passa a flag **-c** e executa o comando **date**, que imprime a data e a hora atuais nos logs e finaliza.  
    * **image**: imagem de contêiner leve que fornece o ambiente para execução.  
    * **name**: nome do container.  
* **restartPolicy**: política de reinicialização do Pod. Em um Job, os valores válidos são **OnFailure** ou **Never**.  
    * O valor **OnFailure** indica que, se o contêiner falhar (retornar um código de erro diferente de 0), o Kubernetes tentará reiniciar o contêiner dentro do mesmo Pod. Se o processo terminar com sucesso (código 0), ele finaliza sem reiniciar.
<br>

## Taints.
No ecossistema do Kubernetes, **Taints** (manchas ou marcas) são propriedades aplicadas aos Nodes (nós) que permitem que o nó "repila" um conjunto de Pods.  

Enquanto os Node Selectors e Affinity atraem Pods para nós específicos, os Taints funcionam de forma oposta: eles garantem que Pods indesejados não sejam agendados em máquinas que não deveriam recebê-los.  

Por padrão, o Control Plane é o único que já vem com um Taint configurado. Para ver a Taint, execute **`kubectl describe node`**  
<div align="center"><img width="577" height="22" alt="image" src="https://github.com/user-attachments/assets/db69ce39-be7b-4aa7-8595-80a371fa9d95" /></div>

O Taint acima é um dos mecanismos fundamentais de segurança e estabilidade do Kubernetes. Ele é aplicado automaticamente aos **Control Plane Nodes** (antigamente chamados de Master Nodes) para garantir que as cargas de trabalho dos usuários não interfiram nos processos vitais do cluster.  

Os Taints que podem ser aplicados nos nodes são:  

* **NoSchedule**: faz com que o Kubernetes não agende Pods nesse node a menos que eles tenham uma Toleration correspondente.  
* **PreferNoSchedule**: faz com que o Kubernetes tente não agendar, mas não é uma garantia.  
* **NoExecute**: faz com que os Pods existentes sejam removidos se não tiverem uma Toleration correspondente.  
<br>

**kubectl taint**  
O comando **`kubectl taint`** é usado no Kubernetes para adicionar ou remover taints (manchas) em nós (_nodes_).  

Essas taints controlam quais Pods podem ou não ser agendados (rodar) em um determinado nó.  

Execute os passos abaixo para realizar a configuração de taints nos nodes.  

* **Crie uma label para os nodes**: `kubectl label nodes NODE name=NODE-NAME`
* **Criando um taint**: `kubectl taint node NODE name=NODE-NAME:NoSchedule`  

Abaixo, o Taint criado para esse node:  
<div align="center"><img width="398" height="22" alt="image" src="https://github.com/user-attachments/assets/740bf969-8f8f-4ad1-bce4-3789dad7ab03" /></div>

No exemplo acima, eu adicionei a label **name=NODE-NAME**, mas foi apenas para ficar mais fácil a identificação, mas, para adicionar uma taint, pode ser qualquer informação contendo chave e valor, como **key1=value1**  

Após esse processo realizado, esse node não irá mais receber Pods. Como por padrão o Control plane também não recebe, então, apenas o outro node irá receber os Pods neste momento.  

Para retirar esse taint desse node, execute o mesmo comando da criação do taint, porém, adicione um traço (**-**) ao final do comando **`kubectl taint`**.  

Ao retirar o taint **NoExecute** ou **NoSchedule** de um node, o Kubernetes não volta os Pods para esse node automaticamente. Para distribuir novamente os Pods nos nodes existentes, execute o **`kubectl rollout`**.  
<br>

## Tolerations.
As Tolerations no Kubernetes são configurações aplicadas em Pods que permitem que eles ignorem (tolerem) Taints aplicados em Nodes. O Kubernetes usa esse mecanismo para controlar onde os Pods podem rodar.  

Os taints e as tolerations trabalham em conjunto para garantir que os pods não sejam agendados em nós inadequados. Um ou mais taints são aplicados a um nó; isso indica que o nó não deve aceitar nenhum pod que não tolere os taints.  

Como laboratório, coloque um node como **NoSchedule** novamente:  

* `kubectl taint node NODE name=NODE-NAME:NoSchedule`  

Após isso, crie o arquivo **tolerations.yaml** com o conteúdo abaixo:  
<div align="center"><img width="238" height="291" alt="image" src="https://github.com/user-attachments/assets/a6295514-8446-46d9-bc6d-bdcc6abb47e4" /></div>

* **Aplique essa configuração**: `kubectl apply -f tolerations.yaml`  

Este manifesto define a criação de um Pod no Kubernetes configurado com mecanismos de agendamento avançado, utilizando Tolerations e nodeSelector para controlar em qual nó (node) do cluster ele poderá ser alocado.

* **apiVersion**: define a versão da API do Kubernetes para criar objetos.  
* **kind**: o tipo de recurso que está sendo implantado, no caso Pod.  
* **metadata.name**: nome do Pod.  
* **spec.tolerations**: tolerâncias são usadas para permitir que um Pod seja agendado em nós que possuem Taints (restrições/repulsões). Sem essa tolerância, o Pod seria rejeitado por qualquer nó que tivesse esse Taint.  
    * **key**: especifica a chave do taint que este Pod tolera.  
    * **operator**: o operador de comparação. Significa que o valor (**value**) deve ser exatamente igual ao especificado para que a tolerância se aplique.  
    * **value**: o valor associado à chave do Taint, nesse caso, o **name** do host.  
    * **effect**: o efeito do Taint que está sendo tolerado. **NoSchedule** significa que o scheduler do Kubernetes não agendará novos Pods no nó a menos que eles tenham uma tolerância correspondente (como está).  
* **containers.image**: a imagem que será utilizada no container.  
* **containers.name**: nome do container que será criado.  
* **nodeSelector**: define uma regra obrigatória de seleção de nó baseada em rótulos (labels).  
    * **name**: o Kubernetes só tentará agendar este Pod em um nó que possua exatamente a label **name=worker1**.  

Diante desse contexto, realizei testes para entender as funcionalidades do Toleration e do nodeSelector.  

**1.** com o manifesto acima, comente as linhas de **Tolerations** e **nodeSelector**. O resultado será que o Pod será criado no Node "worker1", pois o node "worker2" está com **NoSchedule**;  

**2.** retirando o comentário do **nodeSelector** apenas, o Pod ficará **Running**, pois o nodeSelector está selecionando o node "worker1";  

**3.** comentando novamente o **nodeSelector** e retirando o comentário de **tolerations**, os Pods voltaram a ser implantados no node "worker2", pois o toleration tem a configuração que permite isso.  
