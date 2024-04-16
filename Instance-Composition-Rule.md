Each API doc's document component has inherit - composition property.

## Inheritance

Upstream element's properties, excepts those for identification (i.e. **name** for the [[datatype]]) makes up the defaults of the downstream.

i.e. Overloading the inheritance
```yaml
datatypes:
  upstream:
    basistype: array
    items: #upstream element allows string, integer item types
      - string
      - integer
   downstream_1:
     basistype: upstream #properties inherits from "upsteram"
     # items property neglected, which results follows upstream.
```

However, when a property overrides the upstream, it followes nearest definition

i.e. Overriding the inheritance
```yaml
templates:
  - gets: # top most template that has GET /x/ property then response json
     request:
       method: GET 
       path: /x/
     response:
       mimetype: application/json
   - auth_gets: # authenticated gets template
      extends: gets # inherit from gets
      request:
        # method defaults "GET"
        path: /x/y/ #overriding the path as /x/ to /x/y/
        headers:
          Authentication: bearer_token # auth token
      # response defaults mimetype application/json
      response:
        headers:
          Authentication: bearer_token # auth token 
   - auth_z:
      extends: auth_gets
      request:
        path: /x/z/ # overriding the path /x/y/ to /x/z/
        # request header property defaults to contain
     # reponse properties also preserved: application/json with auth header
```

In API docs, multiple inheritance DOES NOT allowed.
i.e. 
```yaml
templates:
  gets:
    request:
      method: GET
  json:
    response:
      mimetype: application/json
  NO_MULTI:
    # NO WAY OF MULTIPLE INHERITANCE [gets, json] at once. extends property must pick one
```




## Composition

An [[entity]], however, can be composed with multiple [[template]]s.

```yaml
entities:
  - template:
     # but this IS POSSIBLE.
     - gets
     - json
```

Which is to avoid property conflicts. When building an entity instance, it first run sequencial template generation as of "template" order.
That implies, same properties defined over multiple templates will override by sequencial order.

i.e.
```yaml
templates:
  upper:
    request:
      path: /x/
  lower:
    extends: upper
    request:
      path: /x/y
  another:
    request:
      method: GET
      path: /a/

entities:
   # This, will have default path /x/y with method GET
   - templates:
     - another
     - lower
   # But this, will have default path /z/ with method GET
   - templates:
     - lower
     - another
   # inherited property can also overrided explicit setting
   - templates:
     - lower
     - another
     request:
       path: /b/ # now the path will be "/b/" with the method "GET"
```

      
   
    