Welcome to the sharewarez wiki!

currently the wiki will only be used to track some roadmap features.

In order of preference:

Small:
- UI feedback when starting scan
- Release year filter slider
- Logging to file
- Code cleanup (extract features from routes.py into separate files)

Big:
- Start using Gunicorn or 


Lovely supportive reddit comment with things I need to work on :
[Asyx](https://www.reddit.com/user/Asyx/)
•
[3d ago](https://www.reddit.com/r/selfhosted/comments/1bhzngr/comment/kvkrarr/)
I write python for a living.

Argon2 is the hashing algorithm you would use these days. Not bcrypt. Kinda surprised you used bcrypt as a security professional.

Your files are way too long. This is hard to maintain. I don't understand why you added those three line comments like ADMIN ROUTES instead of just putting them in a sub module.

Pip is garbage. Use poetry or pdm

No unit tests. I'd consider this project a liability to host simply because there is nothing that tells you that you messed up if you do changes. So I can't even be sure that version 1.0.1 won't break something.•
[3d ago](https://www.reddit.com/r/selfhosted/comments/1bhzngr/comment/kvkrarr/)
I write python for a living.

Argon2 is the hashing algorithm you would use these days. Not bcrypt. Kinda surprised you used bcrypt as a security professional.

Your files are way too long. This is hard to maintain. I don't understand why you added those three line comments like ADMIN ROUTES instead of just putting them in a sub module.

Pip is garbage. Use poetry or pdm

No unit tests. I'd consider this project a liability to host simply because there is nothing that tells you that you messed up if you do changes. So I can't even be sure that version 1.0.1 won't break something.
