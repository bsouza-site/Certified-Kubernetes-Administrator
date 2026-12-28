# ConfigMap e Secrets.  
## ConfigMaps.  
ConfigMaps no Kubernetes são objetos usados para armazenar configurações não sensíveis de aplicações, separadas do código e das imagens.  

Um ConfigMap é um objeto da API usado para armazenar dados não-confidenciais em pares chave-valor. **Pods** podem consumir ConfigMaps como variáveis de ambiente, argumentos de linha de comando ou como arquivos de configuração em um volume.  

Um ConfigMap ajuda a desacoplar configurações vinculadas ao ambiente das imagens de contêiner, de modo a tornar aplicações mais facilmente portáveis.  

Em um ConfigMap, que pode ser entendido como "Mapeamento de Configurações", pode ser armazenado informações, ou configurações, que podem ser reaproveitados por outros objetos do Kubernetes.  

Para o próximo exemplo, remova todos os campos de variáveis env do arquivo de manifesto anterior (ou crie um novo arquivo), pois essas variáveis serão usadas em um ConfigMap.  
<div align="center"><img width="275" height="249" alt="image" src="https://github.com/user-attachments/assets/1f8ea739-8cf4-4c72-808e-9fc19c91e881" /></div>

Os campos grifados em amarelo indicam:  

* **envFrom**: informa ao Kubernetes para carregar um bloco inteiro de variáveis de ambiente de uma fonte externa de uma só vez;
* **configMapRef**: especifica que a fonte dessas variáveis é um ConfigMap;
* **name**: nome da ConfigMap que será usada.  

Agora, crie o arquivo de ConfigMap **ms-cm.yaml** com o conteúdo abaixo:  
<div align="center"><img width="312" height="178" alt="image" src="https://github.com/user-attachments/assets/798ca518-1c8c-44eb-9c31-eb3743ec3edf" /></div>

* **Aplique essa configuração**: `kubectl apply -f ms-cm.yaml`  
* **Aplique a configuração do Pod**: `kubectl apply -f ms-pod.yaml`  
* **Para ver todos os ConfigMaps criados**: `kubectl get cm -A`  
* **Verifique se essas variáveis foram criadas**: `kubectl exec -it mysql -- env`  
<br>

**Usando o configMapKeyRef**  
O **configMapKeyRef** no Kubernetes é um bloco de configuração utilizado nos manifestos YAML para extrair o valor de uma chave específica de um ConfigMap e injetá-lo como uma variável de ambiente dentro de um contêiner.  

Isso permite que você desvincule seus dados de configuração não confidenciais das imagens de contêiner e dos arquivos de implantação do aplicativo.  

Referente ao último manifesto de MySQL, altere o arquivo **ms-pod.yaml** conforme exemplo abaixo:  
<div align="center"><img width="340" height="578" alt="image" src="https://github.com/user-attachments/assets/22b6a40d-c963-4422-b829-82d08ddf4c6b" /></div>

* **Aplique a configuração do Pod**: `kubectl apply -f ms-pod.yaml`  

Para entender as configurações de **configMapKeyRef** abaixo:  

* **name**: nome da variável de ambiente que estará disponível dentro do container;  
* **valueFrom**: indica que o valor não é um texto fixo no arquivo, mas sim puxado de uma fonte externa;  
* **configMapKeyRef**: especifica que o valor será buscado em um ConfigMap;  
    * **name: mysql-config**: nome do recurso ConfigMap existente no cluster;  
    * **key**: a chave específica dentro desse ConfigMap cujo valor será atribuído à variável.  
<br>

### Criando um ConfigMap com --from-file
No Kubernetes, o parâmetro **--from-file** do **`kubectl create configmap`** serve para criar um ConfigMap a partir do conteúdo de um ou mais arquivos.  

**Usando um ConfigMap em um Deployment.**  
Primeiro, crie um arquivo **index.html** apenas para demonstração. Agora, siga os passos abaixo para usar um ConfigMap em um Deployment.  

* **Crie o ConfigMap**: `kubectl create cm index --from-file=index.html`  
* **Veja os ConfigMaps criados**: `kubectl get cm`  
* **Para ver detalhes do ConfigMap**: `kubectl describe cm index`  
* **Crie um Deployment para usar esse CM**: `kubectl create deployment webserver --image=nginx`  
* **Edit esse Deployment com o comando**: `kubectl edit deployment webserver`  
<div align="center"><img width="449" height="398" alt="image" src="https://github.com/user-attachments/assets/a81e6851-15b6-444b-a251-b5a9fec12390" /></div>

Nesse arquivo foram adicionadas as seguintes linhas:  

* **volumeMounts**: define os volumes que serão montados dentro do container;  
    * **mountPath**: indica onde o volume será montado dentro do container;  
    * **name**: é o nome do volume que será criado no campo de ConfigMap.  

