
## 1. Settings file

`settings.py` is the central configuration module for a Django project. Django locates it using `DJANGO_SETTINGS_MODULE`.

| Setting                      | Purpose                                    |
|------------------------------|--------------------------------------------|
| `BASE_DIR`                   | Project base directory                     |
| `SECRET_KEY`                 | Cryptographic signing secret               |
| `DEBUG`                      | Enables development error details          |
| `ALLOWED_HOSTS`              | Permitted HTTP host names                  |
| `INSTALLED_APPS`             | Enabled Django applications                |
| `MIDDLEWARE`                 | Ordered request/response processing layers |
| `ROOT_URLCONF`               | Root URL routing module                    |
| `TEMPLATES`                  | Template engines and configuration         |
| `DATABASES`                  | Database connections                       |
| `WSGI_APPLICATION`           | WSGI application import path               |
| `AUTH_PASSWORD_VALIDATORS`   | Password validation rules                  |
| `LANGUAGE_CODE`, `TIME_ZONE` | Localization settings                      |
| `STATIC_URL`, `STATIC_ROOT`  | Static asset URL and collection directory  |
| `MEDIA_URL`, `MEDIA_ROOT`    | User-uploaded file configuration           |

### 1.1 What is SECRET_KEY?

A private, unpredictable string used by Django for cryptographic signing. It helps verify that signed data has not been altered. It is used in signed cookies, password-reset tokens and other signing operations. It is not the database password, does not encrypt all data, and is not the key used to hash user passwords.

Generate a key:

``` bash
python -c 'from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())'
```

Load it from the environment in production:

``` python
import os
SECRET_KEY = os.environ['DJANGO_SECRET_KEY']
```

Never commit production secrets to Git. Use a different key for each environment. If exposed, rotate it and investigate affected sessions and tokens. Django 4.1+ supports `SECRET_KEY_FALLBACKS` for planned rotation; do not retain a compromised key as a fallback.

### 1.2 Default Django applications

A standard `startproject` configuration enables six applications:

| Application                   | Purpose                                                     |
|-------------------------------|-------------------------------------------------------------|
| `django.contrib.admin`        | Administrative interface for managing registered models     |
| `django.contrib.auth`         | Users, groups, permissions and authentication               |
| `django.contrib.contenttypes` | Generic model identification and relationships              |
| `django.contrib.sessions`     | Session storage and management                              |
| `django.contrib.messages`     | Temporary feedback messages across requests                 |
| `django.contrib.staticfiles`  | Discovery and collection of CSS, JS and other static assets |

Other optional built-in applications include `django.contrib.sites` (multiple sites), `django.contrib.sitemaps` (XML sitemaps), `django.contrib.redirects` (stored redirects), `django.contrib.flatpages` (simple database-backed pages), `django.contrib.humanize` (readable formatting), `django.contrib.postgres` (PostgreSQL-specific features) and `django.contrib.gis` (geospatial functionality).

Third-party applications include Django REST Framework, django-allauth and django-cors-headers. These are not part of Django itself. You can also create your own apps:

``` bash
python manage.py startapp posts
```

Add `posts.apps.PostsConfig` to `INSTALLED_APPS` and run migrations when models require them.

## 2. Middleware

Middleware is a reusable processing layer around Django's request/response handling. It can inspect or modify requests, return a response early, or modify responses after a view executes.

``` text
Browser -> Middleware A -> Middleware B -> URL routing / View
Browser <- Middleware A <- Middleware B <- Response
```

Request processing follows the configured order; response processing unwinds in reverse. A middleware that returns early may prevent inner middleware and the view from executing.

### 2.1 Default middleware

| Middleware                                                | Function                                                                   |
|-----------------------------------------------------------|----------------------------------------------------------------------------|
| `django.middleware.security.SecurityMiddleware`           | Configurable HTTPS redirects, HSTS and security headers                    |
| `django.contrib.sessions.middleware.SessionMiddleware`    | Provides `request.session` and saves session changes                       |
| `django.middleware.common.CommonMiddleware`               | URL normalization, optional slash redirects and other common HTTP behavior |
| `django.middleware.csrf.CsrfViewMiddleware`               | Validates CSRF tokens and applicable origin/referrer checks                |
| `django.contrib.auth.middleware.AuthenticationMiddleware` | Provides `request.user` using session-based authentication                 |
| `django.contrib.messages.middleware.MessageMiddleware`    | Makes temporary messages available to requests and responses               |
| `django.middleware.clickjacking.XFrameOptionsMiddleware`  | Sets framing restrictions using `X-Frame-Options`                          |

Order matters: session middleware must precede authentication middleware and normally message middleware. Security middleware is normally near the top.

### 2.2 Other middleware

