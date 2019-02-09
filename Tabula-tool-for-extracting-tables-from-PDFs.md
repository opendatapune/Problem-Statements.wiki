Tabula is an excellent open source tool for extracting tabular text-based data from PDFs.

## Installation
- **Java** should be installed on your machine. https://www.java.com/en/download/ (may have to restart system once to ensure it's installed. Open command prompt and enter `java -version` to check.)
- Install **Tabula** : https://tabula.technology/ (all OS’s)

## Startup
- As per OS, start Tabula on your machine.
- - If you're on ubuntu/linux, then open the readme file to get the command.
- If it doesn’t automatically open in your borwser, you can open : http://127.0.0.1:8080

## Troubleshooting
- On Ubuntu machines, get the .zip for linux, unzip to find a .jar file, and use this command on terminal: 
```
java -Dfile.encoding=utf-8 -Xms256M -Xmx1024M -jar tabula.jar
```

- If port `8080` is occupied on your machine by something else (like Oracle DB), then get the .zip version of Tabula (the one given for linux OS) and unzip it, open up command prompt, navigate to the folder where the .jar file is, and start with a different port number using this command:
```
java -Dfile.encoding=utf-8 -Xms256M -Xmx1024M -Dwarbler.port=9999 -jar tabula.jar
```

- See https://github.com/tabulapdf/tabula#using-tabula for more troubleshooting.


## Video
- A Tabula walkthrough video on youtube : https://www.youtube.com/watch?v=of9680dgqIc

## Further exploration regarding PDFs 
- Tools to combine or split PDFs : https://www.pdfill.com/pdf_tools_free.html , and you can search online for "PDF combine" etc. 
- In Tabula, if your pages are identical-structure then you can apply same selection to all - pages and extract the data combined.
- Tabula has Script export function. If you have identical PDFs, you can run shell commands in batch mode
- For command-line PDF combining in Linux, see : https://stackoverflow.com/a/11280219/
- Can use excel/calc formulae to populate additional columns or auto-generate batch commands
- Can use **OpenRefine** tool for further data cleaning once you have extracted from PDF.