```
\newcommand{\gtuple}[5]{\draw[astyle] (#1, #3) -- (#2, #3) node[above=-1pt, pos=.5] {#4} node[pos=0, left=-2pt] {#5}}

%

\newcommand{\Dept}{\ensuremath{D}}
\newcommand{\Val}{\ensuremath{V}}
\newcommand{\rcosts}{\ensuremath{\mathbf{Cst}}}
\newcommand{\tuple}{\ensuremath{d}}

%

\begin{figure}[htb]
\setlength{\tabcolsep}{3pt}
\scriptsize
\subfigure[Ordered relation $\rcosts$ that stores the daily
costs.\label{sfig:runningexampleITA}]{
\begin{minipage}[c]{0.22\linewidth}
\vspace{0pt}
\begin{tabular}{l|lrc|}
  \multicolumn{1}{l}{} & \multicolumn{3}{@{}l}{$\rcosts$} \\
  \cline{2-4}
  & \Dept & \Val & T \\
  \cline{2-4}
  $\tuple_1$ & O & 1000 & [1,2] \\
  $\tuple_2$ & O & 950 & [3,3] \\
  $\tuple_3$ & O & 910 & [4,4] \\
  $\tuple_4$ & O & 330 & [6,6] \\
  $\tuple_5$ & O & 300 & [7,8] \\
  $\tuple_6$ & O & 400 & [9,9] \\
  $\tuple_7$ & P & 400 & [4,5] \\
  \cline{2-4}
\end{tabular}
\end{minipage}
\hfill
\begin{minipage}[c]{0.78\linewidth}
\vspace{0pt}
\begin{tikzpicture}[xscale=0.95] 
  \tikzset{astyle/.style =   {arrows=|-|, line width=0.8pt}}
  \tikzset{bstyle/.style =   {arrows=|-|, line
      width=0.8pt, densely dotted, color=black}}
  
  \draw (0.8,0) node[color=white] {.}; %dummy
  
  \tikzstyle{every text node part}=[font=\scriptsize];
  \draw[->] (1,0) -- (10.2,0) node[right] {$t$}; 
  \foreach \x in {1, ..., 10} \draw (\x cm ,-2pt) -- (\x cm,2pt);
  \foreach \x in {1, ..., 9} \node at (\x+0.5,-5pt) {\x};
  
  \gtuple{4}{5}{.3}{$O,910$}{$\tuple_3$};
  \gtuple{7}{9}{.8}{$O,300$}{$\tuple_5$};
  \gtuple{3}{4}{.8}{$O,950$}{$\tuple_2$};
  \gtuple{6}{7}{1.3}{$O,330$}{$\tuple_4$};
  \gtuple{9}{10}{.3}{$O,400$}{$\tuple_6$};
  \gtuple{1}{3}{1.3}{$O,1000$}{$\tuple_1$};
  \gtuple{4}{6}{1.8}{$P,400$}{$\tuple_7$};
  
\end{tikzpicture} 
\end{minipage}
}

\subfigure[Optimal $4$-segments for $\rcosts$.]{
\begin{minipage}[c]{0.22\linewidth}
\vspace{0pt}
\begin{tabular}{r|lrc|}
  \cline{2-4}
  &  \Dept & \Val & T \\
  \cline{2-4}
  $z_1$ & O & 1000 & [1,2] \\
  $z_2$ & O & 930 & [3,4] \\
  $z_3$ & O & 310 & [6,8] \\
  $z_4$ & O & 400 & [9,9] \\
  $z_5$ & P & 400 & [4,5] \\
  \cline{2-4}
\end{tabular}
\end{minipage}
\hfill
\begin{minipage}[c]{0.78\linewidth}
      \vspace{0pt}
      \begin{tikzpicture}[xscale=0.95] 
        \tikzset{astyle/.style =   {arrows=|-|, line width=0.8pt}}
        \tikzset{bstyle/.style =   {arrows=|-|, line
            width=0.8pt, densely dotted, color=black}}

        \draw (0.8,0) node[color=white] {.}; %dummy

        \tikzstyle{every text node part}=[font=\scriptsize];
        \draw[->] (1,0) -- (10.2,0) node[right] {$t$}; 
        \foreach \x in {1, ..., 10} \draw (\x cm ,-2pt) -- (\x cm,2pt);
        \foreach \x in {1, ..., 9} \node at (\x+0.5,-5pt) {\x};

  \gtuple{3}{5}{.3}{$O,930$}{$z_2$};
  \gtuple{6}{9}{.8}{$O,310$}{$z_3$};
  \gtuple{1}{3}{.8}{$O,1000$}{$z_1$};
  \gtuple{9}{10}{.3}{$O,400$}{$z_4$};
  \gtuple{4}{6}{1.3}{$P,400$}{$z_5$};
  
      \end{tikzpicture}   
    \end{minipage}
    \label{sfig:runningexamplePTA3}
  }
  \caption{Input relation and optimal $5$-segments.}
  \label{fig:examplerelation}
\end{figure}
```