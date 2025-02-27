# General syntax of ReqM elements

Generally an element of the ReqM language can be written in this syntax:

```reqm
element Element-name is Element-type from Element-source {
    @Features
    properties
}
```
The **_element_** is the type of the element. The ReqM language defines these element types:
application, module, actor, action, entity, class, view, style, feature.

**Element-name** is the name of the element. It is mandatory for all type of ReqM elements.

**Element-type** is the subtype of the element. It is optional, and not applicable for all ReqM element type.

**Element-source** is the name of an element fo same type, its properties will be merged into the defined element. It is optional.

In the definition block, delimited by { and }, there a properties and features, which are describe the element.
Every property and feature can be written in one line, or they can have own definition block for their own properties.

A **property** is an attribute or data of the element.

A **feature** represents meta-data for the element, and are used in special context.

Properties and features have similar syntax, which can be in simple or compound form. \
The simple form consists a property or feature name, following a semicolon (':') and the details. When the property or feature ha no any details, the semicolon is missing too.\
The compound form consists also a property or feature name, and a description block, delimited by { and }. This block can contain another properties or features.

```reqm
element Element-name is Element-type from Element-source {
    @VerySimpleFeature
    @SimpleFeature: description
    @CompoundFeature {
        propertyOfFeature: anyDetails
    }
    verySimpleProperty
    simpleProperty: description
    compoundPropety {
        @PropertyFeature
        subproperty
    }
}
```
