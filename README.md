# Documentation Template LaTeX
Par _Etienne Caulier_

- Un template par projet


## Intégration code
| Nom        | Langage      | Nom de bloc `\begin` |
| ---------- | ------------ | -------------------- |
| C#         | CSharpcustom | `csharpcode`         |
| CSS        | CSScustom    | `csscode`            |
| HTML       | HTMLcustom   | `htmlcode`           |
| Java       | Javacustom   | `javacode`           |
| JavaScript | JScustom     | `jscode`             |
| PHP        | PHPcustom    | `phpcode`            |
| Python     | Pythoncustom | `pythoncode`         |
| SQL        | SQLcustom    | `sqlcode`            |


Code sans langage (commande shell / etc) :
```latex
\begin{lstlisting}[style=styleCode]
Bout de code ici...
\end{lstlisting}
```

Bout de code :
```latex
\begin{pythoncode}
print("Hello World!")
\end{pythoncode}
```

Import fichier code :
```latex
\lstinputlisting[
    style=styleCode,
    language=CSharpcustom,
    caption={texte}
]{mon_fichier.txt}
```