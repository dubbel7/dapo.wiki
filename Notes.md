standalone database

http://hsqldb.org/doc/guide/ch01.html

    <dependency>
        <groupId>org.hsqldb</groupId>
        <artifactId>hsqldb</artifactId>
        <version>2.3.3</version>
    </dependency>


***

c3p0

    <dependency>
        <groupId>com.mchange</groupId>
        <artifactId>c3p0</artifactId>
        <version>0.9.5.1</version>
    </dependency>
    <dependency>
        <groupId>com.mchange</groupId>
        <artifactId>mchange-commons-java</artifactId>
        <version>0.2.10</version>
</dependency>


ComboPooledDataSource ods  = new ComboPooledDataSource();
    ods.setDriverClass("org.hsqldb.jdbcDriver");
    ods.setJdbcUrl(url);
    ods.setUser("sa");
    ods.setPassword("");



remove debug

            ch.qos.logback.classic.Logger mConfigLogger = (ch.qos.logback.classic.Logger) LoggerFactory.getLogger("com.mchange.v2.cfg.MConfig");
            ch.qos.logback.classic.Logger mLogLogger = (ch.qos.logback.classic.Logger) LoggerFactory.getLogger("com.mchange.v2.log.MLog");

            mConfigLogger.setLevel(ch.qos.logback.classic.Level.INFO);
            mLogLogger.setLevel(ch.qos.logback.classic.Level.INFO);

***

**spring jdbc**

    <dependency>
        <groupId>org.springframework</groupId>
        <artifactId>spring-jdbc</artifactId>
        <version>4.2.2.RELEASE</version>
    </dependency>


    JdbcTemplate jdbcTemplateObject = new JdbcTemplate(dataSource);