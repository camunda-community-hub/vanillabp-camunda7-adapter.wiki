Camunda ships web applications for looking into a running engine: **Cockpit** shows instances and incidents,
**Tasklist** the user tasks, **Admin** users and authorizations. An extra module serves them against the engines
VanillaBP built:

```xml
<dependency>
  <groupId>org.camunda.community.vanillabp</groupId>
  <artifactId>camunda7-adapter-spring-boot-webapps</artifactId>
  <version>2.0.0</version>
</dependency>
```

That is the entire setup. The applications are served at **`/camunda`**, and every engine VanillaBP built for a
`camunda7` adapter id is offered there. **Spring Boot only**, see [Deviations](Deviations#quarkus-no-cockpit-tasklist-and-admin).

Camunda's own engine auto-configuration is switched off by this module (`camunda.bpm.enabled` defaults to `false`
here), because VanillaBP owns the engines. Setting the property to `true` fails the start with a message saying so.

1. [The engine name is part of the URL](#the-engine-name-is-part-of-the-url)<br>
   Which engine a URL addresses when several adapter ids are configured.
1. [Logging in](#logging-in)<br>
   What the module does about users and authorizations, and what it leaves to you.
1. [Configuration keys](#configuration-keys)<br>
   The keys this module reads.

## The engine name is part of the URL

VanillaBP names an engine after its adapter id, so an application with the id `camunda7` reaches Cockpit at

```
http://localhost:8080/camunda/app/cockpit/vanillabp-camunda7-camunda7/
```

Nobody has to type that. `/camunda` redirects into the right application of the right engine, and with several
adapter ids all of them appear in the engine switcher of the web applications, which is what a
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
users, through Camunda's identity service, an LDAP plugin or a custom identity provider.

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
