###############################jap配置############################
spring.jpa.database=h2
spring.jpa.hibernate.ddl-auto=update
spring.data.jpa.repositories.enabled=true
spring.jpa.database-platform=org.hibernate.dialect.H2Dialect
spring.jpa.generate-ddl=true
################################h2配置############################
#url有以下几种形式:
# jdbc:h2:E:*/database 会持久化到磁盘文件，但是是单连接
# jdbc:h2:tcp://IP/database 通过远程连接的方式
# jdbc:h2:mem:database 直接在内存中，程序只要重启就会消失
#spring.datasource.url=jdbc:h2:mem:h2test;MODE=MYSQL;DB_CLOSE_DELAY=-1;DATABASE_TO_UPPER=false;DB_CLOSE_ON_EXIT=FALSE;MVCC=true;
#spring.datasource.initialize=true
spring.datasource.driver-class-name=org.h2.Driver
spring.datasource.username=zbook
spring.datasource.password=zbook
#程序启动后会初始化这些脚本文件
spring.datasource.schema=classpath:db/**/schema.sql
spring.datasource.data=classpath:db/**/data.sql
spring.h2.console.settings.web-allow-others=true
spring.h2.console.path=/h2-console/h2test
spring.h2.console.enabled=true
spring.jpa.show-sql=true