* **volumes**: define os volumes que serão disponibilizados para o Pod;  
    * **configMap**: indica que o volume será criado a partir de um ConfigMap;  
    * **defaultMode**: esse campo foi aplicado automaticamente pelo Kubernetes. Ele define as permissões padrão dos arquivos criados a partir de um ConfigMap ou Secret;  
    * **name**: é o nome do ConfigMap que eu criei nos passos anteriores;  
    * **name**: esse segundo name **index** é o nome do volume dentro do Pod. Esse é o campo **name** no **volumeMounts**.

Foi criado um Service também apenas para apresentar o Webserver. Após isso, foi implantada uma página usando ConfigMap.
<div align="center"><img width="758" height="516" alt="image" src="https://github.com/user-attachments/assets/0fb28a0c-84b0-4d91-be4a-14bd038bf73b" /></div>
<br>

### Criando um ConfigMap com --from-literal.
Criar um ConfigMap com **--from-literal** no Kubernetes é uma forma direta de gerar um objeto de configuração (ConfigMap) pela linha de comando usando pares **chave=valor** informados na hora, sem depender de arquivos externos.  

Um exemplo da criação de um configMap com **--from-literal** seria: **`kubectl create configmap app-config --from-literal=LOG_LEVEL=info`**  
<br>

## Secrets.
Os Secrets fornecem uma maneira segura e flexível de gerenciar informações sensíveis, como senhas, tokens Oauth, chaves SSH e outros dados que você não quer expor nas configurações de seus aplicativos.  

Um Secret é um objeto que contém um pequeno volume de informações sensíveis, como uma senha, um token ou uma chave. Essas informações podem ser consumidas por Pods ou usadas pelo sistema para realizar ações em nome de um Pod.  
 
**Como os Secrets funcionam.**  
Os Secrets são armazenados no etcd, o armazenamento de dados distribuído do Kubernetes. Por padrão, eles são armazenados sem criptografia, embora o etcd suporte criptografia para proteger os dados armazenados nele. Além disso, o acesso aos Secrets é restrito por meio de Role-Based Access Control (RBAC), o que permite controlar quais usuários e Pods podem acessar quais Secrets.  

Os Secrets podem ser montados em Pods como arquivos em volumes ou podem ser usados para preencher variáveis de ambiente para um container dentro de um Pod. Quando um Secret é atualizado, o Kubernetes não atualiza automaticamente os volumes montados ou as variáveis de ambiente que se referem a ele.  

**Conhecendo todos os tipos de Secrets e o que é a codificação base64.**  
Ao criar um Secret, você pode especificar o seu tipo utilizando o campo **type** do objeto Secret, ou algumas opções de linha de comando equivalentes no comando `kubectl`, quando disponíveis. O campo **type** de um Secret é utilizado para facilitar a manipulação programática de diferentes tipos de dados confidenciais.  

O Kubernetes oferece vários tipos embutidos de Secret para casos de uso comuns. Estes tipos variam em termos de validações efetuadas e limitações que o Kubernetes impõe neles.  

Abaixo, uma tabela com os tipos de secrets e os principais casos de uso:  
<div align="center"><img width="570" height="183" alt="image" src="https://github.com/user-attachments/assets/28d159e0-cf4e-4896-ae87-2cfc85ba4680" /></div>

