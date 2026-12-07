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
<br>

### Criando um CRD simples.
Para este exemplo, imagine que queremos adicionar ao Kubernetes um novo tipo de recurso chamado **MyApp**, que permitirá definir a quantidade de réplicas de uma aplicação. Crie o arquivo myapp.yaml com o conteúdo abaixo:  
<div align="center"><img width="351" height="502" alt="image" src="https://github.com/user-attachments/assets/a16c2b33-b701-4f2f-a7ff-2fbefbb4ea1f" /></div>

* **Aplique a configuração**: `kubectl apply -f myapp.yaml`  
* **Para ver os CRDs existentes**: `kubectl get crd`  

Ensinamos ao Kubernetes que agora existe um novo tipo de objeto chamado **MyApp**  

Observe que ainda não criamos nenhuma aplicação. Apenas registramos um novo tipo de recurso na API.  
<br>

## E o que é o Custom Resource?
O Custom Resource (CR) é um objeto criado no Kubernetes a partir de um tipo de recurso personalizado que foi registrado por uma CRD (Custom Resource Definition).  

Em termos simples:  

* **CRD**: define um novo tipo de objeto que o Kubernetes poderá reconhecer.  
* **Custom Resource (CR):** é uma instância desse novo tipo de objeto.  

Podemos fazer uma comparação com os recursos nativos do Kubernetes.  

Por exemplo, o Kubernetes já conhece o tipo Deployment. Quando criamos um Deployment, estamos criando uma instância desse tipo de recurso.  

Com CRDs, podemos fazer algo semelhante, mas utilizando tipos de recursos personalizados.  
<br>

### Criando um Custom Resource.
Seguindo com o processo da criação de um CRD simples, agora iriei criar um CR. Como o Kubernetes conhece o tipo **MyApp**, podemos criar uma instância desse recurso. Para isso, crie o arquivo myappcr.yaml com o conteúdo abaixo:  
<div align="center"><img width="255" height="141" alt="image" src="https://github.com/user-attachments/assets/8fbe6825-018a-44f8-8ea6-5568bdcca629" /></div>

* **Aplique essa configuração**: `kubectl apply -f myappcr.yaml`  
* **Para consultar esse recurso criado**: `kubectl get myapp`  

Neste exemplo, consegui criar e consultar o Custom Resource, mas ele não cria automaticamente três Pods ou um Deployment.  

Para isso, precisaríamos desenvolver um Custom Controller, que interpretaria o campo replicas: 3 e criaria os recursos necessários.  
<br>

## Custom Controllers.
Os Custom Controllers (Controladores Personalizados) são componentes de software que estendem o comportamento do Kubernetes, permitindo automatizar operações que não são realizadas pelos Controllers nativos do cluster.  

Em termos simples, um Custom Controller monitora determinados recursos do Kubernetes e executa ações para garantir que o estado real corresponda ao estado desejado.  

Eles são frequentemente utilizados em conjunto com CRDs (Custom Resource Definitions) e Custom Resources (CRs).  
<br>

## Operator Framework.
O Operator Framework é um conjunto de ferramentas e componentes utilizado para desenvolver, empacotar, distribuir e gerenciar Kubernetes Operators.  

Para entender sua finalidade, precisamos lembrar que um Operator é uma aplicação que utiliza CRDs (Custom Resource Definitions) e Custom Controllers para automatizar a administração de outras aplicações dentro do Kubernetes.  

O Operator Framework fornece uma estrutura para facilitar o desenvolvimento e o gerenciamento desses Operators, evitando que cada desenvolvedor precise construir toda a infraestrutura de gerenciamento do zero.  
**Operatorhub.io**  
O **[operatorHub.io](https://operatorhub.io/)** é um catálogo público de Kubernetes Operators, onde você pode pesquisar, conhecer e encontrar instruções para instalar Operators desenvolvidos pela comunidade e por diferentes organizações.  

Pense nele como uma espécie de loja de aplicativos para o Kubernetes, mas, em vez de aplicativos tradicionais, você encontra Operators que automatizam a instalação, configuração e administração de aplicações dentro do cluster.  
