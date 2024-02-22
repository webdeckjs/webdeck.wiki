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

### 2. Setup you repo and start the project

You new plugin repo has been setup, we now will need to configure it to make it work for webdeck. First think first, pull down the repo. This can be made really easy with (Github desktop)[https://desktop.github.com/], but any other method works too (git cli or ssh). For this example we will use Github Destop to pull down the repo. Click the `Open with Github Destop` button.

<img width="450" alt="image" src="https://github.com/webdeckjs/webdeck/assets/1041335/c67eaeb4-d61d-45c7-bd0d-dc224964264c">

Github destop will prom you where to pull this repo too, I store all my repos under the `/Github` folder. But that totally up to you. Click the `Clone` button once you ready.

<img width="412" alt="image" src="https://github.com/webdeckjs/webdeck/assets/1041335/eb0b9bc9-2082-461c-b079-917ac69e0d6b">

You can now open this repo in you favore text editor, in my case I use Visual Studio Code.

<img width="481" alt="image" src="https://github.com/webdeckjs/webdeck/assets/1041335/f6c1777c-bcc3-4977-8cb8-7e06521cf900">

Once we open it, first thing first is to install all the dependencies. Make sure you have [nodejs](https://nodejs.org/en) installed and on version `20.x` or above (can run `npm -v` in you terminal to find out). You can open a terminal and in the root of the project run the command:

`npm run install`

This can take a few minutes. To talk a little about dependencies, we are using [react](https://react.dev/) as the fronted framework, [module federation](https://module-federation.io/) as the plugin system and [rsbuild](https://rsbuild.dev/) as the bundler. While the last two are not that important, `react` is, as you will be writing react code. If you never writen any react code, I would recommend to look at some tutorials online, its not very complicated if you understand basic javascript and html/css. Anyway, you will see a success message like this is everything is correct

<img width="380" alt="image" src="https://github.com/webdeckjs/webdeck/assets/1041335/1caa0881-876d-4e9e-8bfd-0fb97fd8e281">

To make sure everything is gone to plan, lets start the application. 

`npm run start`

You should see this message bellow.
 
<img width="565" alt="image" src="https://github.com/webdeckjs/webdeck/assets/1041335/9c226d8d-c9e3-4c9b-aa34-ed1e04d23594">

You can navigate to http://localhost:3003/ and see the running plugin.

<img width="540" alt="image" src="https://github.com/webdeckjs/webdeck/assets/1041335/a30dfc71-c7cb-418f-9027-fb4041cfb24f">

Congratulation, you have a running plugin. Next lets make it you own. Before next step, let stop the server. You can press `CTRL`+`C`.

### 3. Configuration the plugin.

Now you make have noticed the name doest match the one you provided. Lets update that, first navigate to the `./package.json` file and change the name to the name of the repo, in my example i call it hotlinker. 

<img width="273" alt="image" src="https://github.com/webdeckjs/webdeck/assets/1041335/592f902a-ff29-416a-879f-73d05fe6e4d9">

We also want to update the `App.js` component to have our new name.

<img width="299" alt="image" src="https://github.com/webdeckjs/webdeck/assets/1041335/d1e5bf83-906d-461e-aecf-f0f77080fc4f">

If we start the server again by running `npm run start` we should see the update name and id.

<img width="513" alt="image" src="https://github.com/webdeckjs/webdeck/assets/1041335/67dde24a-35ac-4bf7-a9df-bd9724085eb2">

<img width="357" alt="image" src="https://github.com/webdeckjs/webdeck/assets/1041335/033e6bff-51dc-40fd-8934-d19da84921d4">

As you can see there a Plugin url in you terminal/console. Let try that out in webdeck.org/, copy the link and lets add it as a plugin.

<img width="390" alt="image" src="https://github.com/webdeckjs/webdeck/assets/1041335/a5186528-b393-469c-99f7-f5d94cd9c014">
<img width="353" alt="image" src="https://github.com/webdeckjs/webdeck/assets/1041335/2f9aaf33-e3ef-418f-aae8-3ab579744bf3">
<img width="337" alt="image" src="https://github.com/webdeckjs/webdeck/assets/1041335/8ec2ca69-385d-4ca1-a131-36657aacfe14">
<img width="376" alt="image" src="https://github.com/webdeckjs/webdeck/assets/1041335/3b1c3d0d-a565-4910-8de7-37ad84c0617d">

You can not see you plugin has loaded succesfuly. whoohoo! Lets commit out changes, but before we do, lets update once last file to make the consumer of the plugin as easy as possible. Navigate to `Readme.md` file and change the first line to the name of you plugin.

<img width="224" alt="image" src="https://github.com/webdeckjs/webdeck/assets/1041335/cd16c945-c7ff-44f0-a143-9338e2dd7225">

Now lets create a commit and push our changes to create a build and test our live plugin.

<img width="275" alt="image" src="https://github.com/webdeckjs/webdeck/assets/1041335/d523ac80-39db-4483-82fe-ab60586bb6ee">

To push you changes, we can use Github Destop, (or terminal with `git push). In this case, ill use github destop:

<img width="466" alt="image" src="https://github.com/webdeckjs/webdeck/assets/1041335/0374a144-b950-4b4a-a0cd-e8fd88b2ca1d">

You can push you changes. Navigate to the github page for it to see you update name in the readme. Btw, once you push to master, you will notice that build has started: (orange icon). This template comes with a ci/cd pipeline already. So you code is compiled and ready to be consumed. You will see a green tick once everything is built.

<img width="317" alt="image" src="https://github.com/webdeckjs/webdeck/assets/1041335/3111ab96-7392-43f7-b171-af5f94504314">
....
<img width="421" alt="image" src="https://github.com/webdeckjs/webdeck/assets/1041335/af336c0d-ea6e-48c8-896c-b33923405896">

To finish the configuration and make the plugin consumable we first must setup Github Pages. Go into the setting on the repo and click on Pages.

<img width="331" alt="image" src="https://github.com/webdeckjs/webdeck/assets/1041335/e75ea818-d59d-45fb-ae61-7fbf8fa69aad">

From here we must choose `gh-pages` and click save. You should then after a few minutes reload the page and see you Github pages configured. Now lets finaly complete this setup by navigating back to the repo main mage and clicking on the gear icon on the right. 

<img width="318" alt="image" src="https://github.com/webdeckjs/webdeck/assets/1041335/e5db742c-04fd-4df9-99c3-87cb1acb5ce9">

Here we will click the tick box of github pages and also add a webdeck-plugin tag so its easier to be discoved.

<img width="606" alt="image" src="https://github.com/webdeckjs/webdeck/assets/1041335/25ffbef9-c52d-4d3e-b51d-9bd9faff14a8">

And that it, copy the repo link and paste into webdeck to test out that you live application is working.

Nice work!

### 4. Writing the plugin

Now that we got the plugin all configured and development environment setup, lets do some coding. Before we start there we must understand what going on in the main App.js file,

We have two function 

#### onPress (config) => void

This function fire when user click the button, this is the main piece of code to trigger something to happen, you can put anything here to trigger. Here we will open the link.

#### App ({ config, setConfig }) => FC

The App component to render to the screen, this should be all you config and setting the user can control. Her we allow the user to configure the link

--

Lets start with the App, we want an input to allow the user to choose what link to open, its very simple so here the code example:

```tsx
const App = ({ config, setConfig }) => {
  return (
    <div style={styles} >
      <h3>hotlinker plugin</h3>
      <div className="setting">
        <label htmlFor="link">link: </label>
        <input 
          type="text" 
          name="link" 
          placeholder="http://" 
          onChange={(e) => setConfig({ link: e.target.value }) } 
          value={config.link || ""} 
        />
      </div>
    </div>
  )
};
```

here we receve two vaues, `config` and a `setConfig` value, usual react state stuff, once input changes we store the new config under `.link` prop, we can then next open a new tab with that link, so here the simple code for onPress:

```js
export const onPress = ({ config }) => {
  if(config.link) {
    window.open(config.link, "_blank");
  }
}
```

and that it, test it out on webdeck and you will see it in action:

<img width="522" alt="image" src="https://github.com/webdeckjs/webdeck/assets/1041335/261a61f9-6ba7-4fdd-b62f-2f2220d4d0b8">


<img width="534" alt="image" src="https://github.com/webdeckjs/webdeck/assets/1041335/c5a6287e-400e-418d-922a-f2a4397a7bf7">

Push you changes and you have a working plugin anyone can use.

Have fun with you own plugin

---

Plugin url: https://github.com/Kivylius/hotlinker


