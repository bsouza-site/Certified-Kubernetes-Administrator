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
<br>

**1. Definição de réplicas**: você pode especificar o número desejado de réplicas (pods idênticos) que o ReplicaSet deve manter em execução.  
**2.	Seletores de rótulo**: o ReplicaSet usa seletores de rótulo para identificar os pods que fazem parte de seu conjunto gerenciado. Isso permite que você aplique o ReplicaSet a um grupo específico de pods.  
**3.	Implantações e atualizações**: o ReplicaSet é frequentemente usado em conjunto com Deployments para garantir implantações e atualizações controladas. Quando você atualiza a definição do ReplicaSet, ele cria novas réplicas ou remove réplicas antigas para atender ao número desejado.  
**4.	Escalabilidade**: o ReplicaSet permite que você dimensione horizontalmente um aplicativo, aumentando ou diminuindo o número de réplicas, conforme necessário.  
**5.	Autorrecuperação**: Se algum dos pods em execução gerenciados pelo ReplicaSet falhar por qualquer motivo, o ReplicaSet automaticamente cria um novo pod para substituí-lo e manter o número desejado de réplicas.  
**6.**	Os ReplicaSet podem ser abreviados como **rs** no Kubernetes.  
<br>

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

Após o comando abaixo, foi gerado o arquivo de Deployment abaixo:  
<div align="center"><img width="300" height="419" alt="image" src="https://github.com/user-attachments/assets/e9cb2fa9-5a5a-4960-86df-6c76c394beaa" /></div>

Os campos grifados em amarelo não serão usados nesse momento e podem ser apagados.  

* **Aplique a configuração**: `kubectl apply -f deployment.yaml`  
* **Ver os Deployments existentes**: `kubectl get deploy`  

Para entender todas as configurações do Deployment:  

* **apiVersion**: indica a versão da API do Kubernetes usada para criar o recurso. A versão **apps/v1** é a API estável para criar recursos básicos.  
* **kind**: define o tipo de recurso que será criado, nesse caso, **Deployment**.  
* **metadata.labels**: rótulos do Deployment usados para organização e seleção.  
* **metadata.name**: nome do Deployment. Deve ser único dentro do namespace.  
* **spec**: especificações de como o Deployment deve se comportar.  
    * **replicas**: quantidade de réplicas dos Pods.  
* **selector.matchLabels**: este campo deve combinar exatamente com os labels dos Pods. Isso evita que o deployment gerencie pods errados.  
* **strategy**: define a estratégia de atualização (rolling update, recreate, etc.). Como está vazio, o Kubernetes usa o padrão **rolling update**, isso atualiza os pods aos poucos, sem downtime.  
* **template**: define o modelo dos Pods que o Deployment cria.  
    * **metadata**: informações relacionadas aos Pods que serão criados.  
    * **labels**: os labels que serão aplicados aos Pods. Precisam ser os mesmos do matchLabels.  
* **spec.container.image**: imagem que será usada no container.  
* **spec.container.name**: nome do container.

Ao criar um **Deployment**, consequentemente é criado um ReplicaSet e os Pods. Utilize o comando **`kubectl get deployments ; kubectl get rs ; kubectl get pods`** para ver toda a estrutura.  
<div align="center"><img width="563" height="144" alt="image" src="https://github.com/user-attachments/assets/8fd65ab0-2ab3-4d10-9d9d-ad12c584d7e0" /></div>  

Para entender melhor a saída desse comando.  

* **nginx-deployment-0**: é o Deployment;  
* **nginx-deployment-0-574ff9cf67**: é o ReplicaSet, grifado em amarelo é a hash;  
* **nginx-deployment-0-574ff9cf67-**: são os Pods, grifado em amarelo são as hashs de cada Pod.  
<br>

**Atualizações do projeto.**  
No Deployment anterior, foi utilizado a imagem do nginx **1.14.2**. Agora, esse Deployment será atualizado e existem algumas formas para fazer isso...  

