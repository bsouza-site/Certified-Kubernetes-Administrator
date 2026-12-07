# CRDs.
## O que é CRD no Kubernetes?
No Kubernetes, CRD (Custom Resource Definition) é um recurso que permite estender a API do Kubernetes, adicionando novos tipos de objetos que não existem originalmente no cluster.  

Em outras palavras, as CRDs permitem que você crie novos tipos de recursos para o Kubernetes, fazendo com que ele consiga trabalhar com aplicações e funcionalidades que vão além dos recursos nativos, como Pods, Deployments, Services e ConfigMaps.  

**Como funcionam as CRDs?**  
Por padrão, o Kubernetes possui diversos recursos nativos, como:  

* Pod
* Deployment
* StatefulSet
* DaemonSet
* Service
* ConfigMap
* Secret
* PersistentVolume
* Namespace

Entretanto, algumas ferramentas precisam adicionar funcionalidades e objetos próprios ao Kubernetes. É nesse cenário que entram as CRDs.  

Por exemplo, quando instalamos o VPA (Vertical Pod Autoscaler), ele adiciona um novo tipo de recurso chamado VerticalPodAutoscaler.  

Esse recurso não faz parte da API nativa do Kubernetes. Ele passa a existir porque uma CRD foi instalada no cluster.  

Uma observação importante: criar uma CRD não significa que o Kubernetes automaticamente executará alguma ação relacionada ao novo recurso. Para isso, normalmente precisamos de um Controller que observe os Custom Resources e execute as ações necessárias.  

## E o que é o Custom Resource?
O Custom Resource (CR) é um objeto criado no Kubernetes a partir de um tipo de recurso personalizado que foi registrado por uma CRD (Custom Resource Definition).  

Em termos simples:  

* **CRD**: define um novo tipo de objeto que o Kubernetes poderá reconhecer.  
* **Custom Resource (CR):** é uma instância desse novo tipo de objeto.  

Podemos fazer uma comparação com os recursos nativos do Kubernetes.  

Por exemplo, o Kubernetes já conhece o tipo Deployment. Quando criamos um Deployment, estamos criando uma instância desse tipo de recurso.  

Com CRDs, podemos fazer algo semelhante, mas utilizando tipos de recursos personalizados.  


