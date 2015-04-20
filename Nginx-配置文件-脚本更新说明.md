     1. 创建 zk 节点，如： /demo/confs/nginx ，然后在该节点下存入配置文件内容；
     2. 在 qconf/script 目录下，将 nginx_template.sh 文件复制一份出来并重新命名： cp nginx_template.sh demo#confs#nginx.sh
     3. 修改 demo#confs#nginx.sh 文件中的内容，比如将 nginx 的路径修改为自己机器上的路径； 
           nginx=/usr/local/nginx
           nginx_conf_path=$nginx/conf/nginx.conf
          同时，启动nginx的命令可能也不尽相同，比如修改为： sudo /sbin/service nginx restart