**1.** Abrir o arquivo do Deployment e alterar a imagem no campo image;  
**2.** Executar o comando **`kubectl edit deployment`** e também altere a imagem no campo **image**;  
<br>

**kubectl set image**  
O comando **`kubectl set image`** é usado para alterar a imagem de container de um recurso Kubernetes, normalmente um Deployment, DaemonSet ou StatefulSet. Na prática, ele é muito usado para atualizar a versão de uma aplicação.  

* **Para atualizar uma imagem com o comando kubectl set image, execute**: `kubectl set image deployment nginx-deployment-0 nginx=nginx:1.9.1`  

Após isso, o Deployment foi atualizado com a nova imagem:  
<div align="center"><img width="990" height="40" alt="image" src="https://github.com/user-attachments/assets/afc030a9-b532-45c1-8924-cabadd48cae9" /></div>

Executando **`kubectl get rs -o wide`**, é possível visualizar que agora existem dois ReplicaSets para esse Deployment... isso indica que o outro ReplicaSet pode ser usado para fazer o rollback da aplicação (se necessário).  
<div align="center"><img width="846" height="57" alt="image" src="https://github.com/user-attachments/assets/0684d7b3-2678-4713-8fa4-c7365441eb43" /></div>
<br>

**Revision.**  
No contexto do Kubernetes (e especialmente em relação a Deployments), o revision (revisão) é o número da versão que identifica uma alteração ou estado específico na configuração do seu aplicativo. Ele funciona como um “ponto de restauração” no histórico de implantação da sua aplicação.  

**Como o Revision funciona na prática?**  
No Kubernetes, um **Deployment** não gerencia os Pods diretamente. Em vez disso, ele gerencia **ReplicaSets**, e cada ReplicaSet gerencia um grupo de Pods.  

**1. Alteração de configuração**: toda vez que você altera a especificação do Pod no seu Deployment (por exemplo, atualiza a imagem do contêiner de v1.0 para v2.0 ou muda uma variável de ambiente), o Kubernetes cria um **novo ReplicaSet**.  
**2. Incremento do revision**: o Kubernetes associa esse novo ReplicaSet a um número de revisão incremental (revision: 1, revision: 2, revision: 3, e assim por diante).  
**3. Rollout gradual**: o Deployment passa a escalar o ReplicaSet da revisão nova para cima e o ReplicaSet da revisão antiga para zero.  
<br>

**Revision History Limit.**  
O **revisionHistoryLimit** é um parâmetro do Deployment que define quantas revisões (ReplicaSets antigos) o Kubernetes deve manter no histórico para permitir rollback.  

Em outras palavras: ele controla até quantas versões anteriores do Deployment você pode voltar usando **kubectl rollout undo**. Esta configuração deve ser aplicada no campo spec da configuração do seu Deployment.  
<div align="center"><img width="230" height="28" alt="image" src="https://github.com/user-attachments/assets/2551c64c-36a4-457d-9fef-09f0cc89a3f6" /></div>  
<br>

**kubectl rollout history**  
É possível visualizar o histórico de rollout com o comando **`kubectl rollout history deployment`** e informe o deployment.  
<div align="center"><img width="283" height="81" alt="image" src="https://github.com/user-attachments/assets/19fff6b4-bf67-4118-aa23-440a3fbf03c8" /></div>

Para ver mais detalhes de um deployment, utilize o parâmetro **--revision** e informe a revisão que será utilizada.  

* **Ver uma revisão específica**: `kubectl rollout history deployment nginx-deployment --revision 3`  

Para realizar um rollback para uma versão especifica, utilize o parâmetro **--to-revision=**  

* **Voltar o rollback para uma versão específica**: `kubectl rollout undo deployment nginx-deployment --to-revision=4`  

A configuração de revisão pode ser encontrada com o comando **kubectl describe deployment** no campo **Annotations**.  
<div align="center"><img width="554" height="17" alt="image" src="https://github.com/user-attachments/assets/f80f98f0-6edb-43ac-9f7d-fefb1fecc61d" /></div>
<br>

