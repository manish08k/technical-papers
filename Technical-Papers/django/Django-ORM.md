# Django ORM, Aggregations, Annotations, Migrations and Transactions

## 1. Using ORM queries in Django Shell

The Object-Relational Mapper (ORM) lets Python code interact with relational databases without manually writing SQL. Open the Django shell from the directory containing `manage.py`:

``` bash
python manage.py shell
```

The examples assume the following models in an app named `shop`:

``` python
from django.db import models

class Author(models.Model):
    name = models.CharField(max_length=100)

class Book(models.Model):
    author = models.ForeignKey(Author, on_delete=models.CASCADE,
                               related_name='books')
    title = models.CharField(max_length=200)
    price = models.DecimalField(max_digits=10, decimal_places=2)
    stock = models.PositiveIntegerField(default=0)
```

Create and apply migrations before running the examples.

``` python
from shop.models import Author, Book
from decimal import Decimal

author = Author.objects.create(name='Alice')
book = Book.objects.create(author=author, title='Python',
                           price=Decimal('500.00'), stock=10)
Book.objects.all()
Book.objects.filter(price__gte=300)
Book.objects.exclude(stock=0)
Book.objects.get(pk=book.pk)
Book.objects.order_by('-price')
Book.objects.values('title', 'price')
Book.objects.values_list('title', flat=True)
Book.objects.filter(author__name='Alice')
Book.objects.filter(stock__gt=0).count()
Book.objects.filter(stock=0).exists()
Book.objects.filter(pk=book.pk).update(stock=15)
# Destructive operation: Book.objects.filter(pk=book.pk).delete()
```

  -----------------------------------------------------------------------------------------------------------------
  Method                              Purpose
  ----------------------------------- -----------------------------------------------------------------------------
  `all()`                             Return a QuerySet of all rows

  `filter()`                          Return matching rows

  `get()`                             Return exactly one object; raises an exception for zero or multiple matches

  `exclude()`                         Exclude matching rows

  `create()`                          Insert and return an object

  `update()`                          Update matching rows and return their count

  `delete()`                          Delete matching rows, including applicable cascades

  `order_by()`                        Sort results

  `values()`                          Return dictionaries containing selected fields
  -----------------------------------------------------------------------------------------------------------------

Common lookups: `exact`, `iexact`, `contains`, `icontains`, `gt`, `gte`, `lt`, `lte`, `in`, `range`, `isnull`.

``` python
from django.db.models import Q, F
Book.objects.filter(Q(price__lt=300) | Q(stock__gt=10))
Book.objects.filter(stock__gt=0).update(stock=F('stock') - 1)
```

`Q` combines conditions with AND (`&`), OR (`|`) and NOT (`~`). `F` refers to database fields and enables database-side calculations.

QuerySets are generally lazy: constructing a filter does not immediately execute SQL. Iteration, `list()`, and certain other operations evaluate them. Methods such as `get()`, `count()`, `exists()` and `aggregate()` execute database operations immediately when needed.

Use `select_related('author')` for a foreign-key join and `prefetch_related('books')` on authors for separate queries that fetch related books efficiently. Both can prevent N+1 queries.

## 2. Turning ORM into SQL in Django Shell

``` python
qs = Book.objects.filter(price__gte=300).order_by('-price')
print(qs.query)
sql, params = qs.query.sql_with_params()
print(sql)
print(params)
```

Approximate SQL (actual quoting and placeholders depend on the database):

``` sql
SELECT id, author_id, title, price, stock
FROM shop_book
WHERE price >= 300
ORDER BY price DESC;
```

`str(qs.query)` is useful for inspection but is not guaranteed to produce executable, safely quoted SQL. `sql_with_params()` separates SQL from parameters.

To inspect actual executed queries, including queries from `aggregate()` or `update()`:

``` python
from django.db import connection
from django.test.utils import CaptureQueriesContext

with CaptureQueriesContext(connection) as captured:
    list(Book.objects.filter(stock__gt=0))
    Book.objects.count()

for query in captured.captured_queries:
    print(query['sql'], query['time'])
```

With `DEBUG=True`, `connection.queries` also records executed queries. Avoid enabling DEBUG in production. `qs.explain()` displays the database query plan on supported backends.

## 3. Aggregations

Aggregation summarizes multiple rows into a result, such as total, average, minimum or maximum.

