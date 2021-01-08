## The .env (or .env.development) file is missing, what's going on?

You might have forgotten to actually create the file in your [working directory](https://theswiftdev.com/custom-working-directory-in-xcode/). 

To quickly create a .env.development file you can run the `make env` command inside your project folder.

You have to define the `BASE_URL` and `BASE_PATH` variables for your environment.
