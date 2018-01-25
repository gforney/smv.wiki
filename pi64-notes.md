1. sudo apt-get update
2. sudo apt-get install vim
3. sudo apt-get install git
(clone fds/smokeview repos in the usual way)
4. sudo adduser gforney sudo (this allows gforney to use the sudo command )
5. apt-get install openssh-client (may already be installed)
6. apt-get install openssh-server
7. generate ssh key on pi64 using ssh-keygen -t rsa
8. add this ssh key to github
9. sudo apt-get install build-essential (this installs make and the gnu compilers)
10. sudo apt-get install openmpi-bin libopenmpi-dev
11. sudo apt-get install gfortran
