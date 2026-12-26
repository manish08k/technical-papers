
## 1. What is `on_delete=models.CASCADE`?

`on_delete` specifies what Django should do with objects referencing another object when that referenced object is deleted. It is required for `ForeignKey` and `OneToOneField`.

```python
from django.db import models

class Author(models.Model):
    name = models.CharField(max_length=100)

class Book(models.Model):
    title = models.CharField(max_length=200)
    author = models.ForeignKey(Author, on_delete=models.CASCADE)
```

If an author is deleted, Django also deletes all books referencing that author. Deleting a book does not delete its author. Cascading may continue through further relationships.

```python
Author.objects.filter(pk=1).delete()
```

Django implements this behavior through its deletion machinery; `on_delete` does not itself create a database-level SQL `ON DELETE CASCADE` constraint. Related models' overridden `delete()` methods are not called during cascading, although deletion signals are sent.

### Available deletion policies

| Policy | Behavior |
|---|---|
| `CASCADE` | Deletes referencing objects. |
| `PROTECT` | Prevents deletion by raising `ProtectedError`. |
| `RESTRICT` | Raises `RestrictedError`, except when the referencing object is also being deleted through a qualifying cascade in the same operation. |
| `SET_NULL` | Sets the reference to NULL; requires `null=True`. |
| `SET_DEFAULT` | Sets the reference to the field's default; requires a default. |
| `SET(value)` | Sets the reference to a supplied value or the result of a callable. |
| `DO_NOTHING` | Django takes no action; database constraints may raise `IntegrityError`. |

Use CASCADE for dependent objects, PROTECT for records that must retain their reference, and SET_NULL for optional relationships whose records should survive deletion.

## 2. Django model fields

A field describes a model attribute, its database representation, conversion behavior, and validation rules.

### Common field types

| Field | Purpose |
|---|---|
| `AutoField`, `BigAutoField`, `SmallAutoField` | Automatically generated integer identifiers. |
| `CharField` | Short strings, usually with `max_length`. |
| `TextField` | Long text. |
| `IntegerField`, `BigIntegerField`, `SmallIntegerField` | Whole numbers. |
| `PositiveIntegerField`, `PositiveSmallIntegerField`, `PositiveBigIntegerField` | Nonnegative integers. |
| `FloatField` | Floating-point numbers. |
| `DecimalField` | Fixed-precision decimals, suitable for money. |
| `BooleanField` | True or false. |
| `DateField` | Calendar date. |
| `DateTimeField` | Date and time. |
| `TimeField` | Time of day. |
| `DurationField` | Time interval. |
| `EmailField` | Email address with format validation. |
| `URLField` | URL with format validation. |
| `SlugField` | URL-friendly identifier. |
| `UUIDField` | Universally unique identifier. |
| `GenericIPAddressField` | IPv4 or IPv6 address. |
| `JSONField` | JSON-compatible structured data. |
| `BinaryField` | Raw binary data. |
| `FileField` | Reference to an uploaded file in storage. |
| `ImageField` | Image file reference with image validation; requires Pillow. |
| `FilePathField` | Path selected from a filesystem directory. |
| `ForeignKey` | Many-to-one relationship. |
| `OneToOneField` | One-to-one relationship. |
| `ManyToManyField` | Many-to-many relationship through an intermediary table. |

### Common field options

| Option | Meaning |
|---|---|
| `null=True` | Allows database NULL. |
| `blank=True` | Allows empty values during validation. |
| `default` | Default value or callable. |
| `unique=True` | Enforces uniqueness. |
| `primary_key=True` | Identifies the primary key. |
| `db_index=True` | Requests a database index. |
| `choices` | Restricts values during model/form validation and supplies display labels. |
| `validators` | Additional validation callables. |
| `help_text` | Descriptive text for forms. |
| `editable=False` | Excludes the field from ordinary model forms. |
| `verbose_name` | Human-readable field name. |
| `related_name` | Name of the reverse relationship. |
| `max_length` | Maximum length for applicable fields. |
| `auto_now_add` | Sets date/time when first created. |
| `auto_now` | Updates date/time on model save, subject to save options; not on QuerySet.update(). |

