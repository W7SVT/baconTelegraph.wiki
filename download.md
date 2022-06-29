wsjtx_dl=$(curl -s https://physics.princeton.edu/pulsar/k1jt/wsjtx.html | \
    tac | \
    grep armhf.deb | \
    grep -v rc | \
    awk -F'"' '$0=$2'
)