``` python
from django.db.models import Count, Sum, Avg, Min, Max

Book.objects.aggregate(
    total_books=Count('id'),
    total_stock=Sum('stock'),
    average_price=Avg('price'),
    cheapest=Min('price'),
    costliest=Max('price'),
)
```

Equivalent SQL:

``` sql
SELECT COUNT(id), SUM(stock), AVG(price), MIN(price), MAX(price)
FROM shop_book;
```

`aggregate()` returns a dictionary, not a QuerySet. `Count` returns zero for an empty result; most other aggregates return `None` unless a supported default is supplied.

``` python
Book.objects.filter(stock__gt=0).aggregate(total=Sum('stock', default=0))
```

## 4. Annotations

An annotation adds a computed value to each result row or group.

``` python
from django.db.models import Count, Avg, F

authors = Author.objects.annotate(book_count=Count('books'))
for author in authors:
    print(author.name, author.book_count)

Book.objects.annotate(inventory_value=F('price') * F('stock'))
Author.objects.annotate(book_count=Count('books')).filter(book_count__gt=2)
Book.objects.values('author_id').annotate(avg_price=Avg('price'))
```

Approximate SQL for the author count:

``` sql
SELECT a.id, a.name, COUNT(b.id) AS book_count
FROM shop_author a
LEFT JOIN shop_book b ON b.author_id = a.id
GROUP BY a.id, a.name;
```

The left join includes authors with zero books. Filtering the aggregate count generally translates to `HAVING`. Filtering ordinary fields before annotation can change which rows are counted. The order of `filter()`, `values()` and `annotate()` matters.

  --------------------------------------------------------------------------------------
  Aggregation                               Annotation
  ----------------------------------------- --------------------------------------------
  `aggregate()`                             `annotate()`

  Summarizes the entire selected QuerySet   Adds a computed value to each row/group

  Returns a dictionary                      Returns a QuerySet

  Terminal operation                        Can be chained with other QuerySet methods
  --------------------------------------------------------------------------------------

Annotations do not automatically change the stored database schema or persist computed values. Multiple joins can inflate aggregate counts; use `Count(..., distinct=True)` when counting distinct related objects is appropriate.

## 5. Migration files

A migration is a version-controlled Python file describing changes to Django's model state and, usually, database schema. It allows development, testing and production databases to evolve consistently.

``` bash
python manage.py makemigrations
python manage.py migrate
python manage.py showmigrations
python manage.py sqlmigrate shop 0001
python manage.py migrate --plan
python manage.py makemigrations --check --dry-run
```

-   `makemigrations`: generates migration files from model changes.
-   `migrate`: applies pending migrations in dependency order.
-   `sqlmigrate`: displays SQL for a migration on the configured backend where applicable.
-   `showmigrations`: shows migration application status.

Example migration:

``` python
from django.db import migrations, models

class Migration(migrations.Migration):
    dependencies = [('shop', '0001_initial')]
    operations = [
        migrations.AddField(
            model_name='book', name='stock',
            field=models.PositiveIntegerField(default=0),
        ),
    ]
```

This example assumes `0001_initial` created Book without stock. Migration operations include `CreateModel`, `AddField`, `AlterField`, `RemoveField`, `AddIndex`, `RunPython` and `RunSQL`. Data migrations use historical models via `apps.get_model()`.

Django records applied migrations in the `django_migrations` table. Commit migration files to Git. Do not casually delete applied migrations or use `--fake`; these can cause schema and migration history to diverge. Back up production data before risky changes. Reversing a migration may destroy data or be unsupported.

## 6. SQL transactions (non-ORM concept)

A transaction is a logical unit of database work. It may contain several SQL statements that must succeed together.

Example: transfer 100 units between two accounts. Assume a transactional database and an accounts table with a nonnegative balance constraint.

``` sql
BEGIN;
UPDATE accounts SET balance = balance - 100
WHERE id = 1 AND balance >= 100;
-- Application must verify exactly one row was updated; otherwise ROLLBACK.
UPDATE accounts SET balance = balance + 100 WHERE id = 2;
-- Application must verify exactly one row was updated; otherwise ROLLBACK.
COMMIT;
```

On failure, issue `ROLLBACK` instead of committing. SQL syntax and transaction behavior vary by database.

