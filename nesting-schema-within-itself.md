To use a `self` class as a nested object use a text name of a class:

```python
class Person(marshmallow.Model):
    name = marshmallow.fields.String()
    friend = marshmallow.NestedModel("Person")

Person.load({"name": "John Doe", "friend": {"name": "Jane Doe"}})
```