# jakarta-persistence-applied-parent

The parent POM of the `*-persistence` projects of *Jakarta Persistence Applied*.

```
io.github.jinahya:jinahya-parent
└── io.github.jinahya:jakarta-persistence-applied-parent
    ├── db2-sample-database-persistence
    ├── heads-of-governments-persistence
    ├── mysql-sakila-persistence
    ├── oracle-sample-schemas-persistence
    ├── postgresql-demodb-persistence
    └── sqlserver-samples-persistence
```

## What it holds

What every project shares, and nothing a single one of them needs alone.

- **Properties:** the compiler releases (21 for main, 25 for test), the `persistence.*` properties the test
  `persistence.xml` files read, the metamodel generator, the surefire and failsafe versions.
- **`dependencyManagement`:** the bills of materials (`jakarta.jakartaee-bom`, `jinahyaee-bom-11`, `junit-bom`,
  `mockito-bom`, `slf4j-bom`, `jackson-bom`), the Jakarta EE 11 providers and implementations (not the JAXB runtime,
  which is Hibernate ORM's), the JDBC drivers, and the test libraries.
- **`pluginManagement`:** the plugin versions, with the JaCoCo executions and the failsafe configuration every project
  uses. The failsafe executions stay in each project's `failsafe` profile, so that no integration test runs without it.
- **`build/plugins`:** the enforcer rules: dependency convergence, Java 25, Maven 3.6.3, and existing profile ids.

A project keeps in its own POM what is its own: its provider and generation profiles, its `failsafe` profile, the
libraries only it uses (jOOQ, geolatte, bit-io, ...), and the configuration of the plugins it runs.

The versions follow `PROJECTS_VERSIONS.asciidoc` of the book's repository; change them there and here together.

## Using it

```xml
<parent>
  <groupId>io.github.jinahya</groupId>
  <artifactId>jakarta-persistence-applied-parent</artifactId>
  <version>0.0.1-SNAPSHOT</version>
</parent>
```

Install it first when a project is on its `-SNAPSHOT`:

```shell
./mvnw install
```

## License

[Apache License 2.0](LICENSE)