### ACID properties

  -------------------------------------------------------------------------------------------------------------------
  Property                            Meaning
  ----------------------------------- -------------------------------------------------------------------------------
  Atomicity                           All operations in a transaction succeed together or are rolled back

  Consistency                         Transactions preserve applicable database constraints and invariants

  Isolation                           Concurrent transactions interact according to the isolation level

  Durability                          Committed changes survive failures under the database's durability guarantees
  -------------------------------------------------------------------------------------------------------------------

### Transaction commands

-   `BEGIN` / `START TRANSACTION`: start a transaction.
-   `COMMIT`: finalize changes.
-   `ROLLBACK`: undo uncommitted changes.
-   `SAVEPOINT`: create a point for partial rollback.
-   `ROLLBACK TO SAVEPOINT`: undo changes after a savepoint.

### Concurrency and isolation

Dirty reads read uncommitted changes. Non-repeatable reads occur when a row changes between reads. Phantom reads occur when the matching set of rows changes. Lost updates occur when concurrent writes overwrite each other's work.

Standard isolation levels: Read Uncommitted, Read Committed, Repeatable Read and Serializable. Exact guarantees vary by database implementation. Higher isolation can increase contention or require retries. Row locks, conditional updates and constraints can help preserve business invariants.

## 7. Atomic transactions in Django

Django normally uses autocommit: each query is committed independently unless a transaction is active. `transaction.atomic()` groups database operations into an all-or-nothing unit.

``` python
from django.db import transaction
from django.db.models import F
from shop.models import Book

@transaction.atomic
def transfer_stock(source_id, destination_id, quantity):
    if quantity <= 0 or source_id == destination_id:
        raise ValueError('Invalid transfer')
    changed = Book.objects.filter(
        pk=source_id, stock__gte=quantity
    ).update(stock=F('stock') - quantity)
    if changed != 1:
        raise ValueError('Insufficient stock or missing source')
    changed = Book.objects.filter(pk=destination_id).update(
        stock=F('stock') + quantity
    )
    if changed != 1:
        raise ValueError('Missing destination')
```

If an exception escapes the atomic block, Django rolls back its database changes. The conditional update prevents the source stock from going negative during concurrent decrements. Production systems may also need deadlock retries and further business constraints.

Context manager syntax:

``` python
with transaction.atomic():
    Author.objects.create(name='Bob')
    Author.objects.create(name='Carol')
```

Nested atomic blocks generally use savepoints. Successful inner blocks can still be rolled back if the outer transaction fails. Catch database exceptions outside the atomic block that should be rolled back:

``` python
from django.db import IntegrityError
try:
    with transaction.atomic():
        # Database writes go here.
        pass
except IntegrityError:
    print('Transaction rolled back')
```

`select_for_update()` can lock selected rows until transaction completion on supporting databases; it has no locking effect on SQLite. Use a consistent lock order to reduce deadlocks.

`transaction.on_commit(callback)` schedules a callback after a successful commit. This is useful for sending notifications or enqueueing background jobs only after data is committed. Database rollback does not undo external API calls, emails, files or changes to in-memory Python objects. `atomic()` applies to one database connection, not a distributed transaction across databases.

`ATOMIC_REQUESTS=True` wraps each view in a transaction for the configured database; middleware and streaming response generation are outside that transaction. Keep transactions short to reduce lock contention.

## Quick revision

  Concept              Key idea
  -------------------- -------------------------------------------
  ORM                  Python interface to relational data
  QuerySet             Lazy, chainable query representation
  `qs.query`           Inspect generated SQL
  Aggregation          Summary across selected rows
  Annotation           Computed value per row or group
  Migration            Version-controlled model/schema evolution
  Transaction          Logical unit of database operations
  Atomic transaction   All-or-nothing database changes

## Official references

-   [Django database queries](https://docs.djangoproject.com/en/4.0/topics/db/queries/)
-   [QuerySet API](https://docs.djangoproject.com/en/4.0/ref/models/querysets/)
-   [Aggregation](https://docs.djangoproject.com/en/4.0/topics/db/aggregation/)
-   [Migrations](https://docs.djangoproject.com/en/4.0/topics/migrations/)
-   [Transactions](https://docs.djangoproject.com/en/4.0/topics/db/transactions/)
-   [PostgreSQL transactions](https://www.postgresql.org/docs/current/tutorial-transactions.html)

Examples are illustrative and have not been executed against a live Django project. Django 4.0 is no longer supported; use a supported release for production.
