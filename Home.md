JavaKerberosAuthenticationMSSQL is a sample app that demonstrates how to connect to an MSSQL Server with Kerberos authentication with Java.


# Prerequisites

The first thing you have to ensure is that your MSSQL server is proper configured. In my case our data centre service missed to add the _"validated write to service principal name"_ entitlement. So the server was not able to authenticate via Kerberos at all. See [this](https://mssqlwiki.com/2013/12/09/sql-server-connectivity-kerberos-authentication-and-sql-server-spn-service-principal-name-for-sql-server/) wiki for some common mistakes.

# Driver versions

With MS JDBC driver version 6.2 there comes a different behaviour regarding JAAS. See [here](https://docs.microsoft.com/en-gb/sql/connect/jdbc/using-kerberos-integrated-authentication-to-connect-to-sql-server?view=sql-server-2017):

> [[images/jdbcV6_2_Change.png]]


# Authenticate completely via Java

## MS JDBC 6

The authentication procedure uses JAAS. That said you need a module configuration file and a `CallbackHandler`.

In my case I replaced the module configuration by the class `KerberosConfig`. The configuration name is fix _"SQLJDBCDriver"_.

To inform JAAS about my classes I set two system properties:

```
Security.setProperty("auth.login.defaultCallbackHandler", "de.dumischbaenger.kerberos.KerberosCallBackHandler");
Security.setProperty("login.configuration.provider", "de.dumischbaenger.kerberos.KerberosConfig");
```

As you can see in the log files JAAS uses both `KerberosCallBackHandler` and `KerberosConfig`. The configuration name is _"SQLJDBCDriver"_.

```
2018-10-08 12:59:54:720 +0200 [main] INFO KerberosConfig - AppConfigurationEntry with name SQLJDBCDriver gets used
2018-10-08 12:59:54:723 +0200 [main] INFO KerberosConfig - AppConfigurationEntry with name SQLJDBCDriver gets used
2018-10-08 12:59:54:727 +0200 [main] INFO KerberosCallBackHandler - NameCallback
2018-10-08 12:59:54:729 +0200 [main] INFO KerberosCallBackHandler - PasswordCallback
```

## MS JDBC 7

MS JDBC driver version 7 behaves slightly different. You can add the _user name_ and _password_ and _JaasConfigurationName_ to the connect string directly so the `KerberosCallBackHandler` class is not used any more. If you check the logs there is no message of `KerberosCallBackHandler`.

```
2018-10-09 07:10:59:736 +0200 [main] INFO KerberosConfig - AppConfigurationEntry with name JavaKerberos gets used
```

As you can see the JDBC driver uses the configuration name _JavaKerberos_ from the connect string.

