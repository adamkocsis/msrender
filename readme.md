# Google doc to quarto renderer

Google docs are good for collaborative writing, but they are not really optimal for technical stuff.
The purpose of this shell script is to facilitate the writing of quarto-compliant manuscripts with google doc.

## Requirements

- BASH, duh! No Windows, sorry - throw that junk away...
- [GNU sed](https://www.gnu.org/software/sed/)
- [pandoc](https://pandoc.org/)
- [quarto](https://quarto.org/)

## Usage

Name your project with a simple identifier. This will be `icosa` for the example.

### Have an appropriate google doc

- Here is an example google doc: [https://docs.google.com/document/d/1Nt2Df3_g2NDjQc1YxzPGfyl2r4FYhkgBn8m2yURcNK0/edit?usp=sharing]
- The name of the document has to be `icosa_ms`. The `ms` is the suffix, which is defined in the local `projects.config` file.
- Use the string:

`EVERYTHING-BEFORE-THIS-IS-REPLACED-WITH-QUARTO-HEADER`

where appropriate.

- You can write quarto/TeX expressions in the doc. 
- You can use normal google doc headers, formatting, etc. 

### Local project directory

The local `projects.config` is used to store the project directories. See mine for examples, the syntax is:
```
<project codename>:<path>:<suffix>
```

The local project directory must have a header file such as  `icosa_header.qmd`. This is where the quarto front matter is.


### Rendering

Download the google doc as `.docx` to your Desktop. Then run the instruction:

```
msrender icosa
```

This will:

1. Translate the doc to markdown with `pandoc`. It also does replacements with `sed` to make sure that the TeX expressions are properly escaped, tables are properly formatted and all divs are properly kept.
2. The header file is copied to the desktop and the markdown is joined with it.
3. The new, joint document is copied to the project directory. It is rendered with `quarto`, and the default application is used to open it.


* * *

## Changes

#### v0.1 Initial 

Creation of project, yaay!

