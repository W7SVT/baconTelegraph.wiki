`cd ~/Downloads`

````
wsjtx_dl=$(curl -s https://physics.princeton.edu/pulsar/k1jt/wsjtx.html | \
    tac | \
    grep .tgz | \
    grep -v rc | \
    awk -F'"' '$0=$2'
)
````

````
wget https://www.physics.princeton.edu/pulsar/k1jt/$wsjtx_dl
mv $wsjtx_dl wsjtx-2.5.4.tar.gz 
tar -xvf wsjtx-2.5.4.tar.gz
cd wsjtx-2.5.4/
dh_make -e w7svt@icloud.com -f ../wsjtx-2.5.4.tar.gz 
dpkg-buildpackage -rfakeroot
````