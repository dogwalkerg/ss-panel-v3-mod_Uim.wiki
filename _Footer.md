https://github.com/marisn2017/donation_shell/blob/dev/sspanel.tar.gz

https://blog.67cc.cn/archives/commercial-version-of-oneclick-script-has-been-released.html




数据库名：mysqluseriexpc



cd /www/wwwroot/mysqluser.iexpcn.com

#安装依赖
php composer.phar install

伪静态

location / {
    try_files $uri /index.php$is_args$args;
}
location ~ \.php {
    try_files $uri =404;
    fastcgi_split_path_info ^(.+\.php)(/.+)$;
    include fastcgi_params;
    fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
    fastcgi_param SCRIPT_NAME $fastcgi_script_name;
    fastcgi_index index.php;
    fastcgi_pass 127.0.0.1:9000;
    # Or use php-cgi pass as you wish
    # fastcgi_pass unix:/tmp/php-cgi.sock;
}



chown -R root:root *
chmod -R 755 *
chown -R www:www storage


php xcat initQQWry            //下载IP解析库


php xcat initdownload         //下载ssr程式

  

按i 键复制下面的进取后输入qw回车

设置定时任务

执行 crontab -e命令, 按i添加以下四条

30 22 * * * php /www/wwwroot/mysqluser.iexpcn.com/xcat sendDiaryMail
0 0 * * * php -n /www/wwwroot/mysqluser.iexpcn.com/xcat dailyjob
*/1 * * * * php /www/wwwroot/mysqluser.iexpcn.com/xcat checkjob
*/1 * * * * php /www/wwwroot/mysqluser.iexpcn.com/xcat syncnode


编辑完按esc退出编辑模式，输入:wq保存退出   按ESC   退出编辑，再按wq保存。
