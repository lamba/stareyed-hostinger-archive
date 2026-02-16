ssh root@82.180.132.28
	61.. (see xls on dropbox)
nginx
	sudo systemctl restart nginx
	config
		/etc/nginx/sites-enabled/stareyed.store.conf
	how /etc/nginx/sites-enabled/stareyed.store.conf get included
		/etc/nginx/nginx.conf has a line
			include /etc/nginx/modules-enabled/*.conf;
ssl certs
	/etc/nginx/ssl-certificates
ftp
	host sftp://82.180.132.28
	user root
	pwd 61..
	port 22
	explicitly go to /etc
magento
	root - have cd to it in 2 parts for some reason
		cd /home/user/htdocs/srv577014.hstgr.cloud 
		php bin/magento --version
			Magento CLI 2.4.7-p1
archive hostinger setup
	on local machine terminal
		cd /Users/lamba/Projects/Github/stareyed-hostinger-archive
		scp -r root@82.180.132.28:/etc/nginx/sites-enabled/stareyed.store.conf ./nginx
