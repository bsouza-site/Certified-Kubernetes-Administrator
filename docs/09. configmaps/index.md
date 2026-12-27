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
<div align="center"><img width="570" height="185" alt="image" src="https://github.com/user-attachments/assets/1d1f5481-a9f8-4137-84bc-a5ea191991dd" /></div>

Veja a documentação completa na página do Kubernetes na seção **[Secrets](https://kubernetes.io/pt-br/docs/concepts/configuration/secret/)**.  
<br>

**base64.**  
Base64 é um método de codificação que converte dados binários (como imagens, áudios ou documentos) em uma string de texto ASCII composta por 64 caracteres seguros (A-Z, a-z, 0-9, +, / e = para preenchimento). Ele é usado para transmitir dados binários com segurança em sistemas que suportam apenas texto, como e-mails (MIME) e arquivos JSON/HTML, sem corrupção.  

Para codificar um texto no Linux, use o comando **base64**, como no exemplo abaixo:  
<div align="center"><img width="312" height="37" alt="image" src="https://github.com/user-attachments/assets/b44def23-e997-45ce-80e8-5809f4fa53be" /></div>
