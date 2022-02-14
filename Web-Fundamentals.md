Day 1: Web Fundamentals
👋 Introduction
Welcome to Bootcamp! We’ve put together a great collection of events and materials to get you up to speed with the languages and technologies you’ll need to be a super-star developer at Full Stack and beyond.

Today, we'll be going through the basic tools you need to develop web applications. This includes using the command line, managing your projects with Git, using your browser's developer tools, and writing Javascript. Let's get started at the command line!
⌨️ Using the Command Line
In order to use Git and run programs, you will need to use the command line. The command line is the developer's portal into the computer; most programs and tools you will use as a developer will be accessed through the command-line interface (CLI). Mac users will use the Terminal, and Windows users will use Git Bash to complete this component.

Here are important terminal commands that you should be familiar with: 
cd: changes the directory that you are currently working in 
ex: cd ..
ex: cd “path/to/directory”
ls: displays the files and directories inside of the current directory 
ex: ls
mkdir: creates a directory inside of the current directory 
ex: mkdir newfolder
touch: creates a blank file of any type
ex: touch newfile.txt
pwd: print working directory 
ex: pwd
rmdir: remove an empty directory 
ex: rmdir “path/to/directory”
cp: copy a file to another directory 
ex: cp “filename” “newfilename”
mv: move a file to another directory 
ex: mv “filename” “path/to/new/file/location”
🌲 Git
Git is a version control system for code (similar to Google Docs/Drive). Version control lets you store old states, like save files, and iterate safely. For example, I try building out a new feature and then realize that it was a terrible mistake; with Git, I can easily roll back time for my project to a previous state, instead of hitting undo hundreds of times.

It's good to have a mental model of how Git works under the hood. Each project is represented in Git as a repository. A repository, or repo for short, tracks all of the states and changes of your code as you develop. As you add, edit, and delete files, the repository will capture those changes into history when you commit those changes.

Git repos can live both on your computer and in the cloud on websites such as GitHub; think of GitHub as a replica of your repo on a machine that anyone can access. Since it is not directly tied to your machine's version of the repo, and others may change the code without you knowing, you will have to push and pull changes to and from the remote repo.

With this model in mind, let's explore the Git commands you'll use:
How it Works
Create a repository
git init
Check repository status
git status - displays the current state of the working directory and staging area 
Add files to the repository 
git add <directory> - adds all files in the directory to the staging area 
git add <file> - adds a file to the staging area
Commit changes to the repository
git commit -m ‘message’ - creates a snapshot of the staged changes
Push or pull changes to or from a remote repository 
git push - uploads the local repository content to the remote repository 
git pull - downloads the remote repository content to the local repository 

If you would like to know more about Git/Github, check out this Git Workshop.
🧱 HTML
HTML or Hypertext Markup Language, allows the user to create and structure sections, paragraphs, headings, links, and blockquotes for web pages and applications. HTML is made up of elements. These elements have opening and closing tags and can be nested within one another. 
An opening tag will take the form <tag> and a closing tag will take the form </tag>.
There are also self closing tags which take the form <tag/>.

HTML elements can be passed attributes in the form <tag property=value>

Two very important properties are ids and classes, which are set through:
<tag id="id1" class="class1 class2">

These will be very useful when we get to CSS.
Essential HTML
While we love all HTML tags equally, some tags get more use than others, here are a few very common tags:
<!DOCTYPE> Defines the document type
<!--...--> Defines a comment
<html> Defines an HTML document
<head> Contains metadata/information for the document
<title> Defines a title for the document
<body> Defines the document's body
<h1> to <h6> Defines HTML headings
<p> Defines a paragraph
<span> Wraps a stretch of text
<div> Defines a box
<a> Defines a link
<img> Defines an image
<form> Defines a form
<input> Defines an input field
<button> Defines a button
<ol> Defines an ordered list
<ul> Defines an unordered list
<li> Defines a list item

Here is a list of all tags for your own reference.
Basic Example
<!DOCTYPE html>
<html>
<head>
<title>Page Title</title>
</head>
<body>

<h1>My First Heading</h1>
<p>My first paragraph.</p>

</body>
</html>
Example explained
The <!DOCTYPE html> declaration defines that this document is an HTML5 document
The <html> element is the root element of an HTML page
The <head> element contains meta information about the HTML page
The <title> element specifies a title for the HTML page (which is shown in the browser's title bar or in the page's tab)
The <body> element defines the document's body, and is a container for all the visible contents, such as headings, paragraphs, images, hyperlinks, tables, lists, etc.
The <h1> element defines a large heading
The <p> element defines a paragraph
🎨 CSS
CSS or “Cascading Style Sheets”, is a language that is used to style HTML documents. CSS uses selectors to select and style different types of elements. CSS can be written directly into HTML within a <style> tag, or it can be written in a separate document and imported.
Selectors
There are three main ways to select elements in CSS:

Classes
.class {...}

IDs
#id {...}

Element tags
tag {...}


Once we have selected the element or group of elements we would like to style, we are able to determine their styling. See a comprehensive list of attributes you can alter here. In general, you will be able to find what you need to change through Google, so we won't spend any space on it here.
Examples
Here, all <p> elements on the page will be center-aligned, with a red text color: 
p {
  text-align: center;
  color: red;
}

