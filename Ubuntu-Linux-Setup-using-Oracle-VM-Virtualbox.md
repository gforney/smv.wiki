* set sudo privileges 
1. su -
1. usermod -aG sudo username

* define ssh key for access to github
1. ssh-keygen -t rsa

* update ubuntu repos
1. sudo apt-get update

* install packages for FDS build 
1. sudo apt install gfortran openmpi-bin openmpi-doc libopenmpi-dev 

* install packages for smokeview build
1. sudo apt-get install freeglut3-dev mesa-utils libx11-dev libxmu-dev libxi-dev
1. sudo apt install clang-format
1. sudo apt install clang-tidy

* install slurm
1. sudo apt install slurm-wlm slurm-client munge

* install packages for building manuals
1. sudo apt install texlive texlive-latex-extra texlive-science

* install imagemagick for image comparison
1. sudo apt install imagemagick-6.q16

* install latest gh (command line version of git)
1. see https://github.com/cli/cli/blob/trunk/docs/install_linux.md for installing gh


