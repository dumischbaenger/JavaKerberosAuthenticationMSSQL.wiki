JavaKerberosAuthenticationMSSQL is a sample app that demonstrates how to connect to an MSSQL Server with Kerberos authentication with Java.


# Prerequisites

The first thing you have to ensure is that your MSSQL server is proper configured. In my case our data centre service missed to add the "validated write to service principal name" entitlement. So the server was not able to authenticate via Kerberos at all. See [this](https://mssqlwiki.com/2013/12/09/sql-server-connectivity-kerberos-authentication-and-sql-server-spn-service-principal-name-for-sql-server/) wiki for some common mistakes.

https://mssqlwiki.com/2013/12/09/sql-server-connectivity-kerberos-authentication-and-sql-server-spn-service-principal-name-for-sql-server/