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

## mkdir

This command will make a directory, be careful with spaces! Most programmers
will avoid using spaces, **especially in file and directory names** it makes
life easier.

Since we are using GitHub pages to host our demo site we need to use a
very specific name for the repository:

`<your user name>.github.io`

The repository will exist inside a directory (folder) so first let's make
that folder:

    mkdir <your user name>.github.io

Then "go into" the directory:

    cd <your user name>.github.io

## git init

## git add

## git commit

## git log

## GitHub Account Setup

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


