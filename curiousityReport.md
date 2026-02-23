# Node Package Manager (NPM)
## What is NPM?
NPM is used to manage dependencies in a JavaScript project. To beigin using NPM, you must first [download](https://nodejs.org/en/download) NodeJS.

It is also used to publish your code to allow others to use your code in their own projects. It will handle transitive dependencies and also inform users of vulnerabilities you report. More on that later.

## Making a project

After you have installed NodeJS, you can create your first project.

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
You will need an account on npmjs to publish your code. Go to [https://www.npmjs.com/signup](https://www.npmjs.com/signup) to create an account.