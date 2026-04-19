vagrant up

ansible all -b -a "apt-get update"

ansible web -b -m apt -a "name=nginx state=present"

ansible web -b -m service -a "name=nginx state=started enabled=yes"

ansible web -b -a "sed -i 's/<h1>Welcome to nginx\!<\/h1>/<h1>Bienvenue au devsecops-dojo<\/h1>/g' /var/www/html/index.nginx-debian.html"

ansible db -b -m apt -a "name=mariadb-server state=present"

ansible db -b -m service -a "name=mariadb state=started enabled=yes"

ansible db -b -m blockinfile -a "path=/etc/mysql/mariadb.conf.d/50-server.cnf block='character-set-server  = utf8mb4\ncollation-server      = utf8mb4_general_ci' insertafter='# if use 4 bytes UTF-8, specify \[utf8mb4\]'"

ansible db -b -m service -a "name=mariadb state=restarted"

ansible web -b -m apt -a "name=nginx state=restarted"

ansible lb -b -m apt -a "name=haproxy state=present"

ansible lb -b -m service -a "name=haproxy state=started enabled=yes"

ansible lb -b -m copy -a "src=templates/haproxy.cfg dest=/etc/haproxy/haproxy.cfg owner=root group=root mode=0644"

ansible lb -b -m service -a "name=haproxy state=restarted"