**kubectl rollout undo**  
O **`kubectl rollout undo`** é o comando usado para desfazer (rollback) uma atualização de um recurso do Kubernetes - normalmente um Deployment (mas também funciona com DaemonSet e StatefulSet).  

Em termos simples: ele volta o recurso para uma versão anterior que estava funcionando.  

* **Para executar o rollback**: `kubectl rollout undo deployment nginx-deployment`  
* Utilize **-n** para informar o namespace, se necessário.  
<br>

**kubectl rollout pause**  
O comando **`kubectl rollout pause`** serve para pausar um rollout em andamento ou impedir que novas alterações disparem um rollout. Basicamente, você congela o Deployment.  

O que acontece na prática é:  
* O deployment entra em estado **paused**;  
* Alterações no Deployment não criam novos ReplicaSet;  
* Pods não são atualizados;  
* O estado atual continua rodando normalmente.  

Muito útil quando você quer fazer várias mudanças antes de liberar tudo de uma vez.  

* **Para pausar um deployment**: `kubectl rollout pause deployment`  
<br>

**kubectl rollout resume**  
O comando **`kubectl rollout resume`** faz exatamente o oposto: retoma o rollout pausado.  

O que acontece na prática é:  
* O Kubernetes processa todas as mudanças pendentes;  
* Cria um ReplicaSet;  
* Executa o rollout usando a estratégia configurada (**RollingUpdate** ou **Recreate**).  
<br>

**kubectl rollout restart**  
O **`kubectl rollout restart`** é o comando usado para reiniciar todos os Pods de um recurso (normalmente um Deployment) sem alterar a configuração funcional dele.  

Na prática, é um **restart controlado** via Kubernetes.  
<br>

**kubectl rollout status**  
O comando **`kubectl rollout status`** mostra o status do rollout (processo de atualização) de recursos que suportam rollout, não só Deployment.  

Após executar um **`kubectl apply`** para aplicar um novo deployment, execute **`kubectl rollout status deployment nginx-deployment`** para verificar o status do rollout atual.  

A parte mais importante é o rollout ser finalizado com **successfully rolled out**  
<div align="center"><img width="959" height="38" alt="image" src="https://github.com/user-attachments/assets/c45cf74a-220d-4074-821b-ce495c250f97" /></div>
<br>

**kubectl annotate**  
O comando **`kubectl annotate`** é um comando usado para adicionar, alterar ou remover annotations em recursos do Kubernetes.  

* **Para adicionar uma Annotation em um Pod**: `kubectl annotate pods nginx-pod description="Pod Nginx"`  

Essa Annotation pode ser vista utilizando o comando **`kubectl describe pod nginx`**  
<div align="center"><img width="374" height="19" alt="image" src="https://github.com/user-attachments/assets/acde321c-6495-4369-8d3f-d36c69551ac6" /></div>

