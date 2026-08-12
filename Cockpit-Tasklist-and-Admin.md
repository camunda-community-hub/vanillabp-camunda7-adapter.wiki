# Cockpit, Tasklist and Admin

Camunda ships web applications for looking into a running engine: **Cockpit** shows instances and incidents,
**Tasklist** the user tasks, **Admin** users and authorizations. They normally arrive with Camunda's own Spring
Boot starter, which brings an engine along - and VanillaBP builds and owns the engines. An extra module bridges
that:

```xml
<dependency>
  <groupId>org.camunda.community.vanillabp</groupId>
  <artifactId>camunda7-adapter-spring-boot-webapps</artifactId>
  <version>2.0.0-SNAPSHOT</version>
</dependency>
```

That is the entire setup. The applications are served at **`/camunda`**, and every engine VanillaBP built for a
`camunda7` adapter id is offered there.

**Spring Boot only.** The web applications are a servlet application built on Spring; there is no Quarkus
equivalent, and this module is not usable on Quarkus.

## The engine name is part of the URL

VanillaBP names an engine after its adapter id, so an application with the id `camunda7` reaches Cockpit at

```
http://localhost:8080/camunda/app/cockpit/vanillabp-camunda7-camunda7/
```

Nobody has to type that. `/camunda` redirects into the right application of the right engine, and with several
adapter ids all of them appear in the engine switcher of the web applications - which is what a
[BPMS migration](https://github.com/vanillabp/adapter-platform-integration/wiki/BPMS-migration) with two engines
looks like from the outside.

## Logging in

The web applications need a user, and without a member of the group `camunda-admin` they open their setup wizard
instead of a login. An application that has no identity provider yet can have one created from configuration:

```yaml
vanillabp:
  adapters:
    camunda7:
      webapps:
        admin-user:
          id: demo
          password: demo
          first-name: Demo
          last-name: User
```

The user is created on the first start if it does not exist, is made a member of `camunda-admin`, and that group
is granted every permission on everything the engine knows. A startup line says so, because a user with full
permissions should not be a surprise later.

Leave `admin-user` out and this module creates nobody. That is the setup for an application which manages its own
users - through Camunda's identity service, an LDAP plugin or a custom identity provider.

## Configuration keys

All of them live under the adapter id, like every other setting of an adapter instance:

|                            Key                            |  Default   |                                Meaning                                 |
|-----------------------------------------------------------|------------|------------------------------------------------------------------------|
| `vanillabp.adapters.<id>.webapps.enabled`                 | `true`     | Whether this engine is served by the web applications                  |
| `vanillabp.adapters.<id>.webapps.admin-user.id`           | none       | The administrator to create on startup; without it none is created     |
| `vanillabp.adapters.<id>.webapps.admin-user.password`     | none       | Its password. Required as soon as an id is given, and it is never logged |
| `vanillabp.adapters.<id>.webapps.admin-user.first-name`   | none       | Shown in the web applications                                          |
| `vanillabp.adapters.<id>.webapps.admin-user.last-name`    | none       | Shown in the web applications                                          |
| `vanillabp.adapters.<id>.webapps.admin-user.email`        | none       | Shown in the web applications                                          |

## What this module does behind the scenes

Two things, and both exist because the web applications were built for Camunda's own Spring Boot setup:

1. **Camunda's engine auto-configuration is switched off** (`camunda.bpm.enabled` defaults to `false` here). It
   builds a process engine unconditionally, so an application would run two engines on one datasource, and the
   second one's job executor would acquire the jobs of the first. Setting the property to `true` fails the start
   with a message saying this. The engine is configured at `vanillabp.adapters.<id>.*`, see
   [Configuration](Configuration).
2. **VanillaBP's engines are registered with the runtime container**, because that is where the web applications
   look for engines rather than in the Spring context. When the application stops they are removed again.

Neither is something an application has to know about, but both explain what happens if Camunda's own
documentation is followed instead.
