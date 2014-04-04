* [Tutorial](#tutorial)
    * [How to add annotations?](#how-to-add-annotations)
    * [How to fetch existing annotations?](#how-to-fetch-existing-annotations)
    * [Find similar publications](#find-similar-publications)
    * [In case of issues](#in-case-of-issues)
* [Installation Guide](#installation-guide)
* [Changelog](#changelog)

## Tutorial
Please follow the [installation guide](#installation-guide) in order to get started. Then open a PDF file from the "Open File" on the toolbar of the Semann tool.

Now you can start annotating...
###How to add annotations?
Select text in the PDF file, it will appear in the "Subject" field. 

Fill in the "Property" and "Object" fields. Properties denote the connection type between the selected text and its subject, eg "is about", "related to" etc. Subjects are classifications of the selected text in relation to its properties, eg "computer science", "company" etc. You can type your own values or use existing ones in the database. It is best to reuse existing values if they suit the purpose - this gets better results with the similar publications functionality. NB! Since you are running on a local copy of your database you need to add some annotations first for the suggestions to become available. When all three fields are filled, click on "Add annotation" button. The triples get now uploaded to the database.

![add](https://cloud.githubusercontent.com/assets/5968369/2618934/35e4d28a-bc28-11e3-999d-4424d2dfafa3.gif)

###How to fetch existing annotations?
You can fetch existing annotations for the open file by pressing on the "Fetch annotations" button. This fetches all existing annotations for the given file added by you or anyone else and displays them as highlights in the PDF file.

![fetch](https://cloud.githubusercontent.com/assets/5968369/2618930/2ca19532-bc28-11e3-9ae8-0a7ee14560f3.gif)

###Find similar publications
The current functionality of this is still in early stages. Pressing "Find Similar" button returns results if there exist annotations for other files in the database that are associated to matching objects in the open file. To check which objects there are for the current file, press the "Fetch annotations" link and see the values in the last column. Returned results are ordered in descending order of importance. That means that files with a higher count of matching objects are displayed at the top of the list.

![similar](https://cloud.githubusercontent.com/assets/5968369/2618920/22ebd35e-bc28-11e3-86e4-1f07e281fea2.gif)

###In case of issues
This is an early prototype and you might still run into issues. We ask you to please register them as [new issues](https://github.com/AKSW/semann/issues?labels=&milestone=&page=1&state=open) so they can get solved. Include a detailed description of the behaviour and if possible add the logs from the console window (F12).

## Installation Guide
TODO

## Changelog
[v1.0](https://github.com/AKSW/semann/issues?milestone=1&page=1&state=closed) - 04.2014, current milestone