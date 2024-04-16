sym. datatype and/or parameter

is definition of a single data model schema.

## properties

### name
(unique) is coded name for the datatype. i.e. `user_id`, `user_profile`, `gender`, `created_timestamp`, etc.
A datatype name MUST uniquely defined for each document. 

### basis / basistype
Basis data type for the definition. i.e. `string`, `array`, `object`, or custom-defined `user_id`, `created_timestamp`, etc.

For example, 

```yaml
# sample type, named 'user_id'
user_id:
  basistype: uuid
  validation: (v) => ...
````

Will build up datatype hierarchy tree as:

- string
  - uuid
    - user_id

refer #inheritance

### origin / origintype
(derivative) is primary datatype for the definition. i.e. `boolean`, `string`, `array`, `object`. Not directly settable, derived by its basistype.
For instance, origin type of `user_id` will be `string`.


### items
For collective types (`array`, `object`) only.
Element-wise component restriction. For array-oriented types, `items` would contain available element item datatypes. But for object-oriented types, `items` would contain key-datatype pairs for its structure.

```yaml
# array of [user_id]
user_ids:
  basistype: array
  items: [user_id]
# instance contains [user_id]
user_profile:
  basistype: object
  items:
    - key: uid
      datatype: user_id
```


### description
Human-readable description for the datatype. Multiline text available, and the first line (Split at line break \n) will be a summary title.

### validation
Evaluatable js script form to validate certain data sample.
Will make up upstream-rulesets for a single datatype.

```yaml
json:
  # which inheritedly validates as "(v)=>isinstance(v, String) ? null : 'Not String'"
  basistype: string
  # ...
  validation: "(v)=>{try{ JSON.parse(v); return null; } catch(ex) { return false; }}"
```

### samples
Sample values to show upon document.
Multiline selectable, and it should meetup validation rules.


## inheritance

A datatype also followes [[instance composition rule]] of types, which essentially allows inheritance.
When it comes to preset types, i.e. `email`, `uri` inherits from `string`.

Inheritance among the properties would follow :
- [ ] `name` does NOT inherited since it is identification property
- [ ] `basistype` sets inheritance target, thus NOT inherited.
- [ ] `origin` does NOT inherited technically, BUT PRESERVED by hierarchical derivaiation
- [x] _`description`_ FOLLOWS inheritance rule
- [x] _`items`_ FOLLOWS inheritance rule
- [x] _`samples`_ FOLLOWS inheritance rule, but it will neglects does not meets validation rules.
- [ ] `validation` does NOT overrides, it rather multiplicates as cascading rulesets.

