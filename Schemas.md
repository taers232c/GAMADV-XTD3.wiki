# Schemas
- [API documentation](#api-documentation)
- [Definitions](#definitions)
- [Manage schemas](#manage-schemas)
- [Display schemas](#display-schemas)

## API documentation
* https://developers.google.com/admin-sdk/directory/v1/reference/schemas

## Definitions
```
<SchemaName> ::= <String>
<FieldName> ::= <String>
<SchemaNameList> ::= "<SchemaName>(,<SchemaName>)*"
<SchemaEntity> ::= <SchemaNameList> | <FileSelector> | <CSVkmdSelector>

<SchemaFieldDefinition> ::=
        field <FieldName> (type bool|date|double|email|int64|phone|string)
            [multivalued|multivalue] [indexed] [restricted]
            [range <Number> <Number>] endfield
```
## Manage schemas
```
gam create schema <SchemaName> <SchemaFieldDefinition>+
gam update schema|schemas <SchemaEntity> <SchemaFieldDefinition>* (deletefield <FieldName>)*
gam delete schema|schemas <SchemaEntity>
```

To create a field for your users pronouns you can use: 

```gam create schema pronouns field pronouns type string```

And to update a users custom field you can use:
```gam update <UserTypeEntity> pronouns.pronouns "they/them"```


## Display schemas
```
gam info schema|schemas <SchemaEntity>
gam show schema|schemas
gam print schema|schemas [todrive <ToDriveAttribute>*]
```
