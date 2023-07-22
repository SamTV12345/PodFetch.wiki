# ⚙️ Using the GPodder API

- Before moving forward please follow one of the tutorials mentioned here and here.

## 👤 Create a user via the CLI

For AntennaPod to succesfully authenticate it requires a username and password. In order to enable that we jump to the commandline. If you have PodFetch running in Docker just execute:

```bash
docker exec -it podfetch /app/podfetch users add
```
After that a dialog opens up. I paste here a sample you can change username and password etc. to the values you like.
```
Starting from command line
User management
Enter your username:
myUsername
User does not exist
Enter your password:

Select your role user, admin, uploader
user
Should a user with the following settings be applied User { id: 0, username: "myUsername", role: "user", password: Some("myPassword"), explicit_consent: false, created_at: 2023-07-22T10:39:59.297771400 }
Y[es]/N[o]
Yes
User succesfully created
```  

After that you have created a user with the username myUsername and the password: myPassword. It is enough to have him assigned to the role user. You could e.g. switch to another admin user that adds new podcasts for increased security.



## 📱 Setting up AntennaPod


