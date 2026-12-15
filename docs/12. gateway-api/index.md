# Gateway API.
No Kubernetes, o Gateway API é o sucessor/evolução do modelo tradicional de Ingress, criado para tornar o gerenciamento de tráfego de entrada mais flexível, expressivo e padronizado.  

O Gateway API é uma família de recursos e especificações (definidas por Custom Resource Definitions - CRDs) criada para oferecer provisionamento dinâmico de infraestrutura e roteamento avançado de tráfego nas camadas L4 (TCP/UDP) e L7 (HTTP/HTTPS/gRPC).  

**Principais diferenças em relação ao Ingress.**  

* **Mais expressivo**: suporta roteamento baseado em cabeçalhos, ponderação de tráfego (traffic splitting) e espelhamento de forma nativa, eliminando a dependência de anotações complexas e gambiarras do Ingress;  
* **Suporte a múltiplos protocolos**: enquanto o Ingress foca quase exclusivamente em HTTP/HTTPS, a Gateway API lida nativamente com TCP, UDP e gRPC (HTTPRoute, GRPCRoute, etc.);  
* **Orientado a papéis (Role-oriented)**: separa as responsabilidades em diferentes recursos para diferentes equipes na organização:  

**1.  GatewayClass**: definido pelo administrador da infraestrutura (indica qual controlador gerencia o gateway);  
**2.	Gateway**: instanciado pelo operador do cluster (define portas, certificados TLS e pontos de entrada);  
**3.	HTTPRoute / GRPCRoute**: definido pelo desenvolvedor de aplicações (especifica as regras exatas de como o tráfego chega até o seu serviço);  

* **Portabilidade e Extensibilidade**: é padronizado pela comunidade mas implementado por diferentes controladores de mercado (como Envoy Gateway, Traefik, Istio, NGINX, entre outros).  

A Gateway API possui quatro tipos de API estáveis:

* **GatewayClass**: define um conjunto de gateways com configuração comum, gerenciados por um controlador que implementa a classe;  
* **Gateway**: define uma instância de infraestrutura de tratamento de tráfego, como um balanceador de carga em nuvem.  
* **HTTPRoute**: define regras específicas para HTTP para mapear o tráfego de um **listener** (ouvinte) de Gateway para uma representação de **endpoints** de rede de **backend**. Esses **endpoints** são frequentemente representados como um Service.  
* **GRPCRoute**: define regras específicas para gRPC para mapear o tráfego de um **listener** de Gateway para uma representação de **endpoints** de rede de **backend**. Esses endpoints são frequentemente representados como um Service.  

A Gateway API é organizada em diferentes tipos de API que mantêm relações de interdependência para dar suporte à natureza orientada a funções das organizações.  

Um objeto Gateway está associado a exatamente uma **GatewayClass**; a GatewayClass descreve o controlador de gateway responsável por gerenciar Gateways dessa classe.  

Um ou mais tipos de rota, como o **HTTPRoute**, são então associados aos Gateways. Um Gateway pode filtrar as rotas que podem ser vinculadas aos seus listeners, formando um modelo de confiança bidirecional com as rotas.  

A figura a seguir ilustra as relações entre os três tipos estáveis da Gateway API:  
<div align="center"><img width="441" height="95" alt="image" src="https://github.com/user-attachments/assets/63cff353-bc43-44b6-b331-d25cbdebc4ce" /></div>
<br>

