ORM support model exporting in two formats: JSON and XML through `ORM.JSONValue` 
and `ORM.XmlValue` respectively.

These methods come in two signature, a shallow export:
```vb
ORM.JSONValue As JSONItem
```

And a deep export:
```vb
ORM.JSONValue(pDatabase As Database) As JSONItem
```

Actually, a deep export is exactly like a shallow export since introspection can
get really touchy. You are free to use that coding space to export 
relationships.
