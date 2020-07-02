## Instalação do Flask em Ubuntu 20.4:

 <p>Para utilizar o Flask é necessário instalar o Python + PIP</p>
 <p>No Ubuntu o python 3.8.2 já é pré instalado. </p>
 <p>Para conferir a versão:</p>
<p>
<pre><code>python3 -V
</pre></code>
</p>

<p> Para instalar o pip </p>

<pre><code>sudo apt update
sudo apt -y upgrade
sudo apt install python3 pip
sudo apt install -y build-essential libssl-dev libffi-dev python3-dev
</pre></code>

<p> Para instalar e ativar o VirtualEnv </p>

<pre><code>sudo pip3 install virtualenv 
virtualenv env
source env/bin/activate</pre></code> 

<p>Para instalar o Flask</p>

<pre><code>
flask flask-sqlalchemy
</pre></code>