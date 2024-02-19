# Hey dear webdecker'

In this wiki page, you will learn everything to get you started in creating plugins. Lets not waste any more time and get started.

## Getting started.

The easiest way to get plugin created is to use the premade template, it has the barebones structure for a plugin, in this page we will use that to create a simple plugin that open a new tab with a user selection, learn the system and some caviants. lets get started.

### 1. Navigate to the template and create the a new plugin.
- https://github.com/webdeckjs/webdeck-plugin-template

From here you can click on the `Use this template` button:

<img width="489" alt="image" src="https://github.com/webdeckjs/webdeck/assets/1041335/e39d266d-6c90-4a29-aadb-6fad07d0218c">

From here choose `Create a new repository`. You will be navigated to the create new repository page. Here you can give you new plugin a name, i'm calling mine `hotlinker`, becouse links are hot. You can give you plugin a description, but that optional an a description can be provided at a later date. Once you happy with the name, you can click on the `Create Repository` button. 

<img width="666" alt="image" src="https://github.com/webdeckjs/webdeck/assets/1041335/f96b3f9b-ae02-44bd-807e-12f8c3003450">

You new plugin repo should be created successfully.

### 2. Setup you repo

You new plugin repo has been setup, we now will need to configure it to make it work for webdeck. First think first, pull down the repo. This can be made really easy with (Github desktop)[https://desktop.github.com/], but any other method works too (git cli or ssh). For this example we will use Github Destop to pull down the repo. Click the `Open with Github Destop` button.

<img width="450" alt="image" src="https://github.com/webdeckjs/webdeck/assets/1041335/c67eaeb4-d61d-45c7-bd0d-dc224964264c">

Github destop will prom you where to pull this repo too, I store all my repos under the `/Github` folder. But that totally up to you. Click the `Clone` button once you ready.

<img width="412" alt="image" src="https://github.com/webdeckjs/webdeck/assets/1041335/eb0b9bc9-2082-461c-b079-917ac69e0d6b">

You can now open this repo in you favore text editor, in my case I use Visual Studio Code.

<img width="481" alt="image" src="https://github.com/webdeckjs/webdeck/assets/1041335/f6c1777c-bcc3-4977-8cb8-7e06521cf900">

Once we open it, first thing first is to install all the dependencies. Make sure you have [nodejs](https://nodejs.org/en) installed and on version `20.x` or above (can run `npm -v` in you terminal to find out). You can open a terminal and in the root of the project run the command:

`npm run install`

This can take a few minutes, you will see a success message like this is everything is correct.

<img width="380" alt="image" src="https://github.com/webdeckjs/webdeck/assets/1041335/1caa0881-876d-4e9e-8bfd-0fb97fd8e281">

To make sure everything is gone to plan, lets start the application. 

`npm run start`

You should see this message bellow.
 
<img width="565" alt="image" src="https://github.com/webdeckjs/webdeck/assets/1041335/9c226d8d-c9e3-4c9b-aa34-ed1e04d23594">

You can navigate to http://localhost:3003/ and see the running plugin.

