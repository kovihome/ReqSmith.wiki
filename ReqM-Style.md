# **Style**

The **`style`** ReqM element is used to describe the application's **appearance and design**. Essentially, it defines the styling elements of the application's **views**.

Design properties are defined using the `style` element:

```reqm
style StyleName from StyleSource {
   property
}
```

A style definition supports references to **external resources**, which may include:

* **Design guides** (in any interpretable format)
* **Standard design specifications** (CSS, SCSS, LESS, …)
* **UI frameworks** (Bootstrap, jQuery UI, …)

Example:

```reqm
style StyleFromResource {
   @Resource my-style.css
}
```

Every application may specify a **default style**, and ReqM allows doing this in multiple ways:

1. **Explicit default**
   The style element named **`DefaultStyle`** is treated as the default style.

2. **Using the `defaultStyle` attribute in the `application` element**
   This attribute contains the name of the style to be used as the default.
   This allows using styles from outside the current project (e.g., from *StdRepo*).

3. **Nameless style**
   A style element without a name is treated as the default style and is applied automatically to every view unless explicitly overridden.

If multiple default styles are defined, ReqSmith merges them.
If conflicting style properties occur, the following **priority order** applies:

1. `application.defaultStyle`
2. `DefaultStyle`
3. Nameless style

The default style is applied to any view that does **not** explicitly reference a style.

**Examples of the Default Style Definitions**

Application-level defaultStyle

```reqm
application MyApp {
    defaultStyle: MyDefaultStyle
}

style MyDefaultStyle {
    ...
}
```

DefaultStyle element

```reqm
style DefaultStyle {
    ...
}
```

Nameless default style

```reqm
style {
    ...
}
```


## **Style Properties**

Properties inside a `style` element serve **two purposes**:

1. They define general style attributes.
2. They define style attributes for specific **view layout elements**.
   In this case, the **property name corresponds to the layout element** itself.

Style properties may also have **their own attributes**. These typically describe the characteristics of a style component (e.g., `font`), where the attributes specify the details of that component.
```reqm
style StyleName {

    // general property definition
    generalProperty: propertyValue

    // style element definition
    styleElement {
        property: propertyValue
    }

    // view layout element style definition
    layoutElementName {
        styleElement {
            property: propertyValue
        }
    }
}
```

## Style references

Design can be applied to a specific **view** element using the **`@Style` feature**.
If you want to apply a specific style only to a particular **layout element**, you can do so inside the layout element using the **`style` property**.

Example

```reqm
view SampleView {
    @Style view-specific-style

    layout {
        text {
            style: layout-elem-specific-style
        }
    }
}

style view-specific-style {
    ...
}

style layout-elem-specific-style {
    ...
}
```

## Inline style definition

A layout element within a view may have its own **inline style definition**, without requiring a separate `style` element.

In this case, the `style` property of the layout element contains the style description specific to that element. The only restriction is that this inline `style` block may contain **only style element definitions**.

An inline style always **overrides** both:

* the style applied to the view via `@Style`, and
* the default style settings.

### **Example**

```reqm
view InlineStyledView {
    layout {
        text {
            style {
                font {
                    color: red
                }
            }
        }
    }
}
```

## Style elements

The following attributes can be used within a **style** definition:

| **Element Name** | **Description / Attributes**                                                                                                                        |
| ---------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| **background**   | • `image: ImageReference` <br> • `color: ColorType`                                                                                                 |
| **font**         | • `name` / `face` <br> • `size: SizeType` <br> • `spacing: SizeType`                                                                                |
| **text**         | • `color: ColorType` <br> • `format: TextFormat` <br> • `align: AlignType`                                                                          |
| **border**       | • `color: ColorType` <br> • `format: BorderFormat` <br> • `margin: SizeType` <br> • `padding: SizeType` <br> • `size: SizeType` |

### AlignType

### ColorType

### ImageReference

### SizeType

### TextFormat

### BorderFormat

### AlignType

`AlignType` is an enumeration type with the following values:

* **left** – left alignment
* **right** – right alignment
* **center** – centered text
* **justify** – stretched to full width

### ColorType

![Static Badge](https://img.shields.io/badge/TBD-red)

### ImageReference

`ImageReference` represents a reference to an image. It may refer to:

* a **project-local image file**,
* an **external image file**, or
* a **symbolic image name**.

**Project image file**

These are located inside the project, typically in the **resource** directory, preferably in an **art** folder.

**External image file**

An external image reference is a **URL**, which may point to any internet location.

**Symbolic name**

A symbolic name is an identifier that the current style generator can interpret as an image and generate a real image from it.

If the reference points to a **nonexistent image**, the application replaces it with a **default image**. This default image is then copied into the project’s resource folder under the original reference name.

### SizeType

`SizeType` is used to define dimensions. It can represent one- or two-dimensional sizes.

Valid formats:

* `<n><unit>`
* `<n>x<m><unit>`
* `h<n><unit>`
* `w<n><unit>`
* `h<n><unit>, w<m><unit>`

Where:

* `<n>` and `<m>` are integers
* `<unit>` is the measurement unit

Supported units:

* **px**, **mm**, **em**, **pt**

### TextFormat

A `TextFormat` style attribute may take the following values:

**Font slant**

* `italic`, `oblique` — defines the slope of the letters

**Font weight**

* `bold`, `bolder`, `lighter` — defines text thickness

**Font stretch**

* `ultra-condensed`, `extra-condensed`, `condensed`,
  `semi-condensed`, `semi-expanded`, `expanded`,
  `extra-expanded`, `ultra-expanded` — defines character width/stretch

**Capitalization**

* `small-caps`, `all-small-caps`,
  `petite-caps`, `all-petite-caps`,
  `unicase`, `titling-caps` — defines uppercase styling

**Text decoration**

* `line-through`, `underline` — strikethrough and underline

Multiple values may be listed **as a sequence**, but **only one value from each group** may be used.

### BorderFormat

A `BorderFormat` style attribute may take the following values:

**Border style**

* `solid`, `dotted`, `dashed`, `double`,
  `groove`, `ridge`, `inset`, `outset` — defines the border type

**Border corner rounding**

* `round`, `rounder`, `roundest` — defines corner roundness

Multiple values may be listed **as a sequence**, but **only one value from each group** may be used.

## Theme

![Static Badge](https://img.shields.io/badge/TBD-red)
