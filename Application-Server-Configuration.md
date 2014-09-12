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
            <module-option name="dsJndiName">java:jboss/datasources/storeDS</module-option>
            <module-option name="principalsQuery">SELECT pass FROM ST_USER WHERE login=?</module-option>
            <module-option name="rolesQuery">SELECT role, 'Roles' FROM ST_USER WHERE login=?</module-option>
        </login-module>
    </authentication>
</security-domain>
```