# ReplicaSet e Deployment
## ReplicaSet
O objetivo de um ReplicaSet é manter um conjunto estável de Pods de réplica em execução a qualquer momento. Como tal, ele é frequentemente usado para garantir a disponibilidade de um número específico de Pods idênticos.  

Sempre que você cria um Deployment, o Kubernetes cria automaticamente um ReplicaSet para ele, isso é comportamento padrão do Kubernetes. Após isso, é o ReplicaSet que cria os Pods que estão dentro do Deployment.  

Outro ponto importante, quando estamos fazendo a atualização de uma versão de um Pod com o Deployment, o Deployment cria um novo ReplicaSet para fazer o gerenciamento das réplicas dos Pods e quando a atualização termina, o Deployment remove as réplicas do ReplicaSet antigo e deixa apenas as réplicas do ReplicaSet novo.  

Mas ele não remove o ReplicaSet antigo, ele o deixa lá, pois ele pode ser usado para fazer um Rollback da versão do Pod caso algo dê errado. Sim, quando precisamos fazer o Rollback de uma atualização em nossos Pods, o Deployment somente muda o ReplicaSet que está sendo usado para fazer o gerenciamento das réplicas dos Pods, passando a utilizar o ReplicaSet antigo.  

**Quando usar um ReplicaSet?**  
Um ReplicaSet garante que um número específico de réplicas de pods esteja em execução a qualquer momento. No entanto, um Deployment é um conceito de nível superior que gerencia ReplicaSets e fornece atualizações declarativas para Pods, além de muitos outros recursos úteis. Portanto, o Kubernetes recomenda o uso de Deployments em vez de ReplicaSets diretamente, a menos que você precise de orquestração de atualizações personalizada ou não precise de atualizações.  

Isso significa que você pode nunca precisar manipular objetos ReplicaSet: use um Deployment em vez disso e defina sua aplicação na seção de especificação.  

Aqui estão algumas características e funcionalidades-chave de um ReplicaSet:  

**1. Definição de réplicas**: você pode especificar o número desejado de réplicas (pods idênticos) que o ReplicaSet deve manter em execução.  
**2.	Seletores de rótulo**: o ReplicaSet usa seletores de rótulo para identificar os pods que fazem parte de seu conjunto gerenciado. Isso permite que você aplique o ReplicaSet a um grupo específico de pods.  
**3.	Implantações e atualizações**: o ReplicaSet é frequentemente usado em conjunto com Deployments para garantir implantações e atualizações controladas. Quando você atualiza a definição do ReplicaSet, ele cria novas réplicas ou remove réplicas antigas para atender ao número desejado.  
**4.	Escalabilidade**: o ReplicaSet permite que você dimensione horizontalmente um aplicativo, aumentando ou diminuindo o número de réplicas, conforme necessário.  
**5.	Autorrecuperação**: Se algum dos pods em execução gerenciados pelo ReplicaSet falhar por qualquer motivo, o ReplicaSet automaticamente cria um novo pod para substituí-lo e manter o número desejado de réplicas.  
**6.**	Os ReplicaSet podem ser abreviados como **rs** no Kubernetes.  

**Criando o meu primeiro ReplicaSet.**  
Crie o arquivo **rs.yaml** com o conteúdo abaixo:  
<div align="center"><img width="263" height="328" alt="image" src="https://github.com/user-attachments/assets/66fe32f9-a471-4891-8689-c74b8bd35690" /></div>

* **Aplique a configuração**: `kubectl apply -f rs.yaml`  
* **Para ver os ReplicaSet existentes**: `kubectl get rs`  
* **Para deletar um ReplicaSet**: `kubectl delete rs`  
* **Ver mais detalhes do ReplicaSet**: `kubectl get rs -o wide`  
<div align="center"><img width="823" height="44" alt="image" src="https://github.com/user-attachments/assets/962f2534-b26f-454e-8c88-5cf873e0001f" /></div>

Para entender as configurações desse ReplicaSet:

* **apiVersion**: define a versão da API do Kubernetes usada para criar o recurso.  
* **kind**: o recurso será um ReplicaSet.  
* **metadata.name**: nome do ReplicaSet.  
* **spec.replicas**: define a quantidade desejada de Pods.  
* **spec.selector.matchLabels**: o ReplicaSet irá gerenciar os Pods que contém as labels **app: my-app**  
* **template.metadata.labels**: é o modelo de template que será usado para criar os Pods. Esse metadados deve corresponder ao selector.  
* **spec.containers.name**: especificação do nome do container.  
* **spec.container.image**: imagem que será usada no container.  

Abaixo, os Pods criados por esse ReplicaSet. Se qualquer um desses Pods forem apagados, o ReplicaSet cria outro automaticamente para manter **3** réplicas.
<div align="center"><img width="540" height="78" alt="image" src="https://github.com/user-attachments/assets/7571cec9-a64c-4456-a8ba-d795c65e31b5" /></div>
<br>

**kubectl scale**  
O **`kubectl scale`** é o comando usado para alterar manualmente a quantidade de réplicas de um recurso no Kubernetes - ou seja, aumentar ou reduzir o número de Pods que estão rodando.  

* **Modificar o número de réplicas**: `kubectl scale rs my-replicaset --replicas=10`  

No comando anterior, o **`kubectl scale`** foi usado para um ReplicaSet, mas ele também pode ser usado com:  

* Deployment;  
* ReplicaSet;  
* StatefulSet.  

## Deployment.
O **Deployment** no Kubernetes é um recurso que define o estado desejado de uma aplicação em execução. Ele permite que você descreva, atualize e gerencie aplicações de forma declarativa. Ao utilizar Deployments, você não precisa se preocupar com os detalhes da implementação, pois o Kubernetes cuidará automaticamente do processo de implantação e atualização.  

Um Deployment permite que você:  

* Defina quantas réplicas da aplicação deve existir;  
* Garanta alta disponibilidade;  
* Realize atualizações sem downtime (rolling update);  
* Faça rollback para versões anteriores;  
* Mantenha os pods sempre no estado desejado.  

Em resumo: você descreve o **estado desejado**, e o Kubernetes garante que ele seja mantido.  

* **É possível criar um Deployment via linha de comando, para isso, execute**: `kubectl create deployment nginx-deployment-0 --image=nginx:1.14.2 --replicas=3`  

Com o comando anterior, podemos usar o **`--dry-run=client -o yaml`** para gerar o primeiro arquivo de manifesto de Deployment.  

* `kubectl create deployment nginx-deployment-0 --image=nginx:1.14.2 --replicas=3 --dry-run=client -o yaml > deployment.yaml`  
