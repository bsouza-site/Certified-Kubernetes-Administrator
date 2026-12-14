# Services.
## ClusterIP.
Um serviço ClusterIP é um tipo de serviço no Kubernetes que fornece conectividade interna dentro do cluster. Ele atribui um endereço IP virtual exclusivo ao serviço, permitindo que os pods dentro do cluster acessem o serviço usando esse endereço IP. No entanto, o serviço não é acessível a partir de fora do cluster por padrão.  

**Quando usar um serviço ClusterIP?**  
Os serviços ClusterIP são frequentemente usados para expor aplicativos internos dentro do cluster. Alguns cenários comuns incluem:  

**1.  Comunicação interna**: Quando os pods em um namespace precisam se comunicar com um serviço em outro namespace.  
**2.	Balanceamento de carga interno**: Ao distribuir o tráfego entre vários pods de backend para uma carga de trabalho interna.  
**3.	Aplicativos internos**: quando você deseja fornecer acesso a aplicativos internos, como bancos de dados ou serviços de mensagens, apenas para pods dentro do cluster.  
<br>

**Como configurar um serviço ClusterIP?**  
A configuração de um serviço ClusterIP envolve os seguintes passos:  

**1.	Criar Pods**: você precisa ter um ou mais pods em execução no cluster que deseja acessar por meio do serviço.  
**2.	Definir um serviço**: crie um recurso de serviço com um tipo definido como ClusterIP. Isso designa o serviço como um serviço ClusterIP.  
**3.	Selecionar Pods**: No recurso do serviço, especifique um seletor que corresponda aos pods que deseja expor por meio do serviço.  
**4.	Definir portas**: configure as portas que o serviço deve usar para redirecionar o tráfego para os pods. Você pode mapear as portas do serviço para as portas de destino nos pods.  
**5.	Acessar o serviço**: os pods dentro do cluster podem acessar o serviço usando o endereço IP virtual do ClusterIP e a porta configurada.  
<br>

**Limitações dos serviços ClusterIP.**  
É importante lembrar que os serviços ClusterIP são acessíveis apenas internamente no cluster. Se você precisar tornar um serviço acessível de fora do cluster, considere a utilização de outros tipos de serviços, como NodePort ou LoadBalancer, que fornecem acessibilidade externa.  

Os serviços ClusterIP são uma ferramenta valiosa para conectar internamente os componentes do seu aplicativo e garantir uma comunicação eficaz entre os pods no Kubernetes.  
<br>

**Criando o primeiro service ClusterIP.**  
Inicie criando o arquivo **svc-deployment.yaml** com o conteúdo abaixo para criar um Deployment.
<div align="center"><img width="346" height="341" alt="image" src="https://github.com/user-attachments/assets/4591df47-d0ca-4037-9e8b-c159545f5c5e" /></div>

* **Aplique essa configuração**: `kubectl apply -f svc-deployment.yaml`  

No arquivo anterior, a linha **deployment: my-svc-deployment** é o rótulo para identificar o Deployment.  

Identifique essa label com o comando **`kubectl get pods --show-labels`**  
<div align="center"><img width="853" height="51" alt="image" src="https://github.com/user-attachments/assets/2ef14fdc-f05d-4c62-9f2e-3489e5976d29" /></div>
<br>

**Criação do Service.**  
Crie o arquivo **clusterIP.yaml** com o conteúdo abaixo:  
<div align="center"><img width="307" height="232" alt="image" src="https://github.com/user-attachments/assets/dffc6d84-b68f-4f85-84d3-9e56541e1451" /></div>

* **Aplique a configuração**: `kubectl apply -f clusterIP.yaml`  
* **Para ver os serviços criados**: `kubectl get svc -A`  
* **Para ver uma descrição do Service**: `kubectl describe svc my-app-service`  
* **Esse mesmo Service pode ser gerado com o comando**: `kubectl expose deployment svc-deployment --name=my-app-service --selector=deployment=my-svc-deployment --port=80 --protocol=TCP --type=ClusterIP`  

Para entender a configuração criada:

