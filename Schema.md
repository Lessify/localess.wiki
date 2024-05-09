The schema outlines the document types that editors are allowed to create within Content.

![Localess Schema](https://github.com/Lessify/localess/wiki/img/schema-animation.webp)

## Main Screen
In the side menu select **Schema**. For the first time you will land on empty page where you can start adding your schema.

![Schema Empty Screen](./img/schema/main-empty.png)

Here you can manage all your application schemas.

## Toolbar

![Schema Toolbar](./img/schema/toolbar.png)

In the Module Toolbar you can find one main buttons :

- **Add Schema** - add new Schema Entity.

## Add Schema

![Schema Add](./img/schema/add.png)

In the **Add Schema** form you can find the next fields :

- **Name** - Unique name used in generated JSON in APIs
- **Display Name** - Name exposed to user in UI.
- **Type** - A schema can be of two types :
  - **ROOT** - for document content.
  - **NODE** - for nested objects inside other schema.
  - **ENUM** - enumeration of static values.

## ROOT and NODE 

In the main Schema Screen, in the action section you will find pencil icon for **EDIT** action.

![Schema Edit](./img/schema/edit-root-node.png)

Here you can find next form fields :

- **Name** - Unique name used in generated JSON in APIs
- **Display Name** - Name exposed to user in UI.
- **Preview Field** - Filed that will appear in Schema overview in Content Editor.
- **Preview Image** - Image will appear on Schema mouse over in Content Editor.
- **Fields** - Fields definition that define Content shape.

A list of all schema kinds available :
- [Asset](Schema-Asset)
- [Assets](Schema-Assets)
- [Boolean](Schema-Boolean)
- [Color](Schema-Color)
- [Date](Schema-Date)
- [DateTime](Schema-DateTime)
- [Link](Schema-Link)
- [MarkDown](Schema-Markdown)
- [Number](Schema-Number)
- [Option](Schema-Option)
- [Options](Schema-Options)
- [Reference](Schema-Reference)
- [References](Schema-References)
- [Schema](Schema-Schema)
- [Schemas](Schema-Schemas)
- [Text](Schema-Text)
- [TextArea](Schema-TextArea)

## ENUM

In the main Schema Screen, in the action section you will find pencil icon for **EDIT** action.

![Schema Edit](./img/schema/edit-enum.png)

Here you can find next form fields :

- **Name** - Unique name used in generated JSON in APIs
- **Display Name** - Name exposed to user in UI.
- **Values** - Values for enumerations with Name and Values. Names will be used in UI and values in REST JSON.