Veja a documentação completa na página do Kubernetes na seção **[Secrets](https://kubernetes.io/pt-br/docs/concepts/configuration/secret/)**.  
<br>

**base64.**  
Base64 é um método de codificação que converte dados binários (como imagens, áudios ou documentos) em uma string de texto ASCII composta por 64 caracteres seguros (A-Z, a-z, 0-9, +, / e = para preenchimento). Ele é usado para transmitir dados binários com segurança em sistemas que suportam apenas texto, como e-mails (MIME) e arquivos JSON/HTML, sem corrupção.  

Para codificar um texto no Linux, use o comando **base64**, como no exemplo abaixo:  
<div align="center"><img width="311" height="37" alt="image" src="https://github.com/user-attachments/assets/e7970bd7-eff7-4180-8dac-6e676871180f" /></div>
<br>

**Criando um Secret do tipo Opaque.**  
Para criar um secret do tipo Opaque, inicie simulando um usuário e senha codificados com base64:  

* `echo -n "MySecret" | base64`  
* `echo -n "brsouza" | base64`  

Agora, crie o arquivo **secret.yaml** com o conteúdo abaixo:  
<div align="center"><img width="248" height="157" alt="image" src="https://github.com/user-attachments/assets/b66d3b29-20af-4a18-9ab5-4e5cda6f5999" /></div>

* **Para aplicar essa configuração, execute**: `kubectl apply -f secret.yaml`  
* **Para ver os secrets criados, execute**: `kubectl get secrets`  
* **Para ver detalhes do secrets, execute**: `kubectl describe secrets`  

Abaixo, a explicação dos parâmetros:  

* **apiVersion**: define a versão da API do Kubernetes utilizado;  
* **kind**: diz ao Kubernetes que este objeto é um **Secret**;  
* **metadata.name**: informações relacionadas ao Secret, nesse caso, o **name**;  
* **type**: tipo do Secret, nesse caso, **Opaque**;  
* **data**: dados que serão armazenados no Secret;
    * **username**: resultado do comando `echo -n "MySecret" | base64`  
    * **password**: resultado do comando `echo -n "brsouza" | base64`  

**É possível criar o mesmo Secret do exemplo acima, via linha de comando, para isso, execute:** `kubectl create secret generic user-secret --from-literal=username=TXlTZWNyZXQ= --from-literal=password=YnJzb3V6YQ==`  
<br>

**Criando o Secret para o Pod do MySQL.**  
Para criar o Secret para o Pod do MySQL, primeiro, convertar os dados em base64 (não precisa executar os comentários).  

* `echo -n "LinuxForce01" | base64` **# MYSQL_ROOT_PASSWORD**  
* `echo -n "myuser" | base64` **# MYSQL_USER**  
* `echo -n "mydatabase" | base64` **# MYSQL_DATABASE**  
* `echo -n "LinuxKub01" | base64` **# MYSQL_PASSWORD**  
<div align="center"><img width="363" height="196" alt="image" src="https://github.com/user-attachments/assets/8f8c2b24-cadc-455d-a924-0bcb61c24d3d" /></div>

* **Aplique essa configuração**: `kubectl apply -f secret.yaml`  
<br>

**Criando um Pod para usar esse Secret.**  
Agora, crie o arquivo **mysql-pod.yaml** com o conteúdo abaixo para criarmos um Pod para usar esse Secret:  
<div align="center"><img width="272" height="254" alt="image" src="https://github.com/user-attachments/assets/fe581867-00bc-4f2b-9c1f-0638a75e5927" /></div>

A configuração acima é uma configuração padrão de Pod, apenas destacando os campos do Secret, conforme explicação abaixo:  

* **envFrom**: instrução usada para carregar todas as chaves/valores de um recurso externo como variáveis de ambiente no container;  
    * **secretRef**: indica que a origem dos dados é um recurso do tipo **Secret**;  
    * **name**: o nome exato da Secret no Kubernetes onde estão gravados os dados sensíveis, nesse caso, **mysql-secret**.  

**Novamente, para ver as variáveis criadas**: `kubectl exec -it mysql-3 -- env`  
<br>

### secretName, secretRef e secretRefKey.
Em relação a Secrets, eu usei como exemplo apenas o **secretRef**, porém, existem outras duas propriedades que podem ser usadas. Veja na tabela abaixo:  
<div align="center"><img width="636" height="240" alt="image" src="https://github.com/user-attachments/assets/e4230b24-413f-4195-8d30-2421ee63e04a" /></div>
<br>

### Usando o tipo de Secret docker-registry.
No Kubernetes, o secret docker-registry (do tipo kubernetes.io/dockerconfigjson) armazena credenciais de autenticação para o cluster baixar (pull) imagens de contêineres de um registro privado. Ele guarda dados como o endereço do registro, usuário, senha ou token em um formato compatível com o arquivo de configuração do Docker (.docker/config.json).  

Como exemplo, vou iniciar um Deployment com uma imagem do meu registry privado do Docker hub.  

* **Crie um manifesto de Deployment**: `kubectl create deployment web --image=brunosalessouza/web:latest --replicas=5 --dry-run=client -o yaml > deploy.yaml`  
* **Aplique o Deployment**: `kubectl apply -f deploy.yaml`  

Como era de se esperar, os Pods ficaram com o erro **ImagePullBackOff**  
<div align="center"><img width="565" height="111" alt="image" src="https://github.com/user-attachments/assets/c0d90e19-4c61-47b3-b845-0a61fd9f000c" /></div>

* **Crie o Secret docker-registry**: `kubectl create secret docker-registry dockerhub-secret --docker-server=https://index.docker.io/v1/ --docker-username=SEU-USERNAME --docker-password=SEU-TOKEN --docker-email=SEU-EMAIL -n default`  

**Obs:** o endereço em **--docker-server** é o endereço recomendado pela documentação oficial do Kubernetes para autenticação no Docker Hub.  
**Obs:** em **--docker-password**, é necessário gerar um token. Para isso, vá na sua conta no Docker hub, clique em **Account Settings**, clique em **Personal Access Tokens** e clique em **Generate new token**.  

Agora, abra novamente o arquivo **deploy.yaml**, e adicione o campo **imagePullSecrets**, conforme exemplo abaixo do manifesto completo.  
<div align="center"><img width="361" height="435" alt="image" src="https://github.com/user-attachments/assets/1faf5f99-bba6-4e8c-b410-a42703b73538" /></div>

* **Aplique novamente o Deployment**: `kubectl apply -f deploy.yaml`  

Grifado, **brunosalessouza/web:latest**, é a imagem do meu repositório privado e em **imagePullSecrets**, está o Secret criado com as credenciais do Docker hub.  

Após esses passos, o Deployment foi implantado e todos os Pods estão Running utilizando a minha imagem.  
<div align="center"><img width="514" height="119" alt="image" src="https://github.com/user-attachments/assets/4e418594-c09b-4406-bf02-00f4913454f5" /></div>
