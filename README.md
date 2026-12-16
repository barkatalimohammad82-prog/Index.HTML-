# Index.HTML-
.Creative mode
. creative core
.Creative create
.creaGit Marge
AdaptML (Adaptive Markup Language) is an open-source language designed to simplify web development. It includes a parser, AST, compiler, and runtime to help developers build structured, flexible, and modern web applications.
mohammad123.github.io
1.1 What is AdaptML?
AdaptML stands for Adaptive Markup Language. It is a custom, open-source markup language designed to make web development simple, powerful, structured, and developer-friendly.
AdaptML uses its own .aml file format and can be compiled into standard web technologies such as HTML, CSS, and JavaScript.
1.2 Main Purpose
The main purpose of AdaptML is to provide developers with a simple language for creating modern and adaptive web applications.
Its goals are:
Simple and readable syntax.
Developer-friendly coding.
Custom tags and elements.
Reusable components.
Dynamic web applications.
Animation support.
Responsive web design.
HTML, CSS, and JavaScript compilation.
1.3 AdaptML Version
Property
Details
Name
AdaptML
Full Name
Adaptive Markup Language
Version
9.0.0-Beta.3
File Extension
.aml
Language Type
Custom Markup Language
Architecture
Lexer, Parser, AST, Compiler
Output
HTML, CSS, JavaScript
License
MIT (if released under MIT)
Status
Beta
1.4 Basic AdaptML Syntax
Example:
<adaptml version="9.0.0-beta.3">

    <app name="AdaptML">

        <heading>
            Welcome to AdaptML
        </heading>

        <text>
            Adaptive Markup Language
        </text>

        <button>
            Get Started
        </button>

    </app>

</adaptml>
1.5 Basic AdaptML Tags
Tag
Purpose
<adaptml>
Main language root
<app>
Application container
<head>
Document information
<title>
Application title
<heading>
Heading element
<text>
Text element
<button>
Button element
<image>
Image element
<style>
Styling
<script>
JavaScript
<animation>
Animation
<router>
Navigation
These are proposed AdaptML tags; their compiler implementation defines their actual behavior.
1.6 AdaptML Compiler Architecture
AdaptML follows this compilation pipeline:
       AdaptML Source
             |
             v
         AML Lexer
             |
             v
         AML Parser
             |
             v
           AST
             |
             v
       AML Compiler
             |
             v
         AdaptCore
             |
             v
       HTML + CSS + JS
             |
             v
        Web Browser
1.7 AdaptML Core Components
1. Lexer.js
Converts AdaptML source code into tokens.
2. Parser.js
Reads tokens and checks the language structure.
3. AST.js
Creates an Abstract Syntax Tree.
4. Compiler.js
Converts the AST into web code.
5. runtime.js
Handles runtime functionality.
6. Router.js
Manages application navigation.
1.8 Example Output
AdaptML source:
  https://www.ChremoBeta.com
<adaptml>
    <app>
        <heading>Hello World</heading>
        <text>My first AdaptML application.</text>
    </app>
</adaptml>
Expected HTML output:
HTML
<div>
    <h1>Hello World</h1>
    <p>My first AdaptML application.</p>
</div>
1.9 Benefits of AdaptML
Easy to learn.
Simple syntax.
Custom language structure.
Extensible architecture.
Web application development.
Compiler-based output.
Open-source development.
1.10 Chapter 1 Summary
AdaptML v9.0.0-Beta.3 is a custom Adaptive Markup Language project intended to simplify structured web development. Its architecture uses a Lexer, Parser, AST, Compiler, and Runtime to transform .aml source code into browser-compatible output.
2.1 Introduction
AdaptML (Adaptive Markup Language) uses a structured, XML-inspired syntax for creating web applications.
It allows developers to write readable code using custom tags, attributes, elements, and nested structures.
The standard file extension is .aml.
2.2 Basic Document Structure
Every AdaptML document starts with the <adaptml> root element.
Example:
<adaptml version="9.0.0-beta.3">

    <app name="MyApplication">

        <head>
            <title>My First AdaptML App</title>
        </head>

        <body>
            <heading>Hello World</heading>
            <text>Welcome to AdaptML.</text>
        </body>

    </app>

