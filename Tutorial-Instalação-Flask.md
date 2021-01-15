## Installing Flask in Ubuntu 20.4:

 <p>To use FLASK it is necessary to install Python + PIP</p>
 <p>On ubuntu python 3.8.1 is already pre-installed</p>
 <p>If you want to check the Python version:</p>
<p>
<pre><code>python3 -V
</pre></code>
</p>

<p>To install the pip</p>

<pre><code>sudo apt update
sudo apt -y upgrade
sudo apt install python3 pip
sudo apt install -y build-essential libssl-dev libffi-dev python3-dev
</pre></code>

<p> To install and activate virtual-env </p>

<pre><code>sudo pip3 install virtualenv 
virtualenv env
source env/bin/activate</pre></code> 

<p>To install the flask</p>

<pre><code>flask flask-sqlalchemy
</pre></code>