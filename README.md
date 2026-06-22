>pip install django
Collecting django
  Downloading django-6.0.6-py3-none-any.whl.metadata (3.9 kB)
Collecting asgiref>=3.9.1 (from django)
  Downloading asgiref-3.11.1-py3-none-any.whl.metadata (9.3 kB)
Collecting sqlparse>=0.5.0 (from django)
  Downloading sqlparse-0.5.5-py3-none-any.whl.metadata (4.7 kB)
Collecting tzdata (from django)
  Downloading tzdata-2026.2-py2.py3-none-any.whl.metadata (1.4 kB)
Downloading django-6.0.6-py3-none-any.whl (8.4 MB)
   ---------------------------------------- 8.4/8.4 MB 4.4 MB/s  0:00:02
Downloading asgiref-3.11.1-py3-none-any.whl (24 kB)
Downloading sqlparse-0.5.5-py3-none-any.whl (46 kB)
Downloading tzdata-2026.2-py2.py3-none-any.whl (349 kB)
Installing collected packages: tzdata, sqlparse, asgiref, django
Successfully installed asgiref-3.11.1 django-6.0.6 sqlparse-0.5.5 tzdata-2026.2

C:\Users\pavan>mydjangoproject
'mydjangoproject' is not recognized as an internal or external command,
operable program or batch file.

C:\Users\pavan>cd mydjangoproject
The system cannot find the path specified.

C:\Users\pavan>mkdir mydjangoproject

C:\Users\pavan>cd mydjangoproject

C:\Users\pavan\mydjangoproject>django-admin startproject myfirstproject .

C:\Users\pavan\mydjangoproject>dir
 Volume in drive C has no label.
 Volume Serial Number is AC20-8B9E

 Directory of C:\Users\pavan\mydjangoproject

22-06-2026  15:55    <DIR>          .
22-06-2026  15:55    <DIR>          ..
22-06-2026  15:55               692 manage.py
22-06-2026  15:55    <DIR>          myfirstproject
               1 File(s)            692 bytes
               3 Dir(s)  177,315,598,336 bytes free

C:\Users\pavan\mydjangoproject>python manage.py runserver
Watching for file changes with StatReloader
Performing system checks...

System check identified no issues (0 silenced).

You have 18 unapplied migration(s). Your project may not work properly until you apply the migrations for app(s): admin, auth, contenttypes, sessions.
Run 'python manage.py migrate' to apply them.
June 22, 2026 - 15:59:23
Django version 6.0.6, using settings 'myfirstproject.settings'
Starting development server at http://127.0.0.1:8000/
Quit the server with CTRL-BREAK.

WARNING: This is a development server. Do not use it in a production setting. Use a production WSGI or ASGI server instead.
For more information on production servers see: https://docs.djangoproject.com/en/6.0/howto/deployment/

C:\Users\pavan\mydjangoproject>
C:\Users\pavan\mydjangoproject>pp
'pp' is not recognized as an internal or external command,
operable program or batch file.

C:\Users\pavan\mydjangoproject>
C:\Users\pavan\mydjangoproject>
C:\Users\pavan\mydjangoproject>
C:\Users\pavan\mydjangoproject>python manage.py migrate
Operations to perform:
  Apply all migrations: admin, auth, contenttypes, sessions
Running migrations:
  Applying contenttypes.0001_initial... OK
  Applying auth.0001_initial... OK
  Applying admin.0001_initial... OK
  Applying admin.0002_logentry_remove_auto_add... OK
  Applying admin.0003_logentry_add_action_flag_choices... OK
  Applying contenttypes.0002_remove_content_type_name... OK
  Applying auth.0002_alter_permission_name_max_length... OK
  Applying auth.0003_alter_user_email_max_length... OK
  Applying auth.0004_alter_user_username_opts... OK
  Applying auth.0005_alter_user_last_login_null... OK
  Applying auth.0006_require_contenttypes_0002... OK
  Applying auth.0007_alter_validators_add_error_messages... OK
  Applying auth.0008_alter_user_username_max_length... OK
  Applying auth.0009_alter_user_last_name_max_length... OK
  Applying auth.0010_alter_group_name_max_length... OK
  Applying auth.0011_update_proxy_permissions... OK
  Applying auth.0012_alter_user_first_name_max_length... OK
  Applying sessions.0001_initial... OK

C:\Users\pavan\mydjangoproject>python manage.py runserver
Watching for file changes with StatReloader
Performing system checks...

System check identified no issues (0 silenced).
June 22, 2026 - 16:07:17
Django version 6.0.6, using settings 'myfirstproject.settings'
Starting development server at http://127.0.0.1:8000/
Quit the server with CTRL-BREAK.

WARNING: This is a development server. Do not use it in a production setting. Use a production WSGI or ASGI server instead.
For more information on production servers see: https://docs.djangoproject.com/en/6.0/howto/deployment/
^C
C:\Users\pavan\mydjangoproject>python manage.py runserver
Watching for file changes with StatReloader
Performing system checks...

System check identified no issues (0 silenced).
June 22, 2026 - 16:08:32
Django version 6.0.6, using settings 'myfirstproject.settings'
Starting development server at http://127.0.0.1:8000/
Quit the server with CTRL-BREAK.

WARNING: This is a development server. Do not use it in a production setting. Use a production WSGI or ASGI server instead.
For more information on production servers see: https://docs.djangoproject.com/en/6.0/howto/deployment/
[22/Jun/2026 16:15:26] "GET / HTTP/1.1" 200 12068
[22/Jun/2026 16:30:45] "GET / HTTP/1.1" 200 12068
Not Found: /favicon.ico
Not Found: /favicon.ico
[22/Jun/2026 21:25:09,427] - Broken pipe from ('127.0.0.1', 55081)
[22/Jun/2026 21:25:09,437] - Broken pipe from ('127.0.0.1', 55017)
