# The Recursive Banana

This repository contains notes for a simple programming course that begins
with the Command Line Interface (CLI). Knowing about the CLI and how to use
it to interact with your computer should not be underestimated. From the
CLI the course very quickly begins instruction on web-technologies.

# Part 0: GutHub Account Setup

Please setup a GitHub Account, this is not really essential but it allows
you to see your work online for free. If you do not use GitHub you will have
to make appropriate changes in some parts of this tutorial.

# Part 1: Don't Bash my Banana you git

In this section we must learn some simple but important concepts and
terminology, if something here is not quite clear don't hesitate to ask
your favourite LLM, all the information here is readily available on the
internet and so most LLMs will be able to answer your questions.

## Install Git For Windows

If you are using Windows, install Git For Windows and start the git bash
shell. This is where you will type in the commands to change the files
in your repository and host your website.

## Folders and Directories

A directory is the same thing as a folder in the GUI metaphor, if you are
interested ask ChatGPT about the reasons why this concept has two different
names, it will probably not lie to you.

If you have just started bash you should see something like this:

    User@DESKTOP-999999 MSYSGIT ~
    $ _

This is the console and BASH is waiting for you to type a command. The
prompt gives you some important information:

    User <- This is your username
    DESKTOP-999999 <- this is the name of your computer
    MSYSGIT <- you can ignore this bit for now!
    ~ <- this is the current directory (shortened)

The `~` for the current directory is short-hand for your HOME directory
it is the place where all the files for your user are stored. In Windows
it is where "Documents", "Desktop" and "Favourites" are located.

## pwd

This command will show you the current working directory (or current
directory) the letters stand for **p**rint **w**orking **d**irectory.
Don't worry, this will not actually print anything, in this case print
simply means write it to the console.

Try it and you should see something like this:

    User@DESKTOP-999999 MSYSGIT ~
    $ pwd
    /c/Users/User

    User@DESKTOP-999999 MSYSGIT ~
    $ _

The output is the **PATH** to the current directory.

## ls

`ls` list the files in the current directory.

If you type `ls` then press enter you will see a long list of files and
directories (remember a directory is the same as a folder). Some of them
should look familiar: "Documents", "Desktop", etc.

Using the path from above (or see it again by typing `pwd`) open the
graphical folder list (from This PC) and then go to look at the same
location, you should see most of the same files and directories.

    /c/Users/User

    /c <- Drive C:
    /Users <- the Users folder
    /User <- this will be your computer username "Josh" or sth

Can you see all the same files and directories?

## cd

As we have discussed the command line has the concept of a working or current
directory, this is displayed in the prompt (the `~` character means `HOME`)
and can also be discovered with `pwd`. Every command that uses files will,
unless you tell it otherwise, use the current directory as the base. So when
we list the files using `ls` we are listing the files in the current
directory. It is also possible to list files in directories "underneath" the
current directory:

    ls Desktop

The above command will list all the files on your desktop.

To change the current directory, we can use the command `cd`:

    cd Desktop

Now the prompt will change so show something like this:

    User@DESKTOP-999999 MSYSGIT ~/Desktop
    $ _

This prompt tells us that we are currently in the Desktop subdirectory of
HOME. If you use the `ls` command notice that the files you see are the same
as when you listed files from the HOME (or `~`) directory and added
`Desktop`.

Moving around the file system like this is often called "navigating" the
filesystem so when you hear someone say "navigate to X" they are saying
change your working directory (current directory) to X.

## mkdir

For this next command we are going to make a folder, make sure you know
where you are before making the folder :-)

This command will make a directory, be careful with spaces! Most programmers
will avoid using spaces, **especially in file and directory names** it makes
life easier.

Since we are using GitHub pages to host our demo site we need to use a
very specific name for the repository:

`<your user name>.github.io`

The repository will exist inside a directory (folder) so first let's make
that folder:

    mkdir <your user name>.github.io

You can check now in the graphical file manager that a new folder has
appeared with the name entered above.

Then "go into" the directory:

    cd <your user name>.github.io

## git init

Git is a distributed version control system, for more detail on what that
means please ask your LLM of choice or Wikipedia as it is a bit out of
scope for this tutorial.

`git init` will initialise the repository in the current directory:

    git init .

The dot here means "this directory".

## git add

The `git add` command is used to stage the files we want to put into our
repository. Stage, in this case, means prepare. Unfortunately we do not have
any files yet to put into our repository.

## Basic HTML File

Now we need a basic HTML file, the below is the most basic HTML5 file that
I can think of, it contains all the basic components of a web page but will
certainly not look so pretty.

    <!DOCTYPE html>
    <html>
    <head>
    <meta charset="utf-8" />
    <title>Basic HTML Page</title>
    </head>
    <body>
    <h1>Heading 1</h1>
    <p>Paragraph</p>
    </body>
    </html>

Put this in a file called "index.html" the name of the file is important and
in Windows often the file extension is hidden. Check that the above is a
PLAIN TEXT document (encoded in UTF-8 if applicable) and saved with the
extension `.html`.

***TODO: Might be useful to make a video of this***

## git commit

## git log

## GitHub Account Setup

Github needs to know that your computer can be trusted to upload (or `push`)
the contents of your repository to your user account. To do this we need to
create a trust relationship between GitHub and your computer.

This is a good place to ask an LLM how to do something, a prompt to get some
detailed instructions might be:

***How do I create an SSH public private key pair on my computer using Git
for Windows and then add the public part to my GitHub account so that I can
push the contents of my repository to GitHub? I wish to use the Git Bash
command line to do this, give me step by step instructions.***

## git push

# Part 2: HTML

Here we will create a very basic HTML page and put it into our repository.

## Setup "GitHub Pages"

Ask ChatGPT how to setup github pages...

# Part 3: CSS

The HTML page created earlier is very basic, the output is very simple and
does not even follow the dark/light mode preferences set in the browser.
Now we will extend the HTML page to incorporate styles via a Cascading Style
Sheet (CSS).

For this first test we can keep all the style information and content in the
same file.

When someone talks about the section of an HTML document they are talking
about the text between the tags with that name. For example, if I have the
following HTML:

    <body>
    <h1>This is a title</h1>
    <p>This is some text in a paragraph.</p>
    <p>This paragraph has a <a href="#">link</a> within it</p>
    </body>

The `<body>` section contains 1 `<h1>` tag and 2 `<p>` tags so inside the
body section is anything after `<body>` and before `</body>` these two are
called the "body tags" they open and close the body section. In the same
way: the `<a>` tag represents a link (or anchor) and the text in the `<a>`
section (in this example) is: `link`.

Getting back to CSS...

In the `<head>` section of your HTML file add the following:

    <style>
    /* Basic CSS reset */
    *,
    *::before,
    *::after {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      line-height: 1;
    }

    img, picture, video, canvas, svg {
      display: block;
      max-width: 100%;
    }

    button, input, textarea, select {
      font: inherit;
    }
    </style>

The complete HTML file should now look like this:

    <!DOCTYPE html>
    <html>
    <head>
    <style>
    /* Basic CSS reset */
    *,
    *::before,
    *::after {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      line-height: 1;
    }

    img, picture, video, canvas, svg {
      display: block;
      max-width: 100%;
    }

    button, input, textarea, select {
      font: inherit;
    }
    </style>
    <meta charset="utf-8"/>
    <title></title>
    </head>
    <body>
    <h1>This is an HTML Header (1)</h1>
    <p>This is an HTML paragraph.</p>
    </body>
    </html>


