# Node Package Manager (NPM)
## What is NPM?
NPM is used to manage dependencies in a JavaScript project. To beigin using NPM, you must first [download](https://nodejs.org/en/download) NodeJS.

It is also used to publish your code to allow others to use your code in their own projects. It will handle transitive dependencies and also inform users of vulnerabilities you report. More on that after future research.

## Making a project

After you have installed NodeJS, you can create your first project. Replace myNpmProject with a name that is unique and is also url-safe. For example mine is `jays-super-awesome-fibonacci`. When making something you plan on having other people use, it should be a decriptive name.

```sh
mkdir myNpmProject && cd myNpmProject
```
Then initialize the project using the defaults.

```sh
npm init -y
```

Now open the project in your code editor of choice. Here is what the file structure should look like:
![beginning](beginning.png)

You can see there is now a package.json file. This contains some information about your project. Since we used the -y parameter earlier, it will look like this:
![initial package](initialPackage.png)

We will update that later to be more useful. This is a great time to set up a [GitHub repository](https://docs.github.com/en/repositories/creating-and-managing-repositories/quickstart-for-repositories) for the project since we will want to use a feature GitHub provides later.

You should add a README.md to your project that describes it. This will show up both on GitHub and also on the Here is mine:
![readme](readme.png)

## Lets write some code
Ok, now we want to write some useful code. Since everyone needs to know fibonacci numbers, lets write that. Create an `index.js` file.

>[!NOTE]
> This code is really ineffecient. This is on purpose and will be dealt with later. 

```js
function fibonacci(n) {
    if (n <= 0) {
        return 0;
    } else if (n === 1) {
        return 1;
    } else {
        return fibonacci(n - 1) + fibonacci(n - 2);
    }
}

module.exports = fibonacci;
```

## Setting up an account to publish your amazing project
You will need an account on npmjs to publish your code. Go to [npmjs](https://www.npmjs.com/signup) to create an account.

You will also need to enable 2-Factor Authentication.
Click your account photo in the top right.
![account photo](2FA1.png)

Click Account with the gear icon.
<!-- ![Select Account](2FA2.png) -->
Click setup 2FA in the Two-Factor Authentication section. Mine is different because I already have it set up.

>[!IMPORTANT]
> You will get some recovery keys. It is super important that you save those in a place you won't lose them or forget where they are. They are the only thing that can let you back into your account should you lose your 2FA method.

![account page](2FA3.png)

Once you have done that, open the terminal and run:
```sh
npm login
```

Follow the instructions. This should open up a page in your browser and direct you on how to login.

Then run `npm publish`!

If you get an error like the following after attempting to publish, you probably didn't pick a unique package name.

```
npm error code E403
npm error 403 403 Forbidden - PUT https://registry.npmjs.org/react - You do not have permission to publish "react". Are you logged in as the correct user?
npm error 403 In most cases, you or one of your dependencies are requesting
npm error 403 a package version that is forbidden by your security policy, or
npm error 403 on a server you do not have access to.
npm error A complete log of this run can be found in: /Users/jay/.npm/_logs/2026-02-23T22_37_53_430Z-debug-0.log
```

Now you can see your package at npmjs.com/myNpmPackage. Mine is [here](https://www.npmjs.com/package/jays-super-awesome-fibonacci).

## Using the package
Now anyone in the world can use your code! To test this, go create a new project.

Once you are in your new project's directory run:

```sh
npm init -y
npm install jays-super-awesome-fibonacci
```

Replace `jays-super-awesome-fibonacci` with your own package's name.

Now make another `index.js` file with the following code:
```js
const fib = require('jays-super-awesome-fibonacci');
console.log(fib(3));
```

Then in the terminal run `node index.js`. 2 will be printed out to the console!

Congragulations! You just made, published, and used your first node package! What will you make next? Will you make the next hot web framework?