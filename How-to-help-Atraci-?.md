Hi all, if you love Atraci and would like to provide some patches, please read this about what we did already and some guidelines. Hope this would make you work with us easily :smile: 

### I want to make Atraci better, what should I do now ?

Please check our [issue lists](https://github.com/Atraci/Atraci/issues) first and find anyone you like and start to write a patch for it ! If you already found one to fix, please left a message under the issue and we will put an **assigned** label for it to make the others know that someone is working on this issue.

### Landing rules

1. Please make sure your patch has been well tested at least on your platform or targeted platform mentioned in this issue.
2. Run `grunt build` then `grunt run` first to make sure your code would pass our linters.
3. File a Pull Request to Atraci and put fix #xxxxx on commit title or leave message about what you are going to fix in commit message with issue number. In this way, we can easily know which issue is going to be fixed when landing this patch.
4. We will start to test the patch and leave comments on your patch about what you can improve and make sure your coding style is aligned with us and nothing is broken.
5. After all of these, if your patch is approved, please help us squash all your commits into one ! After doing this, we can make our commit history more clean and we can easily find out what the regress is and backout any code that breaks our functionalities. If you are not familiar with this, don't worry, we already made one screencast for you ! [Please check it here](https://asciinema.org/a/11269).

### Some notes

* We use **coffeelinter** to make sure the codebase is aligned, so please try to follow. 
* If your patch is going to provide a new string, please help us add one more item in `l10n/en.ini`, and we will ask our community to help us translate them to the other languages. If you forget to do this, don't worry about that, we will try to fix them maybe once a month.

### I need help ! Where can I find you guys ?

Well, to be honest, Github is the best place to find us ! We won't be online all the time but will keep checking Github status. If you need real-time communications to clarify something, you can go to irc and find us there. But just to remind you first, we may not be there all the time and we won't keep histories on irc.