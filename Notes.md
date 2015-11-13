standalone database

http://hsqldb.org/doc/guide/ch01.html

c3p0

    compile(group: 'com.mchange', name: 'c3p0', version: '0.9.5.1')
    compile(group: 'com.mchange', name: 'mchange-commons-java', version: '0.2.10')

remove debug

            ch.qos.logback.classic.Logger mConfigLogger = (ch.qos.logback.classic.Logger) LoggerFactory.getLogger("com.mchange.v2.cfg.MConfig");
            ch.qos.logback.classic.Logger mLogLogger = (ch.qos.logback.classic.Logger) LoggerFactory.getLogger("com.mchange.v2.log.MLog");

            mConfigLogger.setLevel(ch.qos.logback.classic.Level.INFO);
            mLogLogger.setLevel(ch.qos.logback.classic.Level.INFO);

