# Issues with TMUX using aliases and conda:
[TMUX doesn't use bashrc](https://unix.stackexchange.com/questions/38402/aliases-and-tmux/38475#38475)  
Add this to .tmux.conf:  
  
`set-option -g default-command $SHELL`  
  
If using ssh, also add this to .bash_profile:  
`case $- in *i*) . ~/.bashrc;; esac`  

***