The CSS rule below will be applied to the HTML element with id="para1": 
#para1 {
  text-align: center;
  color: red;
}



In this example all HTML elements with class="center" will be red and center-aligned: 
.center {
  text-align: center;
  color: red;
}
🛠️ Chrome Dev Tools
When debugging a website, it can be super useful to inspect it as you develop and view it. The first tool you should ever reach for when debugging a website is your browser's developer tools; if you use Chrome, you may know them as Chrome DevTools.

To access the DevTools, right click anywhere on the page and click "inspect element". The two most important tabs are Console and Elements.

The Console tab shows you the output of your website. Whenever an error occurs or your website prints output, it will show up here. This is very useful later on when debugging the state of your application; by using log statements, we can peer into the data behind the site and debug issues.

The Elements tab shows you the structure and style of the website. In one panel, you can see HTML, and in another, you can see CSS; editing the values here will edit your website temporarily! So, this is a great way to experiment quickly with different CSS properties, or debug why something looks off.
☕ Javascript
Basic Syntax
Since the basic syntax of Javascript is quite similar to other languages you may have learned, we will simply present it below without any explanation.
Variables

// let
let variable = "this is var";
variable = "this is another";
console.log(variable);

// const
const constant = "this is const";
// constant = "this is illegal";
console.log(constant);

// primitives
let a = 10;
let b = 3.14159;
let c = true;
let d = "string";
let e = null;
let f = undefined;
Objects
// more complex stuff
let A = [1, 2, 3, 4];
let C = { cow: "moo", cat: "meow", dog: "woof", shark: true };
console.log(C["cow"]);
console.log(C.cow);

let D = {};
D[3] = "three";
console.log(D[3]);
D[3] = "four";
console.log(D[3]);
Math
let alpha = (1 + 1) * (2 / 4);
let beta = 10 % 3;

Control Flow
if (1 === 1) {
    console.log("This is true!");
} else if (1 == 2) {
    console.log("this is false ");
} else {
    console.log("Never!");
}
Loops
for (let i = 0; i < 10; i++) {
    console.log(i);
}

let count = 0;
while (count < 10) {
    count += 1;
    count++;
    console.log(count);
}

A = ["cat", "dog", "meow"];
for (const i of A) {
    console.log(i);
}
Functions
function my_func(a, b, c) {
    return a + b + c;
}

const my_other_func = (a, b, c) => {
    return a + b + c;
}
Classes
class Dog {
    constructor(legs, weight) {
        this.legs = legs;
        this.weight = weight;
        this.ratio = weight / legs;
    }

    bark() {
        console.log("woof");
    }
}

let sparky = new Dog(10, 150);
sparky.bark()

Destructuring
function foo() {
    return { giga: "dog", peta: "cat", kilo: "cerberus" };
}

const { peta } = foo();
console.log(peta);
Arrow Functions
const func = (message) => {
console.log(message)
}
Higher Order Functions
const dogs = [new Dog(10, 200), new Dog(10, 150) new Dog(8, 100)]

dogs.map((dog) => {
	console.log(“This dog has a ratio of” + dog.ratio)
})

smallDogs = dogs.filter((dog) => return dog.weight < 125)

smallDogs.map((dog, index) => {
	console.log(“Dog” + index + “has a weight smaller than 125.”) 
})
Promises
let promise = someAsyncFunction().then(
	(result) => {
return result + 1
})

🪢 Typescript
One of the largest drawbacks of using a dynamically typed language like Javascript is that many errors can arise when you don't know the types of the data flowing through your application. By using Typescript, we can be more confident in the robustness of our program. Think of Typescript like a layer on top of Javascript that gives you extra guarantees about the safety of your code.

In Typescript we can annotate our programs to let the compiler know what type that variable should hold. We can annotate variables and functions in the following way:

function f(a: number, b: string): number {
	const c: number;
	c = 10;
	return a + b.length;
}

If we were to assign c to a string, the compiler would complain. Or if we returned b, which we said was a string, the compiler would complain. Already Typescript can save us from a whole class of errors that would otherwise be caught when we run our program: type errors.

We can define types as arrays, objects, or unions of other types:

const numArray: number[]
const numMap: { [key: string] : number }
type numberOrString = number | string

We can also define custom types for use in Typescript:

interface User {
	name: string;
	id: number;
}

which can then be used like the types above.
🏋️ Exercise
Git
In this exercise, you'll set up Git, clone a repository, make a change to the code, and push it back up to GitHub! If you get stuck at any point in this process, please call over a mentor.

First, make sure you have a GitHub account and that you have Git installed. 

Next, accept this GitHub classroom link and clone the resulting repository onto your computer.

Once you are able to see the repository, open the code up in VSCode (or your editor of choice) and edit the README file with whatever you'd like!

Lastly, push your code back up to GitHub! When you see your changes online, you'll know you're finished.
HTML + CSS
Next, you’ll get to try writing some HTML and CSS on your own by building a UI element you’ve seen all over the web: the classic image card! Here is what you will build:
(Wow, it’s so beautiful!)