</adaptml>
2.3 Root Element
The root element is the main container of an AdaptML document.
Syntax:
<adaptml version="9.0.0-beta.3">

    <!-- Application code -->

</adaptml>
Rules:
Every document must have one root element.
The root element is <adaptml>.
The version attribute identifies the language version.
All application elements belong inside the root.
2.4 Application Element
The <app> element defines the application.
Example:
<app
    name="AdaptML"
    type="WebApplication"
    version="9.0.0-beta.3">

    <heading>Welcome</heading>

</app>
Attributes:
Attribute
Description
name
Application name
type
Application type
version
Application version
2.5 Elements and Tags
AdaptML uses opening and closing tags.
Example:
<heading>
    Welcome to AdaptML
</heading>
Here:
<heading> is the opening tag.
Welcome to AdaptML is the content.
</heading> is the closing tag.
2.6 Attributes
Attributes provide additional information to elements.
Example:
<text
    id="intro"
    class="description"
    style="color: blue">

    Learn AdaptML

</text>
Common attributes:
Attribute
Purpose
id
Unique element identifier
class
CSS class
style
Inline styling
name
Element name
type
Element type
value
Element value
2.7 Nested Elements
An element inside another element is called a nested element.
Example:
<app name="MyApp">

    <section>

        <heading>About AdaptML</heading>

        <text>
            A custom markup language.
        </text>

    </section>

</app>
2.8 Comments
Comments help developers explain their code.
Example:
<!-- This is an AdaptML comment -->

<heading>Hello World</heading>
Comments should not appear in the generated HTML unless explicitly configured.
2.9 Self-Closing Elements
Some elements do not need separate closing tags.
Example:
<image src="logo.png" alt="AdaptML Logo" />

<break />
The parser should recognize self-closing elements.
2.10 Case Sensitivity
AdaptML should use consistent lowercase tag names.
Correct:
<heading>Hello</heading>
Avoid:
<HEADING>Hello</HEADING>
2.11 AdaptML File Structure
A suggested project structure:
AdaptML/
│
├── src/
│   ├── Lexer.js
│   ├── Parser.js
│   ├── AST.js
│   ├── Compiler.js
│   └── runtime.js
│
├── bin/
│   └── adaptml.js
│
├── examples/
│   └── hello.aml
│
├── dist/
│   ├── index.html
│   └── app.js
│
├── package.json
└── README.md
2.12 Syntax Rules
The basic AdaptML syntax rules are:
Use one root <adaptml> element.
Use properly nested elements.
Close every non-self-closing tag.
Put attributes inside opening tags.
Use quotation marks around attribute values.
Use comments for documentation.
Keep tag names consistent.
Use valid XML-style syntax.
2.13 Chapter 2 Summary
In this chapter, we learned:
AdaptML document structure.
Root elements.
Application elements.
Tags and attributes.
Nested elements.
Comments.
Self-closing elements.
Case sensitivity.
Project folder structure.
Basic syntax rules.
google
https://www.Chremo9Beta.com
Version 9.0.0-Beta.3
Chapter 3: AdaptML Language Syntax and Structure
3.1 Introduction
AdaptML is an open-source Adaptive Markup Language designed to make web development simple, structured, flexible, and developer-friendly.
It uses custom XML-style tags to describe application structure and content.
3.2 Basic AdaptML Structure
Every AdaptML application starts with the <adaptml> root element.
Example:
<adaptml version="9.0.0-beta.3">

    <app name="My First App">

        <head>
            <title>My AdaptML App</title>
        </head>

        <body>
            <heading>Hello World!</heading>
            <text>Welcome to AdaptML.</text>
        </body>

    </app>

</adaptml>
3.3 Important AdaptML Tags
Tag
Purpose
<adaptml>
Root element
<app>
Application container
<head>
Application metadata
<title>
Page title
<body>
Main content
<heading>
Heading text
<text>
Paragraph text
<button>
Interactive button
<image>
Image element
<footer>
Footer section
3.4 Attributes
Attributes provide additional information to AdaptML elements.
Example:
<app
    name="AdaptML"
    version="9.0.0-beta.3"
    status="beta">
