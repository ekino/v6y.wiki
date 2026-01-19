# Test the application directly on Bruno Client

At the root of the project, you can see a folder named "v6y-bruno". This is the [Bruno](https://www.usebruno.com/) endpoint collection that you can import to test different endpoints of the Vitality applications. 

To use it, do the following: <br>
<img width="300" height="auto" alt="Screenshot 2026-01-19 at 11 29 35" src="https://github.com/user-attachments/assets/b8b47b6b-55f2-4586-a909-ff5faa4b7a16" />

<img width="300" height="auto" alt="Screenshot 2026-01-19 at 11 30 14" src="https://github.com/user-attachments/assets/eceb89bf-be0d-480e-a8bd-a60ea1738c80" />

<br>

Make sure to have the "Development" environment selected on Bruno to have the test variables available, you can also create your own environment if you want to test other variables.

<br>

<img width="250" height="auto" alt="Screenshot 2026-01-19 at 11 32 58" src="https://github.com/user-attachments/assets/6a3d45a0-9231-4044-a1c9-ce7f29efafaf" />

## Authenticate with the route /login

In order to use the other endpoints, you need first to login using the correct endpoint <br>
<img width="1000" height="auto" alt="Screenshot 2026-01-19 at 11 56 23" src="https://github.com/user-attachments/assets/2972869b-27e4-48c3-b93e-a38d798a8bf2" />

<br>

Now the auth_token is set in the global variables and will be used by the other endpoints.
