AliSQL安装
==========

## 环境以及版本

OS： CentOS Linux 7 (Core) Linux 3.10.0-123.el7.x86_64

AliSQL： 5.6.32

[root@localhost ~]# cmake --version

cmake version 2.8.12.2 \
cmake： 2.8.12.2

[root@localhost ~]# gcc --version

gcc (GCC) 4.8.2 20140120 (Red Hat 4.8.2-16) \
gcc: 4.8.2


## 清理默认mariadb

rpm -ev mariadb-libs-5.5.35-3.el7.x86_64 --nodeps

## 依赖包安装

yum -y install ncurses-devel zlib zlib-devel cmake bison perl-Data-Dumper

注： 如无法访问外网 则需要通过rpm包安装 

unzip AliSQL依赖包.zip \
rpm -Uvh *.rpm


## 关闭hugepage

echo never > /sys/kernel/mm/transparent_hugepage/enabled \
echo "echo never > /sys/kernel/mm/transparent_hugepage/enabled" >> /etc/rc.local \
chmod +x /etc/rc.d/rc.local \
systemctl disable tuned

## 安装步骤

1. 复制AliSQL-5.6.32.zip

    cp AliSQL-5.6.32.zip /usr/local \
    cd /usr/local

2. 解压

    unzip AliSQL-5.6.32.zip

3. 重命名

    mv alibaba-AliSQL-cc84a09 mysql \
    cd mysql

4. 创建mysql用户组及用户

    groupadd mysql \
    useradd -g mysql mysql

5. cmake参数

     cmake                               \\ \
     -DCMAKE_BUILD_TYPE="Release"         \\ \
     -DCMAKE_INSTALL_PREFIX="/usr/local/mysql" \\ \
     -DWITH_EMBEDDED_SERVER=0             \\ \
     -DWITH_EXTRA_CHARSETS=all            \\ \
     -DWITH_MYISAM_STORAGE_ENGINE=1       \\ \
     -DWITH_INNOBASE_STORAGE_ENGINE=1     \\ \
     -DWITH_PARTITION_STORAGE_ENGINE=1    \\ \
     -DWITH_CSV_STORAGE_ENGINE=1          \\ \
     -DWITH_ARCHIVE_STORAGE_ENGINE=1      \\ \
     -DWITH_BLACKHOLE_STORAGE_ENGINE=1    \\ \
     -DWITH_FEDERATED_STORAGE_ENGINE=1    \\ \
     -DWITH_PERFSCHEMA_STORAGE_ENGINE=1   \\ \
     -DWITH_TOKUDB_STORAGE_ENGINE=1

6. 编译安装

    make -j4 && make install

7. 复制mysql配置文件

    cp /usr/local/mysql/support-files/my-default.cnf /etc/my.cnf

8. 以4核8G内存虚机为例配置文件见 [my.cnf.example](https://github.com/jwzhengtb/jwautodeploy/wiki/my.cnf.example)

9. 修改执行脚本权限

    chmod 755 scripts/mysql_install_db

10. 创建目录

    mkdir /usr/local/mysql/tmp \
    chown -R mysql:mysql /usr/local/mysql

11. 执行

    scripts/mysql_install_db --basedir=/usr/local/mysql --datadir=/usr/local/mysql/data --user=mysql

12. 复制服务脚本到系统

    cp /usr/local/mysql/support-files/mysql.server /etc/init.d/mysqld \
    chmod 755 /etc/init.d/mysqld \
    chkconfig mysqld on

13. 将mysql PATH添加到profile

    echo "export PATH=/usr/local/mysql/bin:$PATH" >> /etc/profile \
    source /etc/profile

14. 启动服务

    /etc/init.d/mysqld start

15. 查看服务状态

    /etc/init.d/mysqld status \
    如出现 SUCCESS! MySQL running 就表明服务已正常启动

16. 修改root登录密码， 这里为123456

    mysql>use mysql; //选择默认数据库mysql \
    mysql>update user set password=password('123456') where user = 'root'; 修改root密码 \
    mysql>GRANT ALL PRIVILEGES ON *.* TO 'root'@'%' IDENTIFIED BY '123456' WITH GRANT OPTION; \
    mysql>GRANT ALL PRIVILEGES ON *.* TO 'root'@'localhost' IDENTIFIED BY '123456' WITH GRANT OPTION; \
    mysql>flush privileges; \
    mysql>exit;

17. 关闭服务

    mysqladmin -uroot -p123456 -hlocalhost --protocol tcp shutdown
