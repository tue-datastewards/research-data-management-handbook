---
sidebar_position: 1
for_glossary: true
codata_uri: https://terms.codata.org/rdmt/organisation-of-data
---

# Data Organization

Proper data organization will enable you and others to find the correct version of the correct dataset quickly and easily. **Consistent and clear file naming**, **a logically arranged set of folders for storing data files** and **consistent version management** will all be helpful.

Note that, apart from keeping your file naming, folder structure and version management up-to-date, it is important to implement measures to prevent loss of your work. To that end, make sure to make regular backups, especially if you are dealing with dynamic or important data. Depending on the [storage solution](/docs/during-research/storage-and-sharing/), an automatic back-up may be available.

## File naming

Systematic file names will help you identify the correct datasets without having to open them. Good file names are:

- **Consistent:** based on file naming conventions
- **Distinctive:** distinguishing between various file versions and files with similar subjects
- **Indicative:** meaningful

The sequence of elements of which a file name is composed (e.g. subject/content description, date, version, file type, project number, research team) is relevant if you wish to sort your data files in any specific order. Compile a README file explaining the meaning of the file names, and keep it with your files and update it regularly.

Good practices for file naming:

- Do not use special characters (e.g., ~!@#$%^&\*:?). Most software does not accept these in filenames.
- Use filenames that are independent of folder names.
- Do not make your file names too long.
- Use leading zeros when using sequential numbering, e.g. 001, 002 , etc. This makes it easy to sort your files in alphabetical or numerical order.
- For date designations, use YYYY-MM-DD.
- Do not use spaces. Some software will not accept spaces in file names or require you to enclose the file name in quotes when you want to process it. Instead use:
  - Underscores, e.g. name_of_file
  - Camel case, e.g. NameOfFile
  - Dashes, e.g. name-of-file

:::tip
Establish a naming convention when working with collaborators and record it in your Data Management Plan
:::

## Folder structure

Not only are good file names important for quick and easy data file identification, so is a clear folder structure. Think of how you are going to arrange your research data (and other research-related documents) in folders and subfolders right from the start of your project. An arrangement in 3 layers will usually do. Try to avoid more layers. Ways to arrange your data files into folders may be by file type, method (e.g. interview, survey, experiment, observation) or type of material (e.g. data, documentation, publications). It is beneficial to capture your chosen folder structure in a README file or in a diagram for a visual representation.

Good practices for folder structure:

- Your folder structure must still make sense to you when you return from holiday. It should also make sense to your colleagues and should be machine-operable.
- A simple folder structure on a Windows machine could look like something like this:

```
projectName
├── README.txt
├── rawData
│   └── myData.csv
├── processing
│   ├── importableDatafiles
│   │   └── myDataCopy.csv
│   ├── code
│   │   ├── importData.py
│   │   ├── analyseData.py
│   │   └── createFigure.py
│   └── output
│       ├── resultRQ1.csv
│       ├── figureRQ1.png
│       ├── resultRQ2.csv
│       └── figureRQ2.png
├── documents
│   └── codebook.csv
└── temp
    └── tempData.csv
```

- Explanation:
  - **README** includes an overview of the files in the folder.
  - **/rawData** contains the input data. The content of this folder should remain untouched.
  - **/importableDatafiles** contains a working copy of the original data.
  - **/code** contains the code files.
  - **/output** contains the final output files that provide content for your paper. Consider creating a new subfolder for your figures.
  - **/documents** may contain codebooks, metadata files, the manuscript, etc.
  - **/temp** is where you can save temporary or intermediate files.
- Use relative path names in your code or define your paths at the top of the script. This will make it easier for someone else to use your code.

## Version management

While clear file naming and folder structure can be sufficient in version management, more complex studies (e.g. many documents, data and code) can require more sophisticated version management. For example, when you are **working with many collaborators** on a project, it can be difficult to keep track of the latest version, or to work on a document simultaneously. Solutions, such as using Git for version management, can be useful for these projects. Moreover, separate ongoing and complete work: identify milestone or master versions which cannot be altered or deleted and thus decide which versions to keep, for how long and how to organize them.

Good practices for version management:

- Remove non-relevant versions.
- Work with easy to manage number versions.
- Keep working versions separately from master versions.
- Make a table with all changes per version described.
- Use Git.
