
# Application

The `application` element is used to describe information related to the entire application. In addition to basic data, this is where specific **modules** or **domains** that should be used within the application can be specified. However, these do not refer to the actual implementation.

General Structure of the `application` element:

```reqm
application ApplicationName from ApplicationType {
    @Feature
    property
    ...
}
```

**ApplicationName** – The name of the application, which may optionally include a domain name. If no domain name is specified, the default domain is applied.

**ApplicationType** – The type of application, which defines its fundamental characteristics. The possible application types are specified in the **ReqSmith::Repository**. More details about these types see [Application Types](#).

The `application` description may also include **features** and **properties**. The general application properties are as follows:

| Property     | Description                                                   |
|--------------|---------------------------------------------------------------|
| title        | Short description of the application                          |
| version      | Application version number                                    |
| description  | Long description of the application                           |
| domains      | List of dependent domains                                     |
| dependencies | List of dependent frameworks and modules                      |
| events       | List of application level events                              |
| generator    | ID of the implementation generator                            |
| defaultStyle | Name of the [default style](./ReqM-Style) for the application |
| defaultTemplate | Name of the default view template for the application         |

An application can contain only **one** `application` element. 
However, if the application's properties need to be specified in multiple locations, it is possible to define **multiple** `application` elements. 
In this case, their **ApplicationName** must be the same or omitted. During the **ReqM model processing**, these elements will be **merged** under the common name.

Example:

in app.reqm

```reqm
application MyApp {
    description: 'this is my application'
}
```

in other.reqm
```reqm
application {
    version: 1.0.0
}
```

## Application types

The **ReqSmith::StdRepo** provides several application types, which can be used as a source reference (from tag) in the application definition.

These predefined application types are:

| Application type       | Description                                                 |
|------------------------|-------------------------------------------------------------|
| CommandLineApplication | Simple command line application with basic OS functionality |
| WebApplication         | Web application with database backend                       |

More application type intended to specify in the future versions:
WebService, MobilApplication, DesktopApplication, EmbeddedApplication, AIApplication, MultiplatformApplication


## Application events

The `application` element handles events originating from the operating system.
These events may vary depending on the application type, but all application types must support the following event:

* **application-start:** `startApplication`

The definitions of application events are already included in the application-type specifications.
Therefore, they only need to be declared explicitly if you want to use an action name that differs from the default.

```reqm
application MyApp {
    events {
        applicationStart: my_start_action
    }
}

action my_start_action {
    ...
}
```
