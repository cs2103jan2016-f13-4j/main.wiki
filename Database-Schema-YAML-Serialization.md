## General structure ##
A standard YAML Database schema file has the following layout:

```yaml
---
model_name_in_underscored_singular_form:
    field_name:
        type: data_type
        primary_key: boolean
        unique_key: boolean
        not_null: boolean
        default_value: value
        references: another_model_name(model_field)
    field_name:
        type: data_type
    primary_key: field_name # or [field1, field2] for composite key
    unique_key:
        - field_name
        - [field1, field2] # composite unique key
    foreign_key:
        - field_name: another_model_name(model_field)

# blank line above is required for readability
another_model_name:
    field_name:
...
```

## Sample schema ##
```yaml
---
todo:
    id:
        type: integer
        primary_key: true 
    task:
        type: string
        not_null: true
    category:
        type: string
        references: categories(name)

category:
    name:
        type: string
    color:
        type: string
    primary_key: name
    unique_key: color
...
```

## Gotchas ##

* **Never** use tabs to indent, it's outlawed. Use **4 spaces** to indent your YAML files
* Use `.yaml` file extension as far as you can
* Always begin a YAML file with `---` and end with `...`
* Use **singular** model/table names
* Foreign keys must have the same data type as the field it references
* Primary keys and Unique keys are automatically not null
* Integer primary keys auto-increments