| Middleware                                          | Purpose                                                                   |
|-----------------------------------------------------|---------------------------------------------------------------------------|
| `GZipMiddleware`                                    | Compresses eligible responses; consider compression side-channel risks    |
| `ConditionalGetMiddleware`                          | Supports conditional HTTP requests and 304 responses                      |
| `LocaleMiddleware`                                  | Selects the request language                                              |
| `UpdateCacheMiddleware`, `FetchFromCacheMiddleware` | Site-wide caching; update goes near the beginning and fetch near the end  |
| `RedirectFallbackMiddleware`                        | Looks up configured redirects for otherwise missing pages                 |
| `FlatpageFallbackMiddleware`                        | Looks up flatpages when a normal response is 404                          |
| `CorsMiddleware`                                    | Third-party django-cors-headers middleware for cross-origin access policy |

Middleware categories include security, authentication, sessions, caching, localization, compression, logging and monitoring. Rate limiting is typically implemented with additional middleware, a proxy or an API framework; it is not a default Django middleware.

### 2.3 Custom middleware example

``` python
# posts/middleware.py
import logging
from time import perf_counter

logger = logging.getLogger(__name__)

class RequestTimingMiddleware:
    def __init__(self, get_response):
        self.get_response = get_response

    def __call__(self, request):
        start = perf_counter()
        response = self.get_response(request)
        logger.info('%s %s %s %.2fms', request.method,
                    request.path, response.status_code,
                    (perf_counter() - start) * 1000)
        return response
```

Register `posts.middleware.RequestTimingMiddleware` in `MIDDLEWARE`. Avoid logging credentials, tokens or sensitive request bodies.

Middleware can also implement `process_view`, `process_exception` and `process_template_response` hooks for specialized processing. Modern Django supports synchronous and asynchronous middleware.

## 3. Django security

### 3.1 CSRF — Cross-Site Request Forgery

An attacker tricks a user's browser into performing an unwanted action on a website where the user is authenticated. For example, a logged-in user visits another website that attempts to submit a request changing their account email.

Django checks a CSRF token on unsafe HTTP methods such as POST, PUT, PATCH and DELETE. It also checks Origin when provided and applies strict Referer checks for HTTPS requests without Origin. Invalid requests normally receive HTTP 403.

``` html
<form method="post">
    {% csrf_token %}
    <input name="email" type="email">
    <button type="submit">Save</button>
</form>
```

For same-origin JavaScript requests, send the token in the `X-CSRFToken` header. Obtain it from the CSRF cookie when readable, or from the rendered form token when cookie access is restricted. Keep GET requests free of state-changing operations. Avoid `csrf_exempt` unless there is a justified alternative protection. `CSRF_TRUSTED_ORIGINS` should list only trusted origins when needed.

### 3.2 XSS — Cross-Site Scripting

Untrusted content becomes executable browser code. A social network displaying an unsafe comment could expose other users to malicious scripts.

- Stored XSS: unsafe content persists in storage.
- Reflected XSS: unsafe request data is returned immediately.
- DOM-based XSS: client-side JavaScript inserts untrusted content into an unsafe DOM context.

Django templates escape HTML-sensitive characters by default:

``` html
<p>{{ comment.text }}</p>
```

Do not use `|safe`, `mark_safe()` or disabled autoescaping on untrusted content. Quote HTML attributes, validate URL schemes, use `json_script` for JSON embedded in HTML and prefer `textContent` over `innerHTML` in JavaScript. Use a trusted HTML sanitizer if rich text is required. Content Security Policy (CSP) provides defense in depth. XSS prevention is not provided by a dedicated default Django middleware.

### 3.3 Clickjacking

A malicious site visually disguises an embedded page so users unknowingly interact with it. Django's framing middleware restricts embedding:

``` python
X_FRAME_OPTIONS = 'DENY'
```

`DENY` blocks framing; `SAMEORIGIN` permits same-origin framing. CSP `frame-ancestors` provides more flexible modern restrictions. Allow embedding only when required.

### 3.4 SQL injection

Untrusted input changes the meaning of a database query. Prefer ORM queries, which separate values from SQL syntax:

``` python
User.objects.filter(username=username)
```

For raw SQL, use bound parameters:

``` python
cursor.execute('SELECT id FROM auth_user WHERE username = %s', [username])
```

Never build SQL by interpolating untrusted input. Dynamic table or column identifiers require separate allowlist validation. ORM protection is not middleware.

### 3.5 Additional security issues