* **Para remover uma Annotation, inclua o sinal de - na frente da Annotation**: `kubectl annotate pods nginx description-`  
* **Para alterar a mensagem do último deployment realizado**: `kubectl annotate deployment/nginx-deployment kubernetes.io/change-cause="terceiro deploy nginx:latest"  
<br>

**CHANGE-CAUSE**  
Utilizando o comando **`kubectl rollout history deployment`**, temos o campo **CHANGE-CAUSE**, onde, é possível indicar um motivo (informação) para a mudança.  

No comando abaixo, estou indicando a causa da mudança:  

* `kubectl annotate deployment/nginx-deployment-0 kubernetes.io/change-cause="nginx atualizado 1.21.1"`  

Após isso, o **`kubectl rollout history deployment`** foi atualizado:  
<div align="center"><img width="318" height="114" alt="image" src="https://github.com/user-attachments/assets/8add063c-3680-4e14-be25-e9e0357c2307" /></div>
<br>

**Criando o annotations no manifesto YAML.**  
É possível adicionar esse annotation criado anteriormente direto em um arquivo YAML. Para isso, abra o seu arquivo de deployment, e inclua as grifadas linhas abaixo:
<div align="center"><img width="385" height="402" alt="image" src="https://github.com/user-attachments/assets/546f3f23-5054-4219-9e6f-8e3254a328a8" /></div>

Agora, vou mudar o campo **annotations**, mudar a **imagem** de container e fazer um novo deploy.

Após realizar as alterações no meu Deployment, segue abaixo o histórico de revisões dos Deployments:
<div align="center"><img width="331" height="81" alt="image" src="https://github.com/user-attachments/assets/88d4806e-ae20-4cf5-ae81-f35a11a21719" /></div>
<br>

**Reverter um Deployment.**  
Para reverter um Deployment, inicie verificando em qual **revision** esse Deployment se encontra: `kubectl describe deployment nginx-deployment | grep revision`  
<div align="center"><img width="562" height="35" alt="image" src="https://github.com/user-attachments/assets/4b4e098c-7fed-40a6-96ce-15671cc9b7fe" /></div>

Sabendo que estou na revision **2**, execute o **`kubectl rollout history`** para ver as revisions existentes e para decidir para qual revisão voltar.  
<div align="center"><img width="338" height="77" alt="image" src="https://github.com/user-attachments/assets/0bbb3c63-5a16-471c-bbad-90f66cf64aca" /></div>

Para voltar da revision **2** para a **1**, execute **`kubectl rollout undo deployment nginx-deployment --to-revision=1`**  

Um ponto importante, no processo anterior, foi feito o rollback da versão **2** para a **1**, porém, após isso, essa versão **1** vira a versão **3**, ou seja, uma nova versão.  
<div align="center"><img width="345" height="78" alt="image" src="https://github.com/user-attachments/assets/07aae9e1-23da-47cf-9404-d329e1f98140" /></div>
<br>

**Usando o kubectl rollout pause.**  
O **`kubectl rollout pause`** pode ser usado para deixar um Deployment (o atual), pausado. Para execute **`kubectl rollout pause deployment nginx-deployment`**  

Agora, esse Deployment está pausado. Após isso, todas as modificações realizadas no Deployment não serão aplicadas imediatamente nos Pods.  

Atualize esse Deployment novamente com o comando **`kubectl set image deployment nginx-deployment nginx=nginx:1.21.1`**  

Nesse momento, executando **`kubectl get deployment -o wide`**, o Deployment já foi atualizado para a versão 1.21.1
<div align="center"><img width="1005" height="39" alt="image" src="https://github.com/user-attachments/assets/74f6cba1-0b92-4427-b17a-55d116db1acd" /></div>

Porém, o **ReplicaSet** ainda se encontra na versão de imagem anterior, pois a atualização da imagem ainda não foi aplicada efetivamente.  
<div align="center"><img width="678" height="62" alt="image" src="https://github.com/user-attachments/assets/47f16f18-c8c9-47be-a016-92ce1b3bdb4f" /></div>

Para o ReplicaSet aplicar a atualização efetivamente, execute o comando **`kubectl rollout resume deployment nginx-deployment`**  

Após isso, o ReplicaSet foi atualizado com a versão atual da imagem **1.21.1**  
<div align="center"><img width="788" height="90" alt="image" src="https://github.com/user-attachments/assets/9fcf8d12-d4fd-4e82-93ef-9ec3319500df" /></div>

### Dimensionamento de aplicativos.
No Kubernetes, dimensionamento de aplicativos (_auto scaling_) é o processo de aumentar ou diminuir a quantidade de recursos disponíveis para uma aplicação, conforme a demanda.  

**kubectl autoscale**  
O comando **`kubectl autoscale`** é usado para criar um Horizontal Pod Autoscaler (HPA) para um recurso, normalmente um Deployment.  

Uma forma padrão de dimensionar um recurso no Kubernetes, no caso, um Deployment, é utilizando o comando **`kubectl autoscale`**  

Neste comando, estou fazendo o dimensionamento do Deployment **mondeploy** para no mínimo 5 réplicas e máximo de 10 réplicas  

* `kubectl autoscale deployment mondeploy --min=5 --max=10`  
<br>

### HPA.
Aproveito que foi utilizado o comando **`kubectl autoscale`** para entrar no assunto HPA.  

O HPA (Horizontal Pod Autoscaler) no Kubernetes é um recurso que aumenta ou diminui automaticamente a quantidade de Pods de uma aplicação, com base em métricas de uso.  

Com o HPA, podemos ajustar automaticamente o número de réplicas de um conjunto de pods, assegurando que nosso aplicativo tenha sempre os recursos necessários para performar eficientemente, sem desperdiçar recursos. O HPA é como um maestro que, com a batuta das métricas, rege a orquestra de pods, assegurando que a harmonia seja mantida mesmo quando a sinfonia do tráfego de rede atinge seu crescendo.  
<div align="center"><img width="675" height="26" alt="image" src="https://github.com/user-attachments/assets/6c6b141a-9d86-4822-9186-a623c20e54e6" /></div>

No exemplo acima, eu já tenho o HPA criado com o comando **`kubectl autoscale`**  
Para entender a saída desse comando:  

* **NAME**: nome da regra do Autoscaler;  
* **REFERENCE**: recurso do Kubernetes que o HPA está monitorando e escalando;  
* **TARGETS**: **ponto crítico**: o alvo desejado é manter a CPU em 80%, mas o uso atual está <unknown> (desconhecido);  
* **MINPODS**: quantidade mínima de Pods que o HPA pode manter rodando;  
* **MAXPODS**: máximo de Pods que o HPA pode criar em momentos de pico;  
* **REPLICAS**: número de Pods ativos no momento (atualmente no limite mínimo);  

**Por que o valor está unknown?**  
O status <unknown> na CPU acontece por dois motivos principais:  

* **Falta do metrics server no cluster**: isso pode acontecer se o Kubernetes não possuir o componente metrics server instalado ou funcionando para coletar o uso de recursos dos Pods (mas no meu caso, já está funcionando);  
* **Falta de resources.requests.cpu no Deployment**: o container do Deployment **mondeploy** não possui a propriedade **resources.requests.cpu** configurada em seu manifesto YAML. O HPA precisa dessa referência para calcular a porcentagem de uso.  

**Neste ponto, remova o HPA já existente**: `kubectl delete hpa mondeploy`  

Agora, crie o HPA para o Deployment **mondeploy** para trabalhar com a porcentagem de CPU de 80%  

* `kubectl autoscale deployment mondeploy --min=5 --max=10 --cpu=80%`  
<br>

### Utilizando configurações avançadas para o ScaleUp e ScaleDown usando HPA.
Agora, irei realizar configurações avançadas para o ScaleUp do HPA. Para isso, execute **`kubectl edit hpa mondeploy`** para acessar a configuração do HPA, e dentro de **spec**, inclua as linhas abaixo:  
<div align="center"><img width="381" height="84" alt="image" src="https://github.com/user-attachments/assets/6725bc65-d650-4e15-b03b-478c72573850" /></div>  

A configuração realizada acima controla como o número de Pods diminui e o campo **stabilizationWindowSeconds** indica que a janela de estabilização será de **30 segundos**. Neste caso, é o tempo que o HPA espera para começar a reduzir Pods.  

### VPA.
O VPA (Vertical Pod Autoscaler) é um componente do Kubernetes responsável por ajustar automaticamente a quantidade de CPU e memória (requests e limits) dos containers de um Pod, de acordo com o consumo observado.  

Enquanto o HPA aumenta ou diminui a quantidade de Pods, o VPA ajusta os recursos computacionais de cada Pod.  

O VPA (Vertical Pod Autoscaler) não vem instalado por padrão no Kubernetes. Ele precisa ser instalado separadamente no cluster.  

Diferentemente do HPA, que já faz parte dos componentes nativos do Kubernetes, o VPA é um projeto adicional mantido pela comunidade Kubernetes.  

**Instalação.**  
Para realizar a instalação do VPA em um cluster Kubernetes, execute os comandos abaixo:  

* **Clone o repositório**: `git clone https://github.com/kubernetes/autoscaler.git`  
* **Acesse o diretório**: `cd autoscaler/vertical-pod-autoscaler`  
* **Execute o script de instalação**: `./hack/vpa-up.sh`

