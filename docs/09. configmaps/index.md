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


