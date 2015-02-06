Welcome to the wishbox wiki!
<persistence-unit name="fancyfoods" transaction-type="JTA">
        <provider>org.apache.openjpa.persistence.PersistenceProviderImpl</provider>
        <jta-data-source>
            osgi:service/xafancyfoodsdb
        </jta-data-source>
        <non-jta-data-source>
            osgi:service/fancyfoodsdb
        </non-jta-data-source>

        <class>fancyfoods.persistence.FoodImpl</class>
        <class>fancyfoods.persistence.CustomerImpl</class>
        <exclude-unlisted-classes>true</exclude-unlisted-classes>
        <properties>
            <property name="openjpa.jdbc.SynchronizeMappings" value="buildSchema(ForeignKeys=true)"/>
            <property name="openjpa.Log" value="slf4j" />
            <property name="openjpa.RuntimeUnenhancedClasses" value="supported" />
            <property name="openjpa.jdbc.SynchronizeMappings" value="buildSchema"/>
        </properties>
    </persistence-unit>