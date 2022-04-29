# Como configurar ORACLE (oci + instantclient) para Aplicações PHP

Este texto tem por objetivo guiar a instalação e configuração do **InstantClient** da Oracle, responsável por mediar as conexões com bancos de dados Oracle. Abaixo seguem os passos necessários:

> Este tutorial adotou a versão 7.2 do PHP. Caso sua versão seja diferente, faça as adaptações necessárias.
>
> O terminal adotado é o padrão, por isso a configuração de variáveis de ambiente é feita em `~/.bashrc`. Caso utilize o ZSH, adicione as variáveis em `~/.zshrc`

### Passo 1

Faça o download do Oracle Instant Client (Base Client e SDK Package):

> ```shell
> mkdir ~/Downloads
> cd ~/Downloads
> sudo wget https://download.oracle.com/otn_software/linux/instantclient/19600/instantclient-basic-linux.x64-19.6.0.0.0dbru.zip
> sudo wget https://download.oracle.com/otn_software/linux/instantclient/19600/instantclient-sdk-linux.x64-19.6.0.0.0dbru.zip
> ```

### Passo 2

Crie uma pasta chamada **oracle** dentro do endereço `/opt/` e extraia os arquivos para a mesma:

> ```shell
> sudo mkdir /opt/oracle
> cd /opt/oracle
> sudo unzip ~/Downloads/instantclient-sdk-linux.x64-19.6.0.0.0dbru.zip
> sudo unzip ~/Downloads/instantclient-basic-linux.x64-19.6.0.0.0dbru.zip
> ```

Renomeie a pasta gerada com a versão para  apenas **instantclient**, caso contrário, ao atualizar a versão do pacote será necessário refazer o tutorial:

> ```shell
> sudo mv instantclient_19_6 instantclient
> ```

### Passo 3

Adicione a pasta ao `ldconfig` e atualize o vinculador dinâmico:

> ```shell
> sudo su
> echo "/opt/oracle/instantclient" > /etc/ld.so.conf.d/oracle-instantclient
> echo "/opt/oracle/instantclient" >> /etc/ld.so.conf.d/x86_64-linux-gnu.conf
> ldconfig
> ```

### Passo 4

Instale as dependências do **PHP** que comunicam com o sdk da *Oracle*:

> ```shell
> apt install php7.2-dev php-pear build-essential libaio1
>```

obs: Em caso de falhas de dependência na instalação dos pacotes, execute o comando `sudo apt-get -f install`

### Passo 5

Obtenha o arquivo da biblioteca oci8 e defina a localização do InstantClient quando for solicitado:

> ```shell
> pecl install oci8-2.2.0
> instantclient,/opt/oracle/instantclient
> pecl channel-update pecl.php.net
> ```

### Passo 6

Adicione as extensões PHP:

Extensões PHP:
> ```shell
> echo "extension = oci8.so" >> /etc/php/7.2/fpm/php.ini
> echo "extension = oci8.so" >> /etc/php/7.2/cli/php.ini
> service php7.2-fpm restart
> exit
>```

Teste se a extensão está ativada:
> ```shell
> php -m | grep 'oci8'
> ```

obs: O resultado deve ser algo como `oci8`

### Passo 7:

Configure as variáveis de ambiente necessárias para a linkar o InstantClient:

> ```shell
> echo "export LD_LIBRARY_PATH=/opt/oracle/instantclient/" >> ~/.bashrc
> echo "export ORACLE_HOME=/opt/oracle/instantclient/network/admin/" >> ~/.bashrc
> echo "export TNS_ADMIN=/opt/oracle/instantclient/network/admin/" >> ~/.bashrc
> source ~/.bashrc 
> ```

Ou com ZSH

> ```shell
> echo "export LD_LIBRARY_PATH=/opt/oracle/instantclient/" >> ~/.zshrc
> echo "export ORACLE_HOME=/opt/oracle/instantclient/network/admin/" >> ~/.zshrc
> echo "export TNS_ADMIN=/opt/oracle/instantclient/network/admin/" >> ~/.zshrc
> source ~/.zshrc 
> ```

__________________________

**Pronto. Agora deve ser possível conectar com o Oracle DBMS de suas aplicações PHP**