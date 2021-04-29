### Custom User Model
It is [recommended](https://docs.djangoproject.com/en/3.2/topics/auth/customizing/#substituting-a-custom-user-model) to use a custom user model if you are starting your project from scratch, create a model that inherits from `AbstractUser` `django.contrib.auth.models` and mention this model in `settings.py` using `AUTH_USER_MODEL = 'myapp.MyUser'`. Once you've done that you should use `django.contrib.auth.get_user_model()` to get the user model within your project. `AbstractUser provides the full implementation of the default User as an abstract model`.

If you want to change authentication to another field i.e phone number then consider using `AbstractBaseUser` and you must specify the field that will be unique in that model in `USERNAME_FIELD`. You also need to specify `EMAIL_FIELD` and `REQUIRED_FIELDS` which will be prompted when the superuser is created. You'll also need to define a `custom manager` for your user model if you inherit from AbstractBaseUser.