`null` concerns database storage; `blank` concerns validation. For optional string fields, generally use `blank=True` without `null=True` to avoid two representations of empty text.

```python
class Product(models.Model):
    name = models.CharField(max_length=100)
    description = models.TextField(blank=True)
    price = models.DecimalField(max_digits=10, decimal_places=2)
    stock = models.PositiveIntegerField(default=0)
    active = models.BooleanField(default=True)
    metadata = models.JSONField(default=dict, blank=True)
    created_at = models.DateTimeField(auto_now_add=True)
```

Use `default=dict` rather than `default={}` for mutable defaults. After changing model definitions, run `python manage.py makemigrations` and `python manage.py migrate`.

## 3. Django validators

A validator is a callable that receives a value and raises `ValidationError` if the value is invalid. Validators can be reused across model fields and form fields.

| Validator | Purpose |
|---|---|
| `MinValueValidator` / `MaxValueValidator` | Numeric or comparable value bounds. |
| `MinLengthValidator` / `MaxLengthValidator` | Length bounds. |
| `RegexValidator` | Regular-expression matching. |
| `EmailValidator` / `validate_email` | Email format. |
| `URLValidator` | URL format. |
| `DecimalValidator` | Decimal digit and precision limits. |
| `FileExtensionValidator` | Allowed filename extensions; does not verify actual file contents. |
| `validate_image_file_extension` | Supported image filename extensions. |
| `validate_slug` / `validate_unicode_slug` | Slug format. |
| `validate_ipv4_address` / `validate_ipv6_address` / `validate_ipv46_address` | IP address format. |
| `validate_comma_separated_integer_list` | Comma-separated integer format. |
| `ProhibitNullCharactersValidator` | Rejects null characters. |

```python
from django.core.validators import MinValueValidator, MaxValueValidator, RegexValidator
from django.db import models

class Student(models.Model):
    age = models.IntegerField(validators=[MinValueValidator(18), MaxValueValidator(100)])
    roll_number = models.CharField(max_length=10, validators=[RegexValidator(r'^[A-Z0-9]+$')])
    email = models.EmailField(unique=True)
```

### Custom validator

```python
from django.core.exceptions import ValidationError

def validate_even(value):
    if value % 2 != 0:
        raise ValidationError('Value must be even.', code='not_even')

class Example(models.Model):
    number = models.IntegerField(validators=[validate_even])
```

### When validation runs

Model forms validate included model fields. Calling `instance.full_clean()` explicitly runs model validation. Calling `save()` or `objects.create()` does **not** automatically run `full_clean()`.

```python
student = Student(age=16, roll_number='ABC123', email='student@example.com')
student.full_clean()  # Raises ValidationError
student.save()        # Reached only if validation succeeds
```

For rules that must hold even when application validation is bypassed, use appropriate database constraints such as `UniqueConstraint` and `CheckConstraint`. Use `Model.clean()` for cross-field validation. Format validation alone does not establish that an email exists, a URL is safe to fetch, or a file is harmless.

## 4. Python module vs Python class

A **module** is an importable unit of Python code, commonly a `.py` file. It can contain functions, variables, classes and executable statements. A **class** defines a type and groups behavior and data; instances are objects created from that class.

```python
# calculator.py (module)
PI = 3.14159

def add(a, b):
    return a + b

class Calculator:
    def multiply(self, a, b):
        return a * b
```

```python
import calculator
from calculator import Calculator

print(calculator.add(2, 3))  # 5
obj = Calculator()
print(obj.multiply(2, 3))    # 6
```

| Feature | Module | Class |
|---|---|---|
| Purpose | Organize and reuse code | Define a type and its behavior |
| Creation | Importable source or other module implementation | Usually `class` statement |
| Usage | `import calculator` | `Calculator()` to create an instance |
| Contents | Functions, classes, variables | Methods, class attributes, instance behavior |
| Inheritance | No ordinary class inheritance | Supports inheritance |
| State | Module-level namespace | Class-level and instance-level state |

In Django, `models.py` is a module, `Student` is a class, and `Student(age=20)` is an instance. `django.db.models` is a package/module namespace exposing classes such as `Model` and `CharField`.

A package organizes modules under a shared namespace; regular packages typically contain `__init__.py`, while namespace packages may not.
