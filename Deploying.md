The project uses maven and is set to be packaged as a war.

I developed and tested ColorDistance using java 8 on tomcat 7.

Hibernate should be set up to persist data using its hsqldb file option.

For an in-memory option, change
`<property name="hibernate.connection.url">jdbc:hsqldb:file:colorlisttest</property>   `
to
`<property name="hibernate.connection.url">jdbc:hsqldb:mem:colorlisttest</property>   `

One other property can come into play.
`<property name="hibernate.hbm2ddl.auto">update</property>`
When set to update, data persists as normally expected. (And schema changes are applied at run time. Bad in production.) When set to create, the entire schema is wiped and created from scratch at run time.