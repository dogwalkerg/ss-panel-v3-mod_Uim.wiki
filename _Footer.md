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


cd /你的网站目录  例：cd /www/wwwroot/你的网站目录  
yum update
yum install git -y
git clone -b master https://github.com/dogwalkerg/ss-panel-v3-mod_Uim.git tmp && mv tmp/.git . && rm -rf tmp && git reset --hard
chown -R root:root *
chmod -R 755 *
chown -R www:www storage
php composer.phar install


移除防跨目录移除工具（LNMP用户）
该工具可以快速的移除防跨目录的限制

cd lnmp1.4/tools && ./remove_open_basedir_restriction.sh

开启SCANDIR（）函数（LNMP用户）
sed -i 's/,scandir//g' /usr/local/php/etc/php.ini

示例Nginx配置
location / {
    try_files $uri /index.php$is_args$args;
}
Apache重写配置示例
确保您.htaccess和index.php文件位于同一个公共可访问目录中。该.htaccess文件应包含以下代码：

<IfModule mod_rewrite.c>
RewriteEngine On
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule ^ index.php [QSA,L]
</IfModule>
确保启用Apache的mod_rewrite模块，并使用AllowOverride选项配置虚拟主机，以便.htaccess可以使用重写规则：

AllowOverride All
示例IIS重写配置
确保Web.config和index.php文件位于同一个公共可访问目录中。该Web.config文件应包含以下代码：

<?xml version="1.0" encoding="UTF-8"?>
<configuration>
    <system.webServer>
        <rewrite>
            <rules>
                <rule name="slim" patternSyntax="Wildcard">
                    <match url="*" />
                    <conditions>
                        <add input="{REQUEST_FILENAME}" matchType="IsFile" negate="true" />
                        <add input="{REQUEST_FILENAME}" matchType="IsDirectory" negate="true" />
                    </conditions>
                    <action type="Rewrite" url="index.php" />
                </rule>
            </rules>
        </rewrite>
    </system.webServer>
</configuration>
修改网站目录
/你的网站目录/public;
配置数据库
登陆数据库

mysql -u root -p                           // 这里需要输入密码
mysql>CREATE DATABASE database_name;       // 新建数据库
mysql>use database_name;                   // 选择数据库
mysql>source /网站目录/sql/glzjin_all.sql;  // 导入.sql文件

配置sspanel
cd /网站目录
cp config/.config.php.example config/.config.php
vi config/.config.php
lnmp restart
创建管理员并同步用户
php xcat createAdmin          //创建管理员
php xcat syncusers            //同步用户
php xcat initQQWry            //下载IP解析库
php xcat resetTraffic         //重置流量
php xcat initdownload         //下载ssr程式
设置定时任务
执行crontab -e命令，添加以下四条

30 22 * * * php /网站目录/xcat sendDiaryMail
0 0 * * * php -n /网站目录/xcat dailyjob
*/1 * * * * php /网站目录/xcat checkjob
*/1 * * * * php /网站目录/xcat syncnode
如果需要自动备份，可模仿以下两例，自行添加一条

例1：每20分钟备份1次（若间隔大于60分钟，看例2）：
*/20 * * * * php -n /网站目录/xcat backup

例2：每20小时备份1次（若间隔大于24小时，自行Google）：
0 */20 * * * php -n /网站目录/xcat backup
如果需要财务报表，可选添加以下三条

5 0 * * * php /网站目录/xcat sendFinanceMail_day
6 0 * * 0 php /网站目录/xcat sendFinanceMail_week
7 0 1 * * php /网站目录/xcat sendFinanceMail_month
如果需要检测被墙，添加以下一条

*/1 * * * * php /网站目录/xcat detectGFW
如果要用到半径，需要添加下面这三条

*/1 * * * * php /网站目录/xcat synclogin
*/1 * * * * php /网站目录/xcat syncvpn
*/1 * * * * php -n /网站目录/xcat syncnas

