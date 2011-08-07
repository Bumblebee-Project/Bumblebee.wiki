In case of unexpected behavior, we ask you to aid us in debugging.

# Gather debugging information
In any case, include the version. If installed from the PPA, use `dpkg-query -W bumblebee nvidia-current`. Otherwise please post the output of `cat /etc/bumblebee`.
If possible, include the history of the installation:

    sed 's/), /)\n/g;/^Command/d' /var/log/apt/history.log | grep -E 'bumblebee|nvidia-current'

## issue: GL on the intel card is broken
Symptoms:

- Compositing is disabled
- Unity fails to work and falls back to Classic Mode (Ubuntu)
- OpenGL does not work
- Fan always on, maximum velocity 

Please supply the output of the commands:

    ls -l /usr/lib/xorg /usr/lib/xorg/extra-modules/ /usr/lib/xorg/x11-extra-modules/
    ls -l /etc/alternatives/*gl_conf /etc/ld.so.conf.d/*GL.conf /etc/alternatives/*xorg_extra_modules
    for i in /var/lib/dpkg/alternatives/*gl_conf;do update-alternatives --display ${i##*/};done
Please supply the contents of these files:

    /usr/lib/mesa/ld.so.conf
    /var/log/Xorg.0.log