Em caso de dúvidas, verifique a documentação do **[gateway api](https://gateway-api.sigs.k8s.io/docs/introduction/)**  

## Instalação do Nginx Gateway Fabric.
O **Nginx Gateway Fabric** é um projeto de código aberto da F5/NGINX que implementa a especificação da Kubernetes Gateway API utilizando o NGINX como plano de dados.  

Ele foi desenvolvido para substituir o antigo NGINX Ingress Controller, trazendo uma abordagem moderna baseada em papéis (role-based access control), padronização e extensibilidade. Para mais informações, verifique a **[documentação](https://docs.f5.com/nginx-gateway-fabric/)**.  

Siga os passos abaixo para iniciar a instalação e configuração:  

* **Instalação**: `kubectl kustomize https://github.com/nginxinc/nginx-gateway-fabric/config/crd/gateway-api/standard?ref=v2.7.2 | kubectl apply -f -`  
* **Instale o Gateway Controller**: `helm install ngf oci://ghcr.io/nginxinc/charts/nginx-gateway-fabric --create-namespace -n nginx-gateway`  

Após essas etapas, verifique se todos os recursos se encontram **Running** com o comando **`kubectl get all -n nginx-gateway`**  

Execute **`kubectl get gatewayclasses`** e verifique se o Nginx Gateway Controller aceitou a **GatewayClass** (para isso, a coluna ACCEPTED deve estar **true**).
<div align="center"><img width="640" height="41" alt="image" src="https://github.com/user-attachments/assets/44e4bd10-a161-4fc2-bf83-cc5c140c6ee3" /></div>

Agora, devemos configurar o Nginx Gateway para que o Service acessível seja o NodePort... para isso, acesse a configuração com comando **`kubectl edit -n nginx-gateway svc ngf-nginx-gateway-fabric`** e altere os campos **nodePort** e **type**  
<div align="center"><img width="427" height="302" alt="image" src="https://github.com/user-attachments/assets/9a447aa6-0d49-4255-8d00-45a734214e5e" /></div>
<br>

## Configurando o primeiro recurso.
Agora, irei configurar um Deployment para realizar a comunicação pelo Gateway API.  

* **Crie um Deployment**: `kubectl create deployment nginxgw --image=nginx --replicas=3`  
* **Crie um Service para expor esse Deployment**: `kubectl expose deploy nginxgw --port=80`  

Agora, crie o arquivo http-routing.yaml com o conteúdo abaixo:
<div align="center"><img width="399" height="463" alt="image" src="https://github.com/user-attachments/assets/88c510d3-f852-4a3b-934b-c998278343e7" /></div>

A configuração acima é uma configuração YAML do Kubernetes que utiliza a Gateway API (gateway.networking.k8s.io/v1) para gerir o tráfego de rede externo direcionado para as aplicações dentro do cluster. A configuração define dois recursos complementares:     

* **Gateway (example-gateway)**: atua como o ponto de entrada na rede e está configurado para utilizar a classe de gateway "**nginx**". Este componente fica ativamente à escuta de tráfego através do protocolo HTTP na porta 80.  

* **HTTPRoute (example-route)**: estabelece as regras de encaminhamento e declara o **example-gateway** como a sua referência principal (parentRefs). Esta rota determina que qualquer pedido feito para o domínio "**whatever.com**" deve ser reencaminhado para um serviço interno de backend designado por **nginxgw**, utilizando também a porta 80.  

Na prática, o ficheiro serve para expor de forma controlada uma aplicação (o serviço nginxgw) ao exterior, garantindo que o controlador Nginx do Kubernetes aceita o tráfego na porta 80 e o direciona corretamente sempre que o utilizador aceder a "whatever.com".  

* **Após esses passos, aplique a configuração**: `kubectl apply -f http-routing.yaml`  

Agora, adicione ao seu /etc/hosts a entrada **127.0.0.1 whatever.com**  

Nesse próximo passo, execute os comandos abaixo para realizar o teste de comunicação com a aplicação:  

* **Faça um port-forward com o comando**: `kubectl -n nginx-gateway port-forward pods/ngf-nginx-gateway-fabric-8598d4c8c8-dzjbl 8080:80 8443:443 &`  

**Obs:** em negrito, é o nome do Pod do Nginx Gateway, não o Pod do Deployment...  
<div align="center"><img width="627" height="555" alt="image" src="https://github.com/user-attachments/assets/31e9bc20-8882-4d25-80c4-66411fc3f145" /></div>
<br>

### Configurando a API de Gateway para acesso TLS.
A configuração de **TLS** (criptografia e HTTPS) no Gateway API envolve definir um ouvinte (**listener**) seguro e associá-lo a certificados digitais armazenados em objetos do tipo Secret do Kubernetes. Para essa configuração, siga os passos abaixo:  

* **Crie os certificados auto assinados, para isso, execute**: `openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout tls.key -out tls.crt -subj "/CN=whatever.com"`
* **Crie o Secret**: `kubectl create secret tls gateway-tls --cert=tls.crt --key=tls.key`  

Agora, crie o arquivo **tls-gateway.yaml** com o conteúdo abaixo para atualizar o Gateway:
<div align="center"><img width="379" height="561" alt="image" src="https://github.com/user-attachments/assets/64e4512f-96a4-4029-ba44-41f759b8fd5f" /></div>

* **Aplique essa configuração**: `kubectl apply -f tls-gateway.yaml`  

Agora, é necessário configurar o https-routing novamente... para isso, crie o arquivo **https-routing.yaml** com a configuração conforme abaixo:  
<div align="center"><img width="389" height="349" alt="image" src="https://github.com/user-attachments/assets/7499323c-ec49-4a9e-a7b5-174c503e0b62" /></div>

* **Aplique essa configuração**: `kubectl apply -f https-routing.yaml`  
<br>

**Testes com socat.**  
Agora, como demonstração e para realizar testes, instale o pacote **socat** com o comando **`apt install socat`**  

* **Crie a regra de encaminhamento de pacotes**: `socat TCP-LISTEN:80,fork TCP4:127.0.0.1:32080 &`  
* **Crie a outra regra**: `socat TCP-LISTEN:443,fork TCP4:127.0.0.1:32443 &`  

**Obs:** **32080** e **32443** são as portas onde o NodePort do Nginx Gateway está escutando... para confirmar essa informação, verifique o Service com o comando **`kubectl get svc -n nginx-gateway`**  

* **Agora, realize o teste final com o comando**: `curl -k https://whatever.com`  
