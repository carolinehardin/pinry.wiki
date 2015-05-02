at /pinry/core/migrations/0001_initial.py
we see users have fields such as ‘is_staff’, ‘is_superuser’ - can I leverage this for the user roles/

Can the createSuperUser function as the administrator or moderator? How easy is it to use?
ALLOW_NEW_REGISTRATIONS by default is set to False to prevent random people from signing up to your Pinry, to create new private users you can use Django’s createsuperuser, add them to the database manually or open registrations temporarily while you get your friends/family/coworkers to sign up.

Does this solve the public/private thing? Kinda. A board is either all public or all private. 
PUBLIC by default is set to True, if you set to False users will have to login to see any of your pins. This is a great way to create a completely private system for a few users or just yourself.