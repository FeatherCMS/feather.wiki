## Feather CMS template files are missing, where are they?

First of all you have to set a [custom working directory](https://theswiftdev.com/custom-working-directory-in-xcode/) before you run your project, otherwise you won't be able to access some files.

Feather CMS can load templates from two locations:
- from the [Swift package resources](https://developer.apple.com/documentation/swift_packages/bundling_resources_with_a_swift_package) bundle
- from the Resources/Templates directory

Templates are bundled within the modules by default, but the Resources folder will be automatically created and all the necessary templates will be copied under the Templates sub-directory when you run Feather the first time.


## Required environment variables are missing, what's going on?

You might have forgotten to actually create the [dotenv](https://docs.vapor.codes/4.0/environment/) file inside your project / [working directory](https://theswiftdev.com/custom-working-directory-in-xcode/). 

To quickly create a .env.development file you can run the `make env` command inside your project folder.

⚠️ You always have to setup the `BASE_URL` and `BASE_PATH` variables for your environment.
