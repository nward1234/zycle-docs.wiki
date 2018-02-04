
*The following instructions are for MAC OS and may work on Linux.*

See also: [Angular QuickStart](https://angular.io/guide/quickstart)

### Install Node Version Manager (NVM)

```
$ curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.33.8/install.sh | bash
$ . ~/.bash_profile
$ nvm --version
```

See also: 

* [http://nodesource.com/blog/installing-node-js-tutorial-using-nvm-on-mac-os-x-and-ubuntu/]
* [https://github.com/creationix/nvm]

### Install Node.js using NVM

```
$ nvm install node
$ nvm use node
```

### Install the Angular Command Line Interface (CLI)

```
$ npm install -g @angular/cli
```

### Creating a new Angular project using the Angular CLI

```
$ ng new my-app
```

### Running the App

```
$ ng serve
```

* Go to [http://localhost:4200/] in a browser

### Run unit and functional tests

```
$ ng test
$ ng e2e
```