| Issue                        | Mitigation                                                                   |
|------------------------------|------------------------------------------------------------------------------|
| Network interception         | HTTPS, secure cookies and carefully configured HSTS                          |
| Host header attacks          | Explicit `ALLOWED_HOSTS`; use `request.get_host()`                           |
| Session hijacking            | HTTPS, HttpOnly cookies, session expiry and rotation                         |
| Broken access control / IDOR | Verify permissions and object ownership on every relevant request            |
| Brute-force login            | Rate limiting, MFA where available, monitoring                               |
| Malicious uploads            | Size limits, type validation, isolated media hosting, no execution           |
| SSRF                         | Restrict server-side URL fetching and internal network access                |
| Open redirects               | Validate redirect destinations against trusted hosts and schemes             |
| Sensitive data exposure      | Disable production DEBUG; protect logs, secrets and backups                  |
| Denial of service            | Request limits, timeouts, quotas and infrastructure protections              |
| Cross-origin data exposure   | Restrictive CORS configuration; CORS does not replace authentication or CSRF |

### 3.6 Production settings example

``` python
DEBUG = False
ALLOWED_HOSTS = ['example.com']
SECURE_SSL_REDIRECT = True
SESSION_COOKIE_SECURE = True
SESSION_COOKIE_HTTPONLY = True
CSRF_COOKIE_SECURE = True
X_FRAME_OPTIONS = 'DENY'
SECURE_CONTENT_TYPE_NOSNIFF = True
SECURE_HSTS_SECONDS = 300
```

Enable these HTTPS settings only after HTTPS is configured. Increase HSTS duration after validating deployment. Configure `SECURE_PROXY_SSL_HEADER` only when a trusted reverse proxy strips untrusted forwarded headers and sets the correct value. Do not blindly copy production settings into local HTTP development.

``` bash
python manage.py check --deploy
```

This command identifies common deployment configuration problems; it is not a full security audit.

## 4. WSGI — Web Server Gateway Interface

WSGI is a Python interface standard (PEP 3333) connecting a compatible application server with a Python web application. It is not itself a web server or network protocol.

``` text
Browser -> Nginx (optional reverse proxy) -> Gunicorn (WSGI server)
        -> Django WSGI application -> Middleware -> View -> Response
```

The server calls the application with `environ` (request metadata and input) and `start_response` (a callback for response status and headers). The application returns an iterable of bytes.

Django creates a `wsgi.py` module:

``` python
import os
from django.core.wsgi import get_wsgi_application

os.environ.setdefault('DJANGO_SETTINGS_MODULE', 'config.settings')
application = get_wsgi_application()
```

Replace `config` with your actual project package name.

Run with Gunicorn on a Unix-like system:

``` bash
python -m pip install gunicorn
gunicorn config.wsgi:application --bind 127.0.0.1:8000
```

Django's `runserver` is intended for development, not production.

### WSGI vs ASGI

| Feature            | WSGI                                             | ASGI                                                                          |
|--------------------|--------------------------------------------------|-------------------------------------------------------------------------------|
| Full name          | Web Server Gateway Interface                     | Asynchronous Server Gateway Interface                                         |
| Interface          | Synchronous callable                             | Asynchronous event-based callable                                             |
| HTTP               | Supported                                        | Supported                                                                     |
| WebSockets         | Not natively supported                           | Supported by the interface; Django needs suitable routing/application support |
| Concurrency        | Processes, threads or server-specific mechanisms | Async I/O and concurrent tasks, depending on application                      |
| Example servers    | Gunicorn, Waitress                               | Uvicorn, Daphne, Hypercorn                                                    |
| Django entry point | `wsgi.py`                                        | `asgi.py`                                                                     |

## 5. Quick revision

- SECRET_KEY signs data; it is not a general encryption key.
- Django enables six apps and seven middleware entries by default in the standard Django 4.0 project template.
- Middleware wraps request and response handling.
- CSRF concerns unwanted authenticated actions; XSS concerns execution of untrusted browser code; clickjacking concerns deceptive UI interactions.
- Authentication identifies the user; authorization decides what the user may do.
- WSGI connects a Python application and compatible server; ASGI additionally supports asynchronous event-based protocols.

## References

- [Django 4.0 security documentation](https://docs.djangoproject.com/en/4.0/topics/security/)
- [Django middleware](https://docs.djangoproject.com/en/4.0/topics/http/middleware/)
- [Built-in middleware reference](https://docs.djangoproject.com/en/4.0/ref/middleware/)
- [Django settings reference](https://docs.djangoproject.com/en/4.0/ref/settings/)
- [Django contributed applications](https://docs.djangoproject.com/en/4.0/ref/contrib/)
- [WSGI overview](https://en.wikipedia.org/wiki/Web_Server_Gateway_Interface)
- [PEP 3333](https://peps.python.org/pep-3333/)
- [Supported Django releases](https://www.djangoproject.com/download/)

**Version note:** The requested Django 4.0 documentation is useful for studying these concepts, but Django 4.0 is unsupported. Use a supported, patched Django version for actual deployment. Examples are illustrative and have not been executed against a specific project.
