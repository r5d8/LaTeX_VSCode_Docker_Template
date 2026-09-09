# Latex environment template for Widnows

## Steps for installation
1. Install WSL (open the power-shell and type `wsl --install`)
2. Install Docker Desktop (or just Docker if you are already familiar with it) and set it up. Follow their instructions.
3. Install VSCode
4. Inside VSCode, go to Extensions (Ctrl+Shift+X) and install the [Docker](https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-docker) one.
5. Install also the [LaTeX Workshop](https://marketplace.visualstudio.com/items?itemName=James-Yu.latex-workshop) extension.
6. [OPTIONAL] Install the [Easy Snippet](https://marketplace.visualstudio.com/items?itemName=inu1255.easy-snippet) extension.
Once these steps are completed, you can now proceed to the usage steps.

**NOTE 1**: First time that you try to compile a pdf will take a while, as it will automagically download the docker container with the LaTeX compiler in it and many packages. Note that the container will use around 8GB of space. 

**NOTE 2**: The automatic download of the container does not show any progress bar, so if you prefer, you can also download it manually by typing in the terminal the following comand: `docker pull ghcr.io/xu-cheng/texlive-full:20251002`

### [OPTIONAL] Configuring the snippets
Some snippets I use that let me add pre-made blocks, like images or todo mesages.

In the snippet manager, add first the latex language.

Then, you can add the following snippets:
1. latfig
```latex
% @prefix latfig
% @description Figure environment for LaTeX including image, caption, and label.

\begin{figure}[H]
    \centering
    \includegraphics[width=0.5\textwidth]{./images/${1:image}}
    \caption[${3:short_caption}]{${2:caption}}
    \label{fig:${4:label}}
\end{figure}
```

2. tbf
```latex 
% @prefix tbf
% @description Make the text bold

\textbf{${1:text}}
```

3. todo
```latex 
% @prefix todo
% @description set a todo comment

\todo[${2:inline, }color = ${3:orange}]{${1:task}}
```

**Usage:** Inside the .tex file, type the command you have set as prefix, and then press tab. The block will appear. You can edit the fields that are expressed as ${nº:txt}, and move through them pressing tab. 

## How to use
1. Create a new repository using this one as a template. (If instead you don't want it as a root folder, you can instead just download the git and add it to your project where you want. Make sure that the `.gitignore` file and `.vscode` folder are included.)
2. Edit the files as you want to create your LaTeX document. (If you don't know what you should or should not edit, you can find more information about how to use LaTeX online.)
3. Open Docker Desktop
4. When editing a `.tex` file, use the green arrow inside VSCode to compile the PDF. You can also use `CTRL+S` to save the file and compile the PDF. 


**NOTE 3**: If Docker desktop is not running, an error will appear. Open Docker and compile again to make it work.