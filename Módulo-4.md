| [Home](https://github.com/Koynonia/escamboapp/wiki) |


# CONFIGURANDO UM VPS #

  
## 01 - VPS ##

**VPS - Virtual Private Server**

Servidor virtual privado, do inglês Virtual Private Server (VPS), é uma máquina virtual vendida como um serviço por uma empresa de hospedagem.

**PaaS - Platform as a Service**

PaaS consiste no serviço propriamente dito, de hospedagem e implementação de hardware e software, que é usado para prover aplicações (software como serviço) por meio da Internet.

**VPS vs PaaS**

Virtual Private Server x Platform as a Service

A principal vantagem de uma hospedagem em VPS é o preço, que é menor do que o de um servidor dedicado, mas ainda oferece alguns benefícios em comum. A desvantagem dessa opção é que, se o site ou aplicação precisa atender a missões críticas, a VPS pode oferecer riscos de downtime e pode custar dinheiro à empresa.

Para sites que utilizam muito recursos ou que têm volumes de acessos que variam de acordo com o tempo, o PaaS é a melhor opção, por oferecer flexibilidade. O preço varia de acordo com a configuração da máquina, mas proporciona alta disponibilidade.

**Exemplo de empresas de VPS**
* Digital Ocean
* Linode
* AWS

  
## 02 - SSH Keys ##
![](https://docs.maas.io/media/add-user-ssh.png)

Key Pair, ou SSH Keys ou ainda Chave Pública, é o meio de identificação entre seu computador e um servidor SSH usando método de autenticação chave de criptografia pública. 
Uma de suas vantagens é que para autenticação com servidor remoto você não precisa enviar seu login e senha, e mesmo que exista interceptação da transmissão de dados pela rede não terá acesso à credencias impossibilitando o acesso. Impede também o ataque chamado de brute-force password.

Além de oferecer uma camada de segurança, é conveniente pois permite a conexão com um servidor, ou múltiplos servidores, sem a necessidade de ter que lembrar ou digitar uma senha e login para cada acesso.

**Verificando a SSH no sistema**
```
ls -la ~/.ssh

id_rsa (chave privada)
id_rsa.pub (chave pública)
```
**Criando a SSH**

https://www.digitalocean.com/community/tutorials/how-to-set-up-ssh-keys--2

  
## 03 - Criando o Droplet no serviço da Digital Ocean ##

[![Criando o Droplet](https://i.ytimg.com/vi/TAdp2TgeXto/maxresdefault.jpg)](https://www.youtube.com/watch?v=TAdp2TgeXto)

  
## 04 - Conhecendo o Dashboard ##

![](https://sneeit.com/wp-content/uploads/blogger/01_access_digital_ocean_dashboard_and_click_create_droplet.png)

  
## 05 - Acessando a VM ##
*  Via Browser
* Via SSH

  
## 06 - Primeiros passos com a VM ##
**Atualizando o servidor**
```
sudo apt-get -y update
sudo apt-get -y upgrade
```
**Pacotes essenciais**
```
sudo apt-get install -y build-essential autoconf automake bison libssl-dev libyaml-dev libreadline6 libreadline6-dev zlib1g zlib1g-dev libncurses5-dev ncurses-dev libffi-dev libgdbm-dev openssl libc6-dev libsqlite3-dev libtool libxml2-dev libxslt-dev libxslt1-dev sqlite3 curl vim git
```
**Configuração do Git**
```
$ git config --global user.name '<seu nome>'
$ git config --global user.email <seu email>
```
**Configuração do Git**
```
$ git config -l
```
  

## 07 - Configurando as Variáveis de Ambiente ##

**Variáveis de Ambiente para os Softwares**
```
/etc/evironment
LC_ALL="en_US.UTF-8"
RAILS_ENV="production"
```
https://help.ubuntu.com/community/EnvironmentVariables

**Variáveis de Ambiente para o Perfil**
```
/etc/profile.d/variables.sh
export LC_ALL="en_US.UTF-8"
export RAILS_ENV="production"
```
https://help.ubuntu.com/community/EnvironmentVariables#A.2Fetc.2Fprofile.d.2F.2A.sh

**Reiniciando o servidor**
```
sudo reboot
```

  
## 08 - Instalando o Ruby ##

**Instalando o RVM**
```
$ gpg --keyserver hkp://keys.gnupg.net --recv-keys

409B6B1796C275462A1703113804BB82D39DC0E3
```
```
$ curl -sSL https://get.rvm.io | bash
```
**Carregando o RVM a primeira vez**
```
source /home/vagrant/.rvm/scripts/rvm
```
**Listando as versões conhecidas**
```
rvm list known
````
**Instalando a versão desejada do Ruby**
```
rvm install 2.3
```
**Verifique a versão instalada**
```
rvm list
````
**se uma versão específica e a torne padrão**
```
rvm use 2.3 --default
```
**Reinicie o Servidor**
```
sudo reboot
```
**Instale o Bundler**
```
gem install bundler
```

## 09 - Instalando o Servidor Web - NGINX ##

**Instalando o NGINX**
```
sudo apt-get update
sudo apt-get install nginx
```
**Ajustando o Firewall**
```
sudo ufw app list
```
**Ajustando o Firewall**
```
sudo ufw allow 'Nginx HTTP'
```
**Verifique o status do Firewall**
```
sudo ufw status
```
**Checando se o NGINX está ativo**
```
systemctl status nginx
```
**Acesse o seu servidor via browser e o confirme o funcionamento**
```
http://server_domain_or_IP
```
**Comandos básicos**
```
sudo systemctl stop nginx
sudo systemctl start nginx
sudo systemctl restart nginx
sudo systemctl disable nginx
sudo systemctl enable nginx
```

  
## 10 - Instalando o MySQL ##

**Instalando o MySQL**
```
sudo apt-get install -y mysql-client
mysql-server libmysqlclient-dev
```

## 11 - Ajustando o UFW para o SSH ##

**Problemática**

Após a configuração do NGINX não se consegue mais acessar o servidor.

**Uncomplicated Firewall**
```
sudo ufw status
sudo ufw allow ssh
```
**UFW Uncomplicated Firewall**
```
sudo ufw status
sudo ufw allow ssh
```

    
## 17 - Configurando os "segredos" da aplicação ##


Preparando a aplicação...

http://capistranorb.com/documentation/getting-started/preparing-your-application/

Renomeie o arquivo database.yml
```
cp config/database.yml config/database.yml.example
```

Adicione o arquivo database.yml no .gitignore
```
echo config/database.yml >> .gitignore
```

Crie o arquivo de configuração do Banco de Dados no servidor
```
$ vim /var/www/escamboapp/shared/config/database.yml
```

Adicione esse conteúdo ao database.yml

https://gist.github.com/jacksonpires/ed587be6c98a703dd3af12013de5a37f


**Secrets**
```
config/secrets.rb
Rails.application.secrets
```
Crie o arquivo de configuração do Banco de Dados no servidor
```
$ vim /var/www/escamboapp/shared/config/secrets.yml
```

Use o rake secret para gerar um novo segredo
```
bundle exec rake secret
```

Adicione o novo segredo ao arquivo secrets.yml no servidor
```
config/secret.yml
```

Adicione o Plugin capistrano-rvm
```
https://github.com/capistrano/rvm
```

Fixe a versão da gem mysql2
```
gem 'mysql2', '~> 0.3.18'
```

Faça o commit e envie uma nova versão ao servidor
```
git add .
git commit -m "Instalando o Capistrano"
git push origin master
```


## 18 - Registrando um domínio ##

https://registro.br/


## 19 - Configurando o Domínio/DNS

Atualizar o Domínio/DNS conforme o tutorial da 
[Digital Ocean](https://www.digitalocean.com/community/tutorials/how-to-setup-a-host-name-with-digitalocean)


## 20 - Instale as dependências do projeto


## 21 - Populando o BD ##

Atualizar o usuário do MySQL conforme o tutorial da 
[Digital Ocean](https://www.digitalocean.com/community/tutorials/como-criar-um-novo-usuario-e-conceder-permissoes-no-mysql-pt)

Mover as Gems abaixo do grupo *development* no **Gemfile** para acesso por toda a aplicação:
* Faker
* Doctor Ipsum
* Lero Lero Generator

Fazer o **upload** das alterações para o servidor usando a task disponibilizada pelo Capistrano:
```
bundle exec cap production deploy
```
Acessar o diretório da aplicação no servidor pelo SSH:
```
ssh deploy@ip-do-servidor

cd /var/www/escamboapp/current
```
Executar o bundle da tarefa do **Setup para Desenvolvimento**:
```
bundle exec rake dev:setup
```
![](https://i.imgur.com/SSPqoC7.png)


## 22 - Configurando o NGINX ##

Se logar ao servidor por SSH:
```
ssh deploy@ip-do-servidor
```
Configurar o NGINX usando o [Gist do Jackson Pires](https://gist.github.com/jacksonpires/dfb8c772a263710bff44ba21dd660b95):
```
user www-data www-data;
worker_processes 4;
pid /var/run/nginx.pid;

events {
  worker_connections 1024;
}

http {
  include       /etc/nginx/mime.types;
  default_type  application/octet-stream;
  log_format    main '$remote_addr - $remote_user [$time_local] '
                     '"$request" $status $body_bytes_sent "$http_referer" '
                     '"$http_user_agent" "$http_x_forwarded_for"';
  sendfile on;
  keepalive_requests 10;
  keepalive_timeout 60;
  tcp_nodelay off;
  tcp_nopush on;

  add_header X-Content-Type-Options nosniff;
  add_header X-Frame-Options DENY;

  server_tokens off;
  client_header_timeout 60;
  client_body_timeout 60;
  ignore_invalid_headers on;
  send_timeout 60;
  server_name_in_redirect off;

  gzip on;
  gzip_http_version 1.0;
  gzip_comp_level 6;
  gzip_proxied any;
  gzip_types text/plain text/css application/x-javascript text/xml application/xml application/xml+rss text/javascript;
  gzip_disable "MSIE [1-6] \.";

  include /etc/nginx/sites-enabled/*;
}
```

```
su root

vim /etc/nginx/nginx.conf
```
Apagar o conteúdo do arquivo e substituir usando os atalhos:
```
dG (para apagar todo o conteúdo)
i (para ativar a inserção de texto)
TECLA ESC (para sair do mode de edição)
SHIFT + : (para acesso do console do Vim)
wq (para gravar e sair do Vim)
```
Para configurar a referência ao site, editar o *sites-enable* usando o [Gist do Jackson Pires](https://gist.github.com/jacksonpires/b4e0f8c37f28a41e519361931522d5a6), e verificar se está correto:

```
upstream escamboapp {
  server unix:/tmp/escamboapp.sock fail_timeout=0;
}

server {
  listen 80;
  server_name escamboapp.com.br;
  root /var/www/escamboapp/current/public;
  index index.html index.htm;
  client_max_body_size 10M;

  location / {
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header Host $http_host;
    proxy_set_header X-FORWARDED_PROTO $scheme;
    proxy_redirect off;
    
    if ($request_uri ~* "\.(ico|css|js|gif|jpe?g|png)\?[0-9]+$") {
      access_log off;
      add_header Cache-Control public;
      expires max;
      break;
    }
    
    if (!-f $request_filename) {
      proxy_pass http://escamboapp;
      break;
    }
  }

  error_page 500 502 503 504 /500.html;
  location = /500.html {
    root /var/www/escamboapp/current/public;
  }
  
  error_page 404 /404.html;
  location = /404.html {
    root /var/www/escamboapp/current/public;
  }
}
```

```
su root

vim /etc/nginx/sites-enabled/default

sudo nginx -t
```
**Reiniciar o servidor Nginx**
```
sudo service --status-all
sudo service nginx restart
sudo service nginx status
```
![](https://i.imgur.com/fk6VBPC.png)

Já pode conferir acessando via browser o domínio, e uma mensagem será exibida:

![Captura de tela 2018-11-20 15.06.38.png](https://bitbucket.org/repo/5qreX97/images/1707654056-Captura%20de%20tela%202018-11-20%2015.06.38.png)


## 23 - Adicionando e Configurando o Unicorn ##

O Nginx responderá a requisição da web e devido à configuração realizada em /etc/nginx/sites-enabled/default fará uso do servidor de aplicação Unicorn. Agora é preciso habilitar ao Unicorn responder à requisição do Nginx.

**Unicorn**

https://bogomips.org/unicorn/

**unicorn gem**

https://github.com/defunkt/unicorn

**Unicorn + Capistrano**

Atualizar o *gemfile* e executar os comandos *bundle*: 
```
group :production do
gem "unicorn"
end

group :development do
gem "capistrano3-unicorn"
end

bundle install
bundle exec cap -T (mostra as tarefas disponíveis do Capistrano)
```

Ao verificar as tarefas do Capistrano, não iremos encontrar a relacionada ao Unicorn. Para ativá-las é preciso configurar o *Capfile*:
```
require 'capistrano3/unicorn'
```

**Fluxos do Capistrano**

Fluxos são as etapas que o Capistrano realiza ao fazer o deploy da aplicação para o servidor (*cap production deploy*). E durante estas etapas pode-se iniciar alguma tarefa adicional desejada:

http://capistranorb.com/documentation/getting-started/flow/

Por isso, vamos realizar uma tarefa (*task*) em *config/deploy.rb* para ser executada durante esta execução:
```
after 'deploy:publishing', 'deploy:restart'
namespace :deploy do
 task :restart do
  invoke 'unicorn:stop'
  invoke 'unicorn:start'
 end
end
```

Criar e configurar o *config/unicorn/production.rb* usando o Gist do Jackson Pires:

https://gist.github.com/jacksonpires/9a6bf6b29a446881fd6fe6e5309cd08e

```
root = "/var/www/escamboapp/current"
working_directory root

pid "#{root}/tmp/pids/unicorn.pid"

stderr_path "#{root}/log/unicorn.log"
stdout_path "#{root}/log/unicorn.log"

worker_processes 4
timeout 30
preload_app true

listen '/tmp/escamboapp.sock', backlog: 64
```

Fazer um novo deploy
```
git add .
git commit -m "Configurando o Unicorn."
git push origin master
bundle exec cap production deploy
```

**Comandos úteis**
```
sudo service nginx restart
cap production unicorn:stop
cap production unicorn:start
```


## 24 - Corrigindo erros da aplicação ##

**Logs**

* NGINX /var/log/nginx
* Unicorn /<app>/log/unicorn.log
* Aplicação /<app>/log/production.log

**Visualizar Logs**
```
cat /var/log/nginx/error.log
tail -f /<app>/log/unicorn.log
```

**MySQL**

A A aplicação está configurada pra usar a função *RANDOM()* do SQLite, mas esta função no MySQL é a *RAND()*, provocando erro ao acessar a Home.
```
RAND()
```

Corrigimos alterando o *ad.rb*:
```
scope :random, ->(quantity) {
    if Rails.env.production?
      limit(quantity).order("RAND()") # MySQL
    else
      limit(quantity).order("RANDOM()") # SQLite
     end
   }
```

Fazer um novo deploy
```
git add .
git commit -m "Configurando o Unicorn."
git push origin master
bundle exec cap production deploy
```

**RatyRate**

Existe problemas com a gem *ratytrate*, e uma solução pode ser encontrada em:

https://github.com/wazery/ratyrate/issues/42

## 25 - Configurando o envio de emails (Servidor) ##

O e-mail transacional surgiu como uma categoria de e-mail no final da década de 1990, quando os varejistas de comércio eletrônico começaram a enviar recibos de compra e notificações de remessa por e-mail. Foi então consolidada como uma categoria de e-mail em 2003, quando a Lei CAN-SPAM isentou “mensagens transacionais ou de relacionamento” das regras e regulamentos de e-mails comerciais ou de marketing tradicionais.

Por isso, para evitar que as mensagens do servidor sejam identificadas como SPAM, iremos utilizar um serviço que forneça esta categoria de e-mail.

**Alternativas**

https://www.metachris.com/2016/03/free-transactional-email-services-the-best-alternativesto-mandrill/

**Mailgun**

https://www.mailgun.com/

Adicione um domínio ao mailgun, seguindo as orientações de configuração para o servidor da Digital Ocean (A, TXT, MX, CNAME).

## 26 - Configurando o envio de emails (Rails) ##

**Mailgun-Ruby**

https://github.com/mailgun/mailgun-ruby

**Gem Mailgun-Ruby**
```
group :production do
 gem 'mailgun-ruby', '~>1.1.4'
end

bundle
```

**config/secrets.yml (Server)**

A chave gerado no mailgun (API Key) deve ser configurada no nosso servidor, no arquivo config/secrets.yml:
```
production:
MAILGUN_SECRET_API_KEY: asdfasdfasdfasdf
```

**Crie o arquivo mailgun.rb**
```
config/initializers/mailgun.rb
```

**Coloque a configuração abaixo no mailgun.rb**
```
Mailgun.configure do |config|
 config.api_key = Rails.application.secrets.MAILGUN_SECRET...
end
```

**config/environments/production.rb**
```
# Devise Config
config.action_mailer.default_url_options = { host: 'escamboapp.com.br' }

# Mailgun Config
config.action_mailer.delivery_method = :mailgun
config.action_mailer.mailgun_settings = {
 api_key: Rails.application.secrets.MAILGUN_SECRET...,
 domain: 'mg.escamboapp.com.br',
}
```

**Faça um novo deploy**
```
git add .
git commit -m "Configurando o envio emails"
git push origin master

bundle exec cap production deploy
```

## 27 - Habilitando o HTTPS ##

Para proteger as informações existe o Certificado SSL (Secure Socket Layer), que criptografa os dados transmitidos entre o navegador e o servidor da web.

O certificado SSL é indispensável para o seu site ([Vantagens do Certificado SSL](https://www.ssl.net.br/blog/vantagens-do-certificado-ssl/?utm_source=Blog&utm_campaign=Primeiros%20passos%20com%20Certificado%20SSL%20(https)&utm_medium=Vantagens%20do%20certificado%20SSL)).

**Certificado Grátis**

https://letsencrypt.org/

https://certbot.eff.org

**Ajustando o UFW**

O firewall UFW está configura apenas para 'HTTP' e precisamos apagar esta regra e substituí-la pela 'FULL' que permite tanto 'HTTP' quanto 'HTTPS':
```
sudo ufw status
sudo ufw allow 'Nginx Full'
sudo ufw delete allow 'Nginx HTTP'
sudo ufw status
```

**Instale o LetsEncrypt**
Atualizamos o servidor e instalamos o LetsEncrypt:
```
sudo apt-get update
sudo apt-get -y install letsencrypt
```

**/etc/nginx/sites-enabled/default**

A configuração serve para verificar se o site está se comunicando com a autoridade certificadora, permitindo a chamada e indicando o caminho para a gravação de arquivos necessários para confirmação e autenticação do site:
```
location ~ /.well-known {
 allow all;
 root /var/www/escamboapp;
}
```

Finalizando com o reinicio do Nginx:
```
sudo nginx -t
sudo service nginx restart
```

**Iniciar o LetsEncrypt**
```
sudo letsencrypt certonly --webroot --webroot-path /var/www/escamboapp -d escamboapp.com.br -d www.escamboapp.com.br
```

**Digite o email e confirme**

![](https://i.imgur.com/52QLzom.png)

**Aceite os termos**

1[](https://i.imgur.com/yMoiFWV.png)

*PS: Atualmente a mensagem é via terminal, sem a interface acima…*

**Verifique**
```
ls /etc/letsencrypt/live/
```

**Diffie-Hellman group**

Esta aplicação permite uma encriptação mais segura, sendo um passo recomendado para ter um site mais seguro. Para habilitar, basta realizar o comando:
```
sudo openssl dhparam -out /etc/ssl/certs/dhparam.pem 2048
```

**/etc/nginx/sites-enabled/escamboapp**

Alterar a configuração do NGINX para habilitar os certificados criados usando o [Gist do Jackson Pires](https://gist.github.com/jacksonpires/69af12e70621fbf8ad76fdfd283e855a). Existe uma nova configuração que redireciona as chamadas da porta 80 (HTTP) para a porta 443 (SSL/HTTPS).
```
sudo nginx -t
sudo service nginx restart
```

**Renovação automática**

Por padrão o certificado gerado é preciso ser renovado por período, e para automatizar esta tarefa vamos utilizar o cron, escolhendo a opção desejada para abrir o arquivo de configuração no editor (o vim é a opção 3)
:
```
:~# crontab -e

no crontab for root - using an empty one

Select an editor.  To change later, run 'select-editor'.
  1. /bin/nano        <---- easiest
  2. /usr/bin/vim.basic
  3. /usr/bin/vim.tiny
  4. /bin/ed
```

E adicionar a configuração abaixo:
```
30 2 * * * /usr/bin/letsencrypt renew >> /var/log/le-renew.log
35 2 * * * /bin/systemctl reload nginx
```




😄