_All changes to the configuration of the application server, here!_

# Datasource

insert into `standalone.xml` or `domain.xml`

```xml
<datasource jndi-name="java:jboss/datasources/storeDS" pool-name="storeDSPool" enabled="true">
    <connection-url>INSERT_URL</connection-url>
    <driver>INSERT_DRIVER</driver>
    <security>
        <user-name>INSERT_USERNAME</user-name>
        <password>INSERT_PASSWORD</password>
    </security>
</datasource>
```

# Security

currently the roles where stored in the same table (will be changed in future)

insert into `standalone.xml` or `domain.xml`

```xml
<security-domain name="store-policy">
    <authentication>
        <login-module code="Database" flag="required">
            <module-option name="dsJndiName" value="java:jboss/datasources/storeDS"/>
            <module-option name="principalsQuery" value="SELECT pass FROM ST_USER WHERE login=?"/>
            <module-option name="rolesQuery" value="SELECT role, 'Roles' FROM ST_USER WHERE login=?"/>
        </login-module>
    </authentication>
</security-domain>
```