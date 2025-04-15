<!-- Simple Streaming Service documentation master file, created by
sphinx-quickstart on Tue Apr 15 21:25:38 2025.
You can adapt this file completely to your liking, but it should at least
contain the root `toctree` directive. -->

# Simple Streaming Service documentation

Add your content using `reStructuredText` syntax. See the
[reStructuredText](https://www.sphinx-doc.org/en/master/usage/restructuredtext/index.html)
documentation for details.

# Contents:

* [app package](app.md)
  * [Subpackages](app.md#subpackages)
    * [app.api package](app.api.md)
      * [Submodules](app.api.md#submodules)
      * [app.api.bot module](app.api.md#app-api-bot-module)
      * [app.api.services module](app.api.md#app-api-services-module)
      * [app.api.stream module](app.api.md#app-api-stream-module)
      * [app.api.user module](app.api.md#app-api-user-module)
      * [Module contents](app.api.md#module-contents)
    * [app.main package](app.main.md)
      * [Submodules](app.main.md#submodules)
      * [app.main.routes module](app.main.md#module-app.main.routes)
      * [app.main.streamer module](app.main.md#module-app.main.streamer)
      * [app.main.user module](app.main.md#module-app.main.user)
      * [Module contents](app.main.md#module-app.main)
    * [app.models package](app.models.md)
      * [Submodules](app.models.md#submodules)
      * [app.models.account module](app.models.md#module-app.models.account)
      * [app.models.messaging module](app.models.md#module-app.models.messaging)
      * [app.models.service module](app.models.md#module-app.models.service)
      * [Module contents](app.models.md#module-app.models)
    * [app.services package](app.services.md)
      * [Submodules](app.services.md#submodules)
      * [app.services.user module](app.services.md#module-app.services.user)
      * [Module contents](app.services.md#module-app.services)
  * [Module contents](app.md#module-app)
    * [`create_app()`](app.md#app.create_app)
    * [`load_mongo()`](app.md#app.load_mongo)
* [config module](config.md)
  * [`Config`](config.md#config.Config)
    * [`Config.MONGO_DB_NAME`](config.md#config.Config.MONGO_DB_NAME)
    * [`Config.MONGO_HOST`](config.md#config.Config.MONGO_HOST)
    * [`Config.MONGO_PASSWORD`](config.md#config.Config.MONGO_PASSWORD)
    * [`Config.MONGO_PORT`](config.md#config.Config.MONGO_PORT)
    * [`Config.MONGO_URI`](config.md#config.Config.MONGO_URI)
    * [`Config.MONGO_USERNAME`](config.md#config.Config.MONGO_USERNAME)
    * [`Config.MTX_API_HOST`](config.md#config.Config.MTX_API_HOST)
    * [`Config.MTX_API_HOST_PORT`](config.md#config.Config.MTX_API_HOST_PORT)
    * [`Config.MTX_API_URI`](config.md#config.Config.MTX_API_URI)
    * [`Config.MTX_HLS_HOST`](config.md#config.Config.MTX_HLS_HOST)
    * [`Config.MTX_HLS_HOST_PORT`](config.md#config.Config.MTX_HLS_HOST_PORT)
    * [`Config.MTX_HLS_URI`](config.md#config.Config.MTX_HLS_URI)
    * [`Config.SECRET_KEY`](config.md#config.Config.SECRET_KEY)
    * [`Config.STREAMS_REDIRECT`](config.md#config.Config.STREAMS_REDIRECT)
* [wsgi module](wsgi.md)

# app.api package

## Submodules

## app.api.bot module

## app.api.services module

## app.api.stream module

## app.api.user module

## Module contents

# app.main package

## Submodules

## app.main.routes module

### app.main.routes.index()

Index page.
This endpoint serves the index page of the application.
It retrieves the list of active streams from the MediaMTX API.
If the API is available, it returns the list of streams.
If the API is not available, it returns an error message.
:return: HTML page with the list of streams or JSON response with an error message

## app.main.streamer module

### app.main.streamer.stream_watch(streamer)

Stream watch page.
This endpoint serves the stream watch page for a given streamer.
It retrieves the streamer’s profile and checks if the streamer exists.
If the streamer does not exist, it returns an error message.
If the streamer exists, it renders the stream watch page with the streamer’s information.
:param streamer: Streamer username
:return: HTML page with the streamer’s information or JSON response with an error message

## app.main.user module

### app.main.user.auth()

Authentication page.
This endpoint serves the authentication page.
It checks if the user is already authenticated.
If the user is authenticated, it redirects to the user profile page.
If the user is not authenticated, it renders the authentication page.
:return: HTML page with the authentication form or JSON response with an error message

### app.main.user.register()

Registration page.
This endpoint serves the registration page.
It checks if the user is already authenticated.
If the user is authenticated, it redirects to the user profile page.
If the user is not authenticated, it renders the registration page.
:return: HTML page with the registration form or JSON response with an error message

### app.main.user.user_profile()

User profile page.
This endpoint serves the user profile page.
It retrieves the user’s profile and checks if the user is authorized.
If the user is not authorized, it returns an error message.
If the user is authorized, it renders the profile page with the user’s information.
:return: HTML page with the user’s profile or JSON response with an error message

## Module contents

# app package

## Subpackages

* [app.api package](app.api.md)
  * [Submodules](app.api.md#submodules)
  * [app.api.bot module](app.api.md#app-api-bot-module)
  * [app.api.services module](app.api.md#app-api-services-module)
  * [app.api.stream module](app.api.md#app-api-stream-module)
  * [app.api.user module](app.api.md#app-api-user-module)
  * [Module contents](app.api.md#module-contents)
* [app.main package](app.main.md)
  * [Submodules](app.main.md#submodules)
  * [app.main.routes module](app.main.md#module-app.main.routes)
    * [`index()`](app.main.md#app.main.routes.index)
  * [app.main.streamer module](app.main.md#module-app.main.streamer)
    * [`stream_watch()`](app.main.md#app.main.streamer.stream_watch)
  * [app.main.user module](app.main.md#module-app.main.user)
    * [`auth()`](app.main.md#app.main.user.auth)
    * [`register()`](app.main.md#app.main.user.register)
    * [`user_profile()`](app.main.md#app.main.user.user_profile)
  * [Module contents](app.main.md#module-app.main)
* [app.models package](app.models.md)
  * [Submodules](app.models.md#submodules)
  * [app.models.account module](app.models.md#module-app.models.account)
    * [`Bot`](app.models.md#app.models.account.Bot)
      * [`Bot.DoesNotExist`](app.models.md#app.models.account.Bot.DoesNotExist)
      * [`Bot.MultipleObjectsReturned`](app.models.md#app.models.account.Bot.MultipleObjectsReturned)
      * [`Bot.creator`](app.models.md#app.models.account.Bot.creator)
      * [`Bot.id`](app.models.md#app.models.account.Bot.id)
      * [`Bot.objects`](app.models.md#app.models.account.Bot.objects)
      * [`Bot.token`](app.models.md#app.models.account.Bot.token)
      * [`Bot.user`](app.models.md#app.models.account.Bot.user)
    * [`StreamingProfile`](app.models.md#app.models.account.StreamingProfile)
      * [`StreamingProfile.DoesNotExist`](app.models.md#app.models.account.StreamingProfile.DoesNotExist)
      * [`StreamingProfile.MultipleObjectsReturned`](app.models.md#app.models.account.StreamingProfile.MultipleObjectsReturned)
      * [`StreamingProfile.id`](app.models.md#app.models.account.StreamingProfile.id)
      * [`StreamingProfile.messages`](app.models.md#app.models.account.StreamingProfile.messages)
      * [`StreamingProfile.objects`](app.models.md#app.models.account.StreamingProfile.objects)
      * [`StreamingProfile.services`](app.models.md#app.models.account.StreamingProfile.services)
      * [`StreamingProfile.stream_name`](app.models.md#app.models.account.StreamingProfile.stream_name)
      * [`StreamingProfile.subscribers`](app.models.md#app.models.account.StreamingProfile.subscribers)
      * [`StreamingProfile.token`](app.models.md#app.models.account.StreamingProfile.token)
      * [`StreamingProfile.user`](app.models.md#app.models.account.StreamingProfile.user)
      * [`StreamingProfile.viewers`](app.models.md#app.models.account.StreamingProfile.viewers)
      * [`StreamingProfile.withCredentials`](app.models.md#app.models.account.StreamingProfile.withCredentials)
    * [`User`](app.models.md#app.models.account.User)
      * [`User.DoesNotExist`](app.models.md#app.models.account.User.DoesNotExist)
      * [`User.MultipleObjectsReturned`](app.models.md#app.models.account.User.MultipleObjectsReturned)
      * [`User.email`](app.models.md#app.models.account.User.email)
      * [`User.id`](app.models.md#app.models.account.User.id)
      * [`User.objects`](app.models.md#app.models.account.User.objects)
      * [`User.password`](app.models.md#app.models.account.User.password)
      * [`User.subscriptions`](app.models.md#app.models.account.User.subscriptions)
      * [`User.username`](app.models.md#app.models.account.User.username)
  * [app.models.messaging module](app.models.md#module-app.models.messaging)
    * [`Message`](app.models.md#app.models.messaging.Message)
      * [`Message.content`](app.models.md#app.models.messaging.Message.content)
      * [`Message.timestamp`](app.models.md#app.models.messaging.Message.timestamp)
      * [`Message.user`](app.models.md#app.models.messaging.Message.user)
  * [app.models.service module](app.models.md#module-app.models.service)
    * [`FrontendChatService`](app.models.md#app.models.service.FrontendChatService)
      * [`FrontendChatService.DoesNotExist`](app.models.md#app.models.service.FrontendChatService.DoesNotExist)
      * [`FrontendChatService.MultipleObjectsReturned`](app.models.md#app.models.service.FrontendChatService.MultipleObjectsReturned)
      * [`FrontendChatService.author`](app.models.md#app.models.service.FrontendChatService.author)
      * [`FrontendChatService.converter_code`](app.models.md#app.models.service.FrontendChatService.converter_code)
      * [`FrontendChatService.description`](app.models.md#app.models.service.FrontendChatService.description)
      * [`FrontendChatService.id`](app.models.md#app.models.service.FrontendChatService.id)
      * [`FrontendChatService.initializer_code`](app.models.md#app.models.service.FrontendChatService.initializer_code)
      * [`FrontendChatService.name`](app.models.md#app.models.service.FrontendChatService.name)
      * [`FrontendChatService.objects`](app.models.md#app.models.service.FrontendChatService.objects)
  * [Module contents](app.models.md#module-app.models)
* [app.services package](app.services.md)
  * [Submodules](app.services.md#submodules)
  * [app.services.user module](app.services.md#module-app.services.user)
    * [`get_current_user()`](app.services.md#app.services.user.get_current_user)
    * [`get_user()`](app.services.md#app.services.user.get_user)
    * [`is_authenticated()`](app.services.md#app.services.user.is_authenticated)
    * [`utility_processor()`](app.services.md#app.services.user.utility_processor)
  * [Module contents](app.services.md#module-app.services)

## Module contents

### app.create_app(config_class=<class 'config.Config'>)

### app.load_mongo(app)

# app.models package

## Submodules

## app.models.account module

### *class* app.models.account.Bot(\*args, \*\*values)

Bases: `Document`

Bot model representing a bot in the system.
This model contains fields for user reference, token, and creator.
The user field is a reference to the User document and is required and unique.
The token field is a unique string used for authentication.
The creator field is a reference to the User document representing the creator of the bot.

#### *exception* DoesNotExist

Bases: `DoesNotExist`

#### *exception* MultipleObjectsReturned

Bases: `MultipleObjectsReturned`

#### creator

A reference to a document that will be automatically dereferenced on
access (lazily).

Note this means you will get a database I/O access everytime you access
this field. This is necessary because the field returns a `Document`
which precise type can depend of the value of the \_cls field present in the
document in database.
In short, using this type of field can lead to poor performances (especially
if you access this field only to retrieve it pk field which is already
known before dereference). To solve this you should consider using the
`LazyReferenceField`.

Use the reverse_delete_rule to handle what should happen if the document
the field is referencing is deleted.  EmbeddedDocuments, DictFields and
MapFields does not support reverse_delete_rule and an InvalidDocumentError
will be raised if trying to set on one of these Document / Field types.

The options are:

> * DO_NOTHING (0)  - don’t do anything (default).
> * NULLIFY    (1)  - Updates the reference to null.
> * CASCADE    (2)  - Deletes the documents associated with the reference.
> * DENY       (3)  - Prevent the deletion of the reference object.
> * PULL       (4)  - Pull the reference from a `ListField` of references

Alternative syntax for registering delete rules (useful when implementing
bi-directional delete rules)

```python
class Org(Document):
    owner = ReferenceField('User')

class User(Document):
    org = ReferenceField('Org', reverse_delete_rule=CASCADE)

User.register_delete_rule(Org, 'owner', DENY)
```

#### id

A field wrapper around MongoDB’s ObjectIds.

#### objects

The default QuerySet Manager.

Custom QuerySet Manager functions can extend this class and users can
add extra queryset functionality.  Any custom manager methods must accept a
`Document` class as its first argument, and a
`QuerySet` as its second argument.

The method function should return a `QuerySet`
, probably the same one that was passed in, but modified in some way.

#### token

A unicode string field.

#### user

A reference to a document that will be automatically dereferenced on
access (lazily).

Note this means you will get a database I/O access everytime you access
this field. This is necessary because the field returns a `Document`
which precise type can depend of the value of the \_cls field present in the
document in database.
In short, using this type of field can lead to poor performances (especially
if you access this field only to retrieve it pk field which is already
known before dereference). To solve this you should consider using the
`LazyReferenceField`.

Use the reverse_delete_rule to handle what should happen if the document
the field is referencing is deleted.  EmbeddedDocuments, DictFields and
MapFields does not support reverse_delete_rule and an InvalidDocumentError
will be raised if trying to set on one of these Document / Field types.

The options are:

> * DO_NOTHING (0)  - don’t do anything (default).
> * NULLIFY    (1)  - Updates the reference to null.
> * CASCADE    (2)  - Deletes the documents associated with the reference.
> * DENY       (3)  - Prevent the deletion of the reference object.
> * PULL       (4)  - Pull the reference from a `ListField` of references

Alternative syntax for registering delete rules (useful when implementing
bi-directional delete rules)

```python
class Org(Document):
    owner = ReferenceField('User')

class User(Document):
    org = ReferenceField('Org', reverse_delete_rule=CASCADE)

User.register_delete_rule(Org, 'owner', DENY)
```

### *class* app.models.account.StreamingProfile(\*args, \*\*values)

Bases: `Document`

StreamingProfile model representing a streaming profile in the system.
This model contains fields for user reference, token, stream name, services,
subscribers, viewers, and messages.
The user field is a reference to the User document and is required and unique.
The token field is a unique string used for authentication.
The stream_name field is a required string representing the name of the stream.
The services field is a list of references to FrontendChatService documents.
The subscribers and viewers fields are lists of references to User documents.
The messages field is a list of embedded documents representing messages.

#### *exception* DoesNotExist

Bases: `DoesNotExist`

#### *exception* MultipleObjectsReturned

Bases: `MultipleObjectsReturned`

#### id

A field wrapper around MongoDB’s ObjectIds.

#### messages

A list field that wraps a standard field, allowing multiple instances
of the field to be used as a list in the database.

If using with ReferenceFields see: many-to-many-with-listfields

#### NOTE
Required means it cannot be empty - as the default for ListFields is []

#### objects

The default QuerySet Manager.

Custom QuerySet Manager functions can extend this class and users can
add extra queryset functionality.  Any custom manager methods must accept a
`Document` class as its first argument, and a
`QuerySet` as its second argument.

The method function should return a `QuerySet`
, probably the same one that was passed in, but modified in some way.

#### services

A list field that wraps a standard field, allowing multiple instances
of the field to be used as a list in the database.

If using with ReferenceFields see: many-to-many-with-listfields

#### NOTE
Required means it cannot be empty - as the default for ListFields is []

#### stream_name

A unicode string field.

#### subscribers

A list field that wraps a standard field, allowing multiple instances
of the field to be used as a list in the database.

If using with ReferenceFields see: many-to-many-with-listfields

#### NOTE
Required means it cannot be empty - as the default for ListFields is []

#### token

A unicode string field.

#### user

A reference to a document that will be automatically dereferenced on
access (lazily).

Note this means you will get a database I/O access everytime you access
this field. This is necessary because the field returns a `Document`
which precise type can depend of the value of the \_cls field present in the
document in database.
In short, using this type of field can lead to poor performances (especially
if you access this field only to retrieve it pk field which is already
known before dereference). To solve this you should consider using the
`LazyReferenceField`.

Use the reverse_delete_rule to handle what should happen if the document
the field is referencing is deleted.  EmbeddedDocuments, DictFields and
MapFields does not support reverse_delete_rule and an InvalidDocumentError
will be raised if trying to set on one of these Document / Field types.

The options are:

> * DO_NOTHING (0)  - don’t do anything (default).
> * NULLIFY    (1)  - Updates the reference to null.
> * CASCADE    (2)  - Deletes the documents associated with the reference.
> * DENY       (3)  - Prevent the deletion of the reference object.
> * PULL       (4)  - Pull the reference from a `ListField` of references

Alternative syntax for registering delete rules (useful when implementing
bi-directional delete rules)

```python
class Org(Document):
    owner = ReferenceField('User')

class User(Document):
    org = ReferenceField('Org', reverse_delete_rule=CASCADE)

User.register_delete_rule(Org, 'owner', DENY)
```

#### viewers

A list field that wraps a standard field, allowing multiple instances
of the field to be used as a list in the database.

If using with ReferenceFields see: many-to-many-with-listfields

#### NOTE
Required means it cannot be empty - as the default for ListFields is []

#### withCredentials

Boolean field type.

### *class* app.models.account.User(\*args, \*\*values)

Bases: `Document`

User model representing a user in the system.
This model contains fields for username, password, email, and subscriptions.
The username and email fields are required and must be unique.
The subscriptions field is a list of references to StreamingProfile documents.

#### *exception* DoesNotExist

Bases: `DoesNotExist`

#### *exception* MultipleObjectsReturned

Bases: `MultipleObjectsReturned`

#### email

A field that validates input as an email address.

#### id

A field wrapper around MongoDB’s ObjectIds.

#### objects

The default QuerySet Manager.

Custom QuerySet Manager functions can extend this class and users can
add extra queryset functionality.  Any custom manager methods must accept a
`Document` class as its first argument, and a
`QuerySet` as its second argument.

The method function should return a `QuerySet`
, probably the same one that was passed in, but modified in some way.

#### password

A unicode string field.

#### subscriptions

A list field that wraps a standard field, allowing multiple instances
of the field to be used as a list in the database.

If using with ReferenceFields see: many-to-many-with-listfields

#### NOTE
Required means it cannot be empty - as the default for ListFields is []

#### username

A unicode string field.

## app.models.messaging module

### *class* app.models.messaging.Message(\*args, \*\*kwargs)

Bases: `EmbeddedDocument`

Message model representing a message in the system.
This model contains fields for user reference, timestamp, and content.
The user field is a reference to the User document and is required.
The timestamp field is a DateTimeField that defaults to the current time.
The content field is a required string representing the content of the message.

#### content

A unicode string field.

#### timestamp

Datetime field.

Uses the python-dateutil library if available alternatively use time.strptime
to parse the dates.  Note: python-dateutil’s parser is fully featured and when
installed you can utilise it to convert varying types of date formats into valid
python datetime objects.

Note: To default the field to the current datetime, use: DateTimeField(default=datetime.utcnow)

Note: Microseconds are rounded to the nearest millisecond.
: Pre UTC microsecond support is effectively broken.
  Use `ComplexDateTimeField` if you
  need accurate microsecond support.

#### user

A reference to a document that will be automatically dereferenced on
access (lazily).

Note this means you will get a database I/O access everytime you access
this field. This is necessary because the field returns a `Document`
which precise type can depend of the value of the \_cls field present in the
document in database.
In short, using this type of field can lead to poor performances (especially
if you access this field only to retrieve it pk field which is already
known before dereference). To solve this you should consider using the
`LazyReferenceField`.

Use the reverse_delete_rule to handle what should happen if the document
the field is referencing is deleted.  EmbeddedDocuments, DictFields and
MapFields does not support reverse_delete_rule and an InvalidDocumentError
will be raised if trying to set on one of these Document / Field types.

The options are:

> * DO_NOTHING (0)  - don’t do anything (default).
> * NULLIFY    (1)  - Updates the reference to null.
> * CASCADE    (2)  - Deletes the documents associated with the reference.
> * DENY       (3)  - Prevent the deletion of the reference object.
> * PULL       (4)  - Pull the reference from a `ListField` of references

Alternative syntax for registering delete rules (useful when implementing
bi-directional delete rules)

```python
class Org(Document):
    owner = ReferenceField('User')

class User(Document):
    org = ReferenceField('Org', reverse_delete_rule=CASCADE)

User.register_delete_rule(Org, 'owner', DENY)
```

## app.models.service module

### *class* app.models.service.FrontendChatService(\*args, \*\*values)

Bases: `Document`

#### *exception* DoesNotExist

Bases: `DoesNotExist`

#### *exception* MultipleObjectsReturned

Bases: `MultipleObjectsReturned`

#### author

A reference to a document that will be automatically dereferenced on
access (lazily).

Note this means you will get a database I/O access everytime you access
this field. This is necessary because the field returns a `Document`
which precise type can depend of the value of the \_cls field present in the
document in database.
In short, using this type of field can lead to poor performances (especially
if you access this field only to retrieve it pk field which is already
known before dereference). To solve this you should consider using the
`LazyReferenceField`.

Use the reverse_delete_rule to handle what should happen if the document
the field is referencing is deleted.  EmbeddedDocuments, DictFields and
MapFields does not support reverse_delete_rule and an InvalidDocumentError
will be raised if trying to set on one of these Document / Field types.

The options are:

> * DO_NOTHING (0)  - don’t do anything (default).
> * NULLIFY    (1)  - Updates the reference to null.
> * CASCADE    (2)  - Deletes the documents associated with the reference.
> * DENY       (3)  - Prevent the deletion of the reference object.
> * PULL       (4)  - Pull the reference from a `ListField` of references

Alternative syntax for registering delete rules (useful when implementing
bi-directional delete rules)

```python
class Org(Document):
    owner = ReferenceField('User')

class User(Document):
    org = ReferenceField('Org', reverse_delete_rule=CASCADE)

User.register_delete_rule(Org, 'owner', DENY)
```

#### converter_code

A unicode string field.

#### description

A unicode string field.

#### id

A field wrapper around MongoDB’s ObjectIds.

#### initializer_code

A unicode string field.

#### name

A unicode string field.

#### objects

The default QuerySet Manager.

Custom QuerySet Manager functions can extend this class and users can
add extra queryset functionality.  Any custom manager methods must accept a
`Document` class as its first argument, and a
`QuerySet` as its second argument.

The method function should return a `QuerySet`
, probably the same one that was passed in, but modified in some way.

## Module contents

# app.services package

## Submodules

## app.services.user module

### app.services.user.get_current_user(args: Headers = None)

Get the current user.
This function retrieves the current user from the session.
If the user is not in the session, it checks if the user is a bot.
If the user is a bot, it retrieves the bot’s user from the database.
If the user is not a bot, it returns None.
If the user is in the session, it retrieves the user from the database.
:param args: Headers
:return: User object or None

### app.services.user.get_user(args)

Get a user by username.
This function retrieves a user from the database by username.
If the user does not exist, it returns None.
If the user exists, it returns the user object.
:param args: Headers
:return: User object or None

### app.services.user.is_authenticated()

Check if the user is authenticated.
This function checks if the user is authenticated by checking the session.
If the user is authenticated, it returns True.
If the user is not authenticated, it returns False.
:return:

### app.services.user.utility_processor()

Utility processor for Flask.
This function registers the utility functions as context processors.
This allows the functions to be used in templates.
:return: Dictionary of utility functions

## Module contents

# config module

### *class* config.Config

Bases: `object`

Base configuration class.
This class contains configuration settings for the application.
It includes settings for the secret key, MongoDB connection,
and MTX API and HLS host settings.
The settings can be overridden by environment variables.

#### MONGO_DB_NAME *= 'video_service'*

#### MONGO_HOST *= 'localhost'*

#### MONGO_PASSWORD *= 'root'*

#### MONGO_PORT *= '27017'*

#### MONGO_URI *= 'mongodb://root:root@localhost:27017/video_service?authSource=admin'*

#### MONGO_USERNAME *= 'root'*

#### MTX_API_HOST *= 'localhost'*

#### MTX_API_HOST_PORT *= '9997'*

#### MTX_API_URI *= 'http://localhost:9997'*

#### MTX_HLS_HOST *= 'localhost'*

#### MTX_HLS_HOST_PORT *= '8888'*

#### MTX_HLS_URI *= 'localhost:8888'*

#### SECRET_KEY *= 'secret'*

#### STREAMS_REDIRECT *= 'https://localhost:8888'*

<!-- Simple Streaming Service documentation master file, created by
sphinx-quickstart on Tue Apr 15 21:25:38 2025.
You can adapt this file completely to your liking, but it should at least
contain the root `toctree` directive. -->

# Simple Streaming Service documentation

Add your content using `reStructuredText` syntax. See the
[reStructuredText](https://www.sphinx-doc.org/en/master/usage/restructuredtext/index.html)
documentation for details.

# Contents:

* [app package](app.md)
  * [Subpackages](app.md#subpackages)
    * [app.api package](app.api.md)
      * [Submodules](app.api.md#submodules)
      * [app.api.bot module](app.api.md#app-api-bot-module)
      * [app.api.services module](app.api.md#app-api-services-module)
      * [app.api.stream module](app.api.md#app-api-stream-module)
      * [app.api.user module](app.api.md#app-api-user-module)
      * [Module contents](app.api.md#module-contents)
    * [app.main package](app.main.md)
      * [Submodules](app.main.md#submodules)
      * [app.main.routes module](app.main.md#module-app.main.routes)
      * [app.main.streamer module](app.main.md#module-app.main.streamer)
      * [app.main.user module](app.main.md#module-app.main.user)
      * [Module contents](app.main.md#module-app.main)
    * [app.models package](app.models.md)
      * [Submodules](app.models.md#submodules)
      * [app.models.account module](app.models.md#module-app.models.account)
      * [app.models.messaging module](app.models.md#module-app.models.messaging)
      * [app.models.service module](app.models.md#module-app.models.service)
      * [Module contents](app.models.md#module-app.models)
    * [app.services package](app.services.md)
      * [Submodules](app.services.md#submodules)
      * [app.services.user module](app.services.md#module-app.services.user)
      * [Module contents](app.services.md#module-app.services)
  * [Module contents](app.md#module-app)
    * [`create_app()`](app.md#app.create_app)
    * [`load_mongo()`](app.md#app.load_mongo)
* [config module](config.md)
  * [`Config`](config.md#config.Config)
    * [`Config.MONGO_DB_NAME`](config.md#config.Config.MONGO_DB_NAME)
    * [`Config.MONGO_HOST`](config.md#config.Config.MONGO_HOST)
    * [`Config.MONGO_PASSWORD`](config.md#config.Config.MONGO_PASSWORD)
    * [`Config.MONGO_PORT`](config.md#config.Config.MONGO_PORT)
    * [`Config.MONGO_URI`](config.md#config.Config.MONGO_URI)
    * [`Config.MONGO_USERNAME`](config.md#config.Config.MONGO_USERNAME)
    * [`Config.MTX_API_HOST`](config.md#config.Config.MTX_API_HOST)
    * [`Config.MTX_API_HOST_PORT`](config.md#config.Config.MTX_API_HOST_PORT)
    * [`Config.MTX_API_URI`](config.md#config.Config.MTX_API_URI)
    * [`Config.MTX_HLS_HOST`](config.md#config.Config.MTX_HLS_HOST)
    * [`Config.MTX_HLS_HOST_PORT`](config.md#config.Config.MTX_HLS_HOST_PORT)
    * [`Config.MTX_HLS_URI`](config.md#config.Config.MTX_HLS_URI)
    * [`Config.SECRET_KEY`](config.md#config.Config.SECRET_KEY)
    * [`Config.STREAMS_REDIRECT`](config.md#config.Config.STREAMS_REDIRECT)
* [wsgi module](wsgi.md)

# wsgi module

