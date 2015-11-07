Welcome to the System_environment wiki!

To custom the PROMPT (PS1):

PS1='\[\e[1;32m\]\u@\[\e[m\]\[\e[1;35m\]\W\[\e[m\] \[\e[1;32m\]\$\[\e[m\] \[\e[1;30m\]'

Green user(\[\e[1;32m\]\u)+@
Pink actual directory ([\e[1;35m\]\W)
Green symbol $ (\[\e[1;32m\]\$)
Black text (\[\e[1;30m\])
start coloring: \[\e[color\], end coloring: \[\e[m\]

To keep for all the new open terminals, edit /etc/bashrc and /Users/NancyOnt/.profile file

\# Custom terminal enviromental

export CLICOLOR=1
export LSCOLORS=GxFxCxDxBxegedabagaced
export PS1='\[\e[1;32m\]\u@\[\e[m\]\[\e[1;35m\]\W\[\e[m\] \[\e[1;32m\]\$\[\e[m\] \[\e[1;30m\]'