Verifique os Pods do VPA e aguarde os Pods ficarem Running:  
<div align="center"><img width="678" height="50" alt="image" src="https://github.com/user-attachments/assets/0449664f-b913-4b2d-8914-643b1d9caa13" /></div>

Lembrando que essa instalação foi realizada em dezembro de 2026... se não funcionar, verifique a documentação do autoscaler em **[https://github.com/kubernetes/autoscaler](https://github.com/kubernetes/autoscaler)**  

Verifique a saúde de todos os componentes com os comandos:

* `kubectl get crd | grep verticalpodautoscaler`  
* `kubectl get deployments -A | grep vpa`  
* `kubectl get pods -A | grep vpa`  
<br>

**Componentes do VPA.**  
Abaixo, devemos entender a funcionalidade de cada componente do VPA.  

* **VPA Admission Controller**: é o responsável por aplicar as recomendações de CPU e memória nos Pods durante sua criação, ajustando os recursos conforme as recomendações do VPA.  
* **VPA Updater**: monitora os Pods existentes e identifica aqueles que precisam ser atualizados. Quando necessário, remove os Pods para que sejam recriados com os novos recursos recomendados.  
* **VPA Recommender**: analisa o histórico de utilização de CPU e memória dos containers e calcula recomendações de recursos adequadas para cada Pod.  
<br>

**Laboratório de Vertical Pod Autoscaler.**  
O objetivo deste laboratório é criar um Deployment, configurar o VPA para monitorar o consumo de CPU e memória e visualizar as recomendações de recursos.

**1. Inicie criando o Deployment com o conteúdo abaixo:**  
<div align="center"><img width="288" height="487" alt="image" src="https://github.com/user-attachments/assets/bc3e5d9b-0102-4dde-aa58-81152f7544d5" /></div>

* **Aplique essa configuração**: `kubectl apply -f deployment.yaml`

**2. Inicie a configuração do VPA com o conteúdo abaixo:**  
<div align="center"><img width="307" height="207" alt="image" src="https://github.com/user-attachments/assets/28caf786-9fcc-48ef-9049-64b0c874408b" /></div>

* **Aplique essa configuração**: `kubectl apply -f vpa.yaml`  

Verifique se o VPA foi implantado com o comando **`kubectl get vpa`**  
<div align="center"><img width="439" height="40" alt="image" src="https://github.com/user-attachments/assets/b3a82fc9-d286-44ec-9eb5-e4ad1e7c2a50" /></div>

Para entender a configuração do VPA criado:  

* **apiVersion**: define a versão da API do VPA;  
* **kind**: define o tipo de recurso, como VerticalPodAutoscaler;  
* **metadata.name**: nome do VPA;  
* **spec**: especificações da configuração do VPA;  
    * **targetRef**: define qual aplicação será monitorada;  
    * **apiVersion**: define a versão da API do recurso monitorado;  
    * **kind**: define o tipo de recurso monitorado;  
    * **name**: define o nome do recurso monitorado;  
* **updatePolicy**: define como as recomendações serão aplicadas;  
* **updateMode**: define o modo de atualização dos Pods.  

Em relação ao **updateMode**, atualmente, o VPA possui cinco valores principais para updateMode na documentação oficial do Kubernetes Autoscaler. Cada um determina como as recomendações de CPU e memória serão aplicadas aos Pods.  

* **Off**: apenas calcula recomendações, sem alterar os Pods;  
* **Initial**: aplica recomendações somente na criação do Pod;  
* **Recreate**: atualiza os recursos recriando os Pods;  
* **InPlaceOrRecreate**: tenta atualizar os recursos sem recriar o Pod. Se não conseguir, recria;  
* **InPlace**: atualiza os recursos sem recriar ou remover o Pod. Se não conseguir, aguarda e tenta novamente.  

Para consultar as recomendações, execute **`kubectl describe vpa nginx-vpa`**  