* **apiVersion**: define a versão da API do Kubernetes usada para criar este recurso.  
* **kind**: especifica o tipo de recurso que está sendo criado, neste caso, um **Service**  
* **metadata.name**: nome desse Service.  
* **spec.selector**: define o mecanismo de busca de pods. O Kubernetes vai direcionar o tráfego deste serviço para todos os pods que possuírem a label **deployment: my-svc-deployment** em seus metadados.  
* **ports**:  
    * **protocol**: o protocolo de transporte utilizado para a comunicação (TCP).  
    * **port**: a porta em que o Service escuta internamente. Outras aplicações dentro do cluster vão enviar requisições para **my-app-service:80.**  
    * **targetPort**: a porta do container/Pod para onde o serviço vai redirecionar o tráfego recebido na porta 80.  
* **type**: define o tipo do serviço. **ClusterIP** é o tipo padrão e expõe o serviço apenas internamente no cluster em um IP privado virtual. Ele não fica visível/acessível para a internet externa sem o uso de um Ingress ou Port-Forward.

**Execute um teste rápido de comunicação para esse Service**: `kubectl run teste-curl --rm -it --image=curlimages/curl -- http://my-app-service:80`  

## NodePort.

## LoadBalancer.

## ExternalName.

## CNI.
<br>

## Ingress Controller.
Um Ingress Controller é um componente do Kubernetes que gerencia o tráfego de entrada para os serviços em seu cluster. Ele permite configurar regras de roteamento, balanceamento de carga e terminação SSL para serviços baseados em caminhos de URL e nomes de host.  

Benefícios de usar um Ingress Controller:  

* **Balanceamento de carga**: distribui o tráfego entre vários pods de um serviço;  
* **Roteamento avançado**: Permite rotear solicitações com base em caminhos de URL e cabeçalhos HTTP;  
* **Terminação SSL**: oferece suporte a SSL para comunicações seguras;  
* **Autenticação e segurança**: possibilita autenticar usuários e proteger contra ataques.  

Ingress Controllers desempenham um papel fundamental no gerenciamento do tráfego de entrada em seu cluster Kubernetes. Além de expor serviços para fora do cluster, eles oferecem recursos avançados de balanceamento de carga, roteamento de tráfego, terminação SSL, autenticação e segurança.  

A configuração de um Ingress Controller geralmente envolve os seguintes passos:  

**1.	Implantação do Ingress Controller**: instale o Ingress Controller no seu cluster, seja por meio de Helm, YAML manifest, ou outra ferramenta de implantação.  
**2.	Definição de regras de Ingress**: crie objetos Ingress para definir regras de roteamento, como caminhos de URL e nomes de host que direcionam solicitações para serviços específicos.  
**3.	Provisionamento de certificados TLS/SSL (opcional)**: se desejar comunicações seguras, configure os certificados TLS/SSL para o Ingress Controller.  
<br>

### Ingress Nginx Controller.
O Ingress NGINX Controller é um controlador de tráfego para Kubernetes que utiliza o proxy NGINX como balanceador de carga e roteador para gerenciar o tráfego HTTP e HTTPS vindo de fora do cluster para os Pods internos.  

Em termos simples, ele funciona como a porta de entrada (gateway) da sua aplicação no Kubernetes.  

O controlador Ingress NGINX é construído em torno do recurso Ingress do Kubernetes, usando um ConfigMap para armazenar a configuração do controlador.  

O projeto open source Ingress NGINX Controller mantido pela comunidade do Kubernetes (kubernetes/ingress-nginx) foi formalmente descontinuado e aposentado em março de 2026.  

**Para onde migrar?**  
Existem duas abordagens recomendadas pela comunidade:  

**1.	Migração para o Kubernetes Gateway API (Recomendado a longo prazo)**:  
A **Gateway API** é a evolução oficial da API de redes do Kubernetes. Ela substitui o modelo antigo de Ingress por uma estrutura orientada a papeis (infraestrutura vs. aplicação) e com suporte nativo a recursos avançados. Implementações populares incluem:  

* Envoy Gateway;  
* Istio Ingress / Gateway;  
* Traefik v3;  
* Cilium Service Mesh;  