</app>
3.5 Classes and IDs
AdaptML supports HTML-style class and ID attributes.
<heading id="main-title" class="title">
    Welcome to AdaptML
</heading>
3.6 Comments
Comments help developers explain their code.
<!-- This is an AdaptML comment -->

<text>Learning AdaptML</text>
3.7 Compilation
AdaptML source code passes through these stages:
AML Lexer – Converts source code into tokens.
AML Parser – Analyzes the syntax.
Abstract Syntax Tree (AST) – Creates a structured representation.
AML Compiler – Converts the AST into output code.
Runtime – Executes the generated web application.
3.8 HTML Output
The example AdaptML code can be compiled into HTML:
HTML
<div>
    <h1>Welcome to AdaptML</h1>
    <p>Learning Adaptive Markup Language.</p>
</div>
3.9 Chapter Summary
In this chapter, we learned:
AdaptML basic syntax.
Root elements and application structure.
Custom tags and attributes.
Classes and IDs.
Comments.
Lexer, Parser, AST, Compiler, and Runtime.
HTML output generation.
4.1 Introduction
The Lexer is the first major component of the AdaptML compiler. Its main responsibility is to read AdaptML source code and convert it into smaller meaningful units called Tokens.
A Lexer helps the compiler understand the structure of the source code.
4.2 What Is a Lexer?
A Lexer is a program that reads source code character by character and identifies:
Tags
Attributes
Attribute values
Text content
Symbols
Keywords
4.3 AdaptML Source Code
Example:
<adaptml version="9.0.0-beta.3">
    <app name="AdaptML">
        <heading>Hello AdaptML</heading>
        <text>Welcome to AdaptML!</text>
    </app>
</adaptml>
4.4 Lexer Output
The Lexer converts the source code into tokens.
Example:
[
  { type: "TAG_OPEN", value: "adaptml" },
  { type: "ATTRIBUTE", value: "version" },
  { type: "STRING", value: "9.0.0-beta.3" },
  { type: "TAG_OPEN", value: "app" },
  { type: "ATTRIBUTE", value: "name" },
  { type: "STRING", value: "AdaptML" },
  { type: "TAG_OPEN", value: "heading" },
  { type: "TEXT", value: "Hello AdaptML" },
  { type: "TAG_CLOSE", value: "heading" }
]
This is a simplified example of Lexer output.
4.5 Lexer Responsibilities
The AdaptML Lexer performs the following tasks:
Reads source code.
Identifies opening and closing tags.
Recognizes attributes.
Extracts string values.
Identifies text content.
Detects invalid characters.
Generates tokens for the Parser.
4.6 Lexer JavaScript Example
File: Lexer.js
export class Lexer {
    constructor(input) {
        this.input = input;
        this.position = 0;
        this.tokens = [];
    }

    tokenize() {
        const regex =
            /<\/?[\w-]+|[\w-]+(?==)|"[^"]*"|>|\/>|[^<>\s]+/g;

        let match;

        while ((match = regex.exec(this.input)) !== null) {
            this.tokens.push(match[0]);
        }

        return this.tokens;
    }
}
4.7 Lexer and Parser Connection
The AdaptML compiler follows this process:
AdaptML Source Code
        |
        v
      Lexer
        |
        v
      Tokens
        |
        v
      Parser
        |
        v
       AST
        |
        v
     Compiler
        |
        v
    HTML + JavaScript
        |
        v
      Runtime
4.8 Advantages of the Lexer
Makes source code easier to understand.
Separates code into meaningful tokens.
Helps detect syntax errors.
Makes parsing easier.
Improves compiler organization.
4.9 Chapter Summary
The Lexer is the first stage of the AdaptML compiler. It transforms raw AdaptML source code into tokens that the Parser can understand.
Key Concept:
Source Code → Lexer → Tokens
www.github.com/Mohammad123.io/Adaptml 
