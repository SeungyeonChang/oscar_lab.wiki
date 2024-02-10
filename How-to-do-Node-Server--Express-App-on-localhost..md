## I will talk about how to do Node server Express App on localhost. 
### Created on Feb 9, 2024. By Seungyeon Chang.

# 1. You need to download Node.
<a href ="https://nodejs.org/en/" target="_blank">https://nodejs.org/en/</a> (Here is the link where you can download Node.)

![image](https://github.com/SeungyeonChang/oscar_lab/assets/142539186/77797cb1-99ac-475f-9326-f312617f1f12)

# Make sure that Git is downloaded.
<a href= "https://gitforwindows.org/" target="_blank">https://gitforwindows.org/</a> (Here is the link where you can download Git.)

![image](https://github.com/SeungyeonChang/oscar_lab/assets/142539186/a7618f31-2d81-47f7-9409-6a3d18f3d8f0)

# 2. Now we have Node and Git installed, now we need to create a new working directory.
1. Go to Visual Studio Code.
2. Open Git Bash in the terminal
3. Before start doing it, we need to check `Node.js` and `git`.
* `git -v` 
* `node -v`
4. After you check the versions for both.
![image](https://github.com/SeungyeonChang/oscar_lab/assets/142539186/cd3d30fe-38be-4f8a-8dbd-c55ef5a40796)

5. Now we need to navigate to where we like to work on our devbox.
* `cd Desktop`
* `cd repos` (now you are in the repos folder.)
![image](https://github.com/SeungyeonChang/oscar_lab/assets/142539186/d5a7b5ef-cf42-4edc-bc8f-8fca93af21e4)
6. Clone your repo
* `git clone ...` (... will be your HTTPS address from Github.)
![image](https://github.com/SeungyeonChang/oscar_lab/assets/142539186/9442a4f2-2851-47fb-a456-460d215d493d)

7. Go into the repository.
* `cd ...` (... will be the repository name. That way you can be in the repository in the main branch.)
![image](https://github.com/SeungyeonChang/oscar_lab/assets/142539186/bbfef9f8-7f66-4196-9f43-7b4f510d33c5)

8. Now, init node project & set up espress.
* `git status`
* `npm init -y`
* `npm i express`
* After we have done all of these, it will create 'package-lock.json' and 'package.json' files.
![image](https://github.com/SeungyeonChang/oscar_lab/assets/142539186/dd6f58c0-b86b-48ea-b5c3-c178e58ad094)

# 3. We need to make an app.js file and we need to put express code on the app.js
* `touch app.js` (You can make a file using this code)
* <a href="https://www.npmjs.com/package/express" target="_blank">https://www.npmjs.com/package/express</a> (You can go to this link to copy the code)
``` javaScript
const express = require('express')
const app = express()
const PORT = process.env.PORT || 3000;


app.get('/', function (req, res) {
  res.send('Hello World')
})

console.log('in the node console')

app.listen(PORT, () => {
  console.log('Example node listening at 3000')
})
```

# 4. Let's test if this local host is running.
* `node app.js` (Once you typed this code, you can see the computer is running the server')

![image](https://github.com/SeungyeonChang/oscar_lab/assets/142539186/8eaa417c-ee0a-4506-ae55-bdad37756517)
* <a href="http://localhost:3000/" target="_blank">http://localhost:3000/</a> (This link is the one that you should use to check the localhost.)
* Now you check it is running! It will show like this.

![image](https://github.com/SeungyeonChang/oscar_lab/assets/142539186/3ec6998a-bb68-4bde-b763-860e24e25534)
`ctrl +c` (To kill the node process)

# Congrats! 🎉
You finished the process building and test your web applications on localhost! 🥳