**2.	Migração para outros Ingress Controllers mantidos**:
Se você precisa de uma transição rápida mantendo a especificação Ingress:  

* **NGINX Ingress Controller (da F5/NGINX Inc.)**: a versão open source mantida diretamente pela empresa NGINX/F5 (projeto nginxinc/kubernetes-ingress, diferente do mantido pela comunidade do Kubernetes) continua ativa;  
* **Traefik Proxy**;  
* **Kong Ingress Controller**;  
* **Controllers nativos de Nuvem**: ex: AWS Load Balancer Controller ou GKE Ingress.  

Verifique a documentação em **[Ingress NGINX Controller](https://kubernetes.github.io/ingress-nginx/)**  
<br>

### Instalação.
Veja a documentação da instalação do Ingress NGINX Controller em bare metal (VMs). Para iniciar a instalação, execute os passos abaixo:  

* **Instale o Ingress**: `kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.15.1/deploy/static/provider/baremetal/deploy.yaml`  
* **Verifique se os recursos foram criados**: `kubectl get all -n ingress-nginx`  
<br>

### IngressClass.
O IngressClass é um recurso nativo do Kubernetes (introduzido no grupo de API networking.k8s.io/v1) que atua como uma ponte entre os recursos de Ingress (as regras de roteamento HTTP/HTTPS) e os Ingress Controllers (as implementações reais, como NGINX, Traefik, HAProxy ou AWS ALB).  

Ele resolve o problema de ter múltiplos controladores de entrada rodando no mesmo cluster, permitindo especificar exatamente qual controlador deve processar cada regra de tráfego.  

* **Para ver os Ingress Classes criados**: `kubectl get ingressclasses`
<br>

### Ingress.
No ecossistema do Kubernetes, o recurso de Ingress desempenha um papel crucial no roteamento e gerenciamento do tráfego de entrada para serviços dentro do cluster.  

O Ingress é um recurso do Kubernetes que permite controlar o acesso de entrada a serviços em seu cluster. Ele atua como um controlador que permite definir regras de roteamento e redirecionamento para o tráfego HTTP e HTTPS. Com o Ingress, você pode rotear solicitações com base em caminhos de URL, nomes de host e até mesmo gerenciar terminação SSL.  

**Benefícios de usar o Ingress.**  
O uso do Ingress traz vários benefícios:

* **Roteamento avançado**: permite rotear solicitações para serviços específicos com base em caminhos de URL ou nomes de host.  
* **Terminação SSL/TLS**: suporta comunicações seguras, permitindo a terminação SSL no próprio Ingress.  
* **Balanceamento de carga**: distribui o tráfego entre múltiplos pods de um serviço, proporcionando alta disponibilidade.  
* **Gerenciamento de domínios**: permite hospedar vários domínios em único IP.  

A configuração de um recurso Ingress no Kubernetes envolve vários passos:  

**1. Definir um recurso Ingress**: crie um objeto Ingress que especifica as regras de roteamento para o tráfego de entrada.  
**2. Especificar regras de roteamento**: dentro do objeto Ingress, especifique as regras que definem como as solicitações devem ser roteadas para os serviços.  
**3. Provisionar certificados TLS (opcional)**: se você deseja comunicações seguras, forneça certificados TLS/SSL e configure a terminação SSL.  
**4. Implantar um Ingress Controller**: é necessário ter um Ingress Controller em execução no cluster para que as regras de Ingress sejam aplicadas. Diferentes tipos de Ingress Controllers estão disponíveis, como NGINX, Traefik, HAProxy Ingress, entre outros.  

Para entender a ligação entre Ingress, IngressClass e Ingress Controller.

**1. Ingress Controller**: é o software que realmente faz o trabalho. Ele fica executando como Pods dentro do cluster e atua como um proxy reverso.  
**2. Ingress**: o Ingress é apenas uma configuração. Ele diz ao Controller: "_Quando alguém acessar este domínio ou caminho, envie para este Service._"  
**3. IngressClass**: a IngressClass responde à pergunta: "_Quem deve cuidar deste Ingress?_"  
<br>

### Criando um projeto com Ingress.
Crie o arquivo **ingress.yaml** com o conteúdo abaixo:  
<div align="center"><img width="430" height="555" alt="image" src="https://github.com/user-attachments/assets/d3c5835f-33ad-43d1-9305-a9df897cb70c" /></div>

* **Aplique a configuração**: `kubectl apply -f ingress.yaml` 
* **Para ver os Ingress existentes**: `kubectl get ingress -o wide`  
<div align="center"><img width="806" height="42" alt="image" src="https://github.com/user-attachments/assets/90455596-46fa-47e1-a41d-3c3c0585c234" /></div>

Para entender essa configuração:  

* **apiVersion**: define a versão da API do Kubernetes usada para criar este recurso (a versão estável para Ingress);  
* **kind**: especifica que o objeto que está sendo criado é um recurso do tipo Ingress, responsável por gerenciar o acesso externo aos serviços HTTP/HTTPS dentro do cluster;  
* **metadata.name**: nome único que identifica este recurso Ingress.  
* **metadata.annotations**: anotação legada que indica que o controlador de Ingress a ser utilizado é o NGINX;  
* **spec.rules**: define como o tráfego que chega ao Ingress deve ser roteado com base no nome de domínio (Host-based routing):  
   * **host**: captura todas as requisições direcionadas ao domínio myapp1.example.com  
   * **http.paths**: aplica a regra a partir da raiz da URL;  
   * **pathType**: significa que qualquer caminho que comece com / (ou seja, todas as URLs sob este domínio) corresponderá a esta regra;  
   * **backends.service**: redireciona o tráfego para o serviço do Kubernetes chamado **nodeport-service-1**.
   * **port.number**: envia as requisições para a porta 80 desse serviço.  

* **ingressClassName**: especificação moderna (introduzida na API networking.k8s.io/v1) para indicar qual Ingress Controller implementará estas regras no cluster (neste caso, o NGINX).  

Agora, caso esteja utilizando um cluster Kubernetes local, é necessário colocar esses endereços **myapp1.example.com** e **myapp2.example.com** no /etc/hosts do meu Control plane.  
<div align="center"><img width="375" height="65" alt="image" src="https://github.com/user-attachments/assets/a474efbf-17cc-4e20-82fc-f70f1e0d6040" /></div>

**Obs:** caso queira acessar a aplicação da sua máquina local, colocar esses endereços nos hosts da sua máquina local também.  

**Configurar os Services.**  
Como pode ser visto na configuração acima, os Services **nodeport-service-1** e **2** estão declarados no ingress, mas ainda não foram criados.  
<br>

**Criando o Deployment.**  
Para realizar a implantação de uma página web, siga os passos abaixo.  

** 1.** Crie um Deployment de webserver **svc-web.yaml** com o conteúdo abaixo:  
<div align="center"><img width="324" height="325" alt="image" src="https://github.com/user-attachments/assets/11303333-9a51-4966-82b9-eccc2addb8a7" /></div>

* **Aplique essa configuração**: `kubectl apply -f svc-web.yaml`  
* **Esse mesmo deployment pode ser criado com o comando**: `kubectl create deployment svc-web --replicas=3 --image=rogerramossilva/web`  

**2.** Agora, é necessário criar o Service. Crie o arquivo **service-web.yaml** com o conteúdo abaixo:  
<div align="center"><img width="244" height="194" alt="image" src="https://github.com/user-attachments/assets/0f792494-c71f-4224-864c-154352942fb5" /></div>

* **Aplique essa configuração**: `kubectl apply -f service-web.yaml`  
* **Esse mesmo Service pode ser criado com o comando**: `kubectl expose deployment svc-web --name=nodeport-service-1 --selector=app=svc-web --port=80`  

Os pontos grifados acima são os mais importantes nessa configuração:  

* **metadata.name**: deve ser o nome do Service apontado no Ingress;  
* **selector.app**: é a label informada no Deployment criado anteriormente;

Como o NodePort já será fornecido pelo Ingress, esse Service acima pode ser clusterIP mesmo...  

Agora, verifique com o comando **`kubectl get svc -A | grep -i ingress`** a porta do NodePort do Ingress... no meu caso, foi a porta **30124**  

Após isso, a página criada nesse Deployment já está acessível em myapp1.example.com
<div align="center"><img width="848" height="355" alt="image" src="https://github.com/user-attachments/assets/95ec1f6e-1686-4b54-9ad0-ec4ec4e01b34" /></div>
<br>

### Criando outro projeto.
Voltando ao Ingress original e executando o comando **`kubectl describe ingress`**, é possível visualizar que apenas a segunda regra tem um Service criado.  
<div align="center"><img width="924" height="345" alt="image" src="https://github.com/user-attachments/assets/f50c1a49-dc04-4782-a706-4dc077e2952d" /></div>

Para configurar a outra entrada do Ingress, os passos são os mesmos da configuração anterior.  

**1.** Crie um Deployment conforme exemplo abaixo:  
<div align="center"><img width="262" height="326" alt="image" src="https://github.com/user-attachments/assets/56f07ca7-de6c-4dfc-88cc-4ad335273ca3" /></div>

Observe que as labels são diferentes, dessa vez foi utilizado **svc-web-2** para não conflitar com a outra já existente.  

**2.** Crie o Service chamado **nodeport-service-2** apontando para esse Deployment;  
<div align="center"><img width="255" height="192" alt="image" src="https://github.com/user-attachments/assets/3cbdc712-4752-43b5-b329-44893991e967" /></div>

* **Aplique essa configuração**: `kubectl apply -f service-web.yaml`  

Novamente, observe que os campos grifados:  

* **metadata.name**: o nome do Service deve bater com o nome no Ingress;  
* **selector.deployment**: é a label informada no Deployment criado anteriormente;  

Veja os Service configurados com **`kubectl get svc | grep node`**  
<div align="center"><img width="724" height="41" alt="image" src="https://github.com/user-attachments/assets/efb384b8-2cdf-4ad7-adb1-3402f33af750" /></div>

Após isso, a página já se encontra em funcionamento em **myapp2.example.com**  

Após essas configurações, é possível visualizar as entradas existentes na configuração do Ingress com o comando **`kubectl describe ingress`**  
<div align="center"><img width="934" height="345" alt="image" src="https://github.com/user-attachments/assets/5e789917-8d7e-4da4-b1ff-d49bbb0352cc" /></div>

Para finalizar, abaixo, um fluxo de comunicação entre Ingress, Service e Deployment.  
<div align="center"><img width="636" height="497" alt="image" src="https://github.com/user-attachments/assets/32c11fd5-51d5-4166-9e89-2a10cbe7654f" /></div>
<br>

### Usando certificados TLS no Ingress.
Para usar certificados TLS no Ingress, primeiramente é necessário criar o Secret contendo os certificados, para isso, siga os passos considerando que você já tem os certificados.  

* **Crie a chave privada .pem**: `mv privatekey.key privatekey.pem`  
* **Crie a cadeia de certificados**: `cat certificate.crt intermediate.crt > fullchain.pem`  
* **Crie o Secret do certificado**: `kubectl create secret tls **NAME** --cert=fullchain.pem --key=privatekey.pem --namespace **NAMESPACE**`  

Agora, no arquivo de manifesto do Ingress, é necessário informar os campos conforme abaixo:
<div align="center"><img width="239" height="114" alt="image" src="https://github.com/user-attachments/assets/c9a8aab8-44c0-4a75-b1f0-e66bd8cc0b5b" /></div>

Para entender essas configurações:  

* **tls.hosts**: lista de hosts que utilizarão esse certificado.  
* **tls.secretName**: diz ao Ingress Controller para buscar um recurso do tipo Secret no Kubernetes que tenha o nome exato de **web**. É dentro desse Secret que devem estar armazenados o certificado público (tls.crt) e a chave privada (tls.key).  

Após esses procedimentos, as páginas passaram a funcionar via https, porém, a porta do Ingress muda... para ver a porta para 443, execute **kubectl get svc -A | grep -i ingress**  
<div align="center"><img width="791" height="23" alt="image" src="https://github.com/user-attachments/assets/32f297bc-7297-45a7-b73a-ec7862cb8d97" /></div>
