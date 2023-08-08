\documentclass{article}
\usepackage[english]{babel}
\usepackage[letterpaper,top=2cm,bottom=2cm,left=3cm,right=3cm,marginparwidth=1.75cm]{geometry}
\usepackage{amsmath}
\usepackage{amssymb}
\usepackage{graphicx}
\usepackage[colorlinks=true, allcolors=blue]{hyperref}
\title{On the Precision Feedback Pipeline Esteemer Algorithm}

\author{Patrick Galante \thanks{Based on the work of the entire Display-Lab Team}}
\date{August 2023}
\begin{document}
\maketitle

\begin{abstract}
In this short document we will discuss the goals of, context surrounding, and eventual outcomes of the algorithm we refer to as Esteemer, as well as propose an expression that may accomplish the goals of the Esteemer algorithm for the team to consider implementing. To get there, we will first review important aspects of the work already completed by the Display Lab team, and will leverage elements of the Precision Feedback Knowledgebase team's theory work, alongside some simple mathematics, to develop a theoretical and mathematical model to drive work towards a software implementation of the concept developed by our team and described in the Knowledgebase's collection of Vignettes. Apologies for the run-on sentence, math and English share a bit of a language barrier.
\end{abstract}

\section{Introduction}

Let's break down exactly what the algorithm needs to accomplish; to evaluate feedback options, yes, but fundamentally to rank inputs. We must, in order to rank one thing above another, be able to apply weighting to one input (in this case a message) above another. The Display-Lab team's prior work has created a number of considerations - factors to be weighted - that will be used to evaluate inputs, which we refer to as moderators. At days end, moderators are the constituent elements comprising the Esteemer algorithm, so an in-depth understanding of our targeted moderators is crucial context for the algorithm.

\section{Moderators}
Ranked in order of importance of their constituent weights in the prospective algorithm, the moderators we consider are listed below:

\begin{enumerate}
    \item Performance Trend Slope,    $\Delta_{\text{performance}}$
    \item Gap Size,    $G_{\text{performance}}$
    \item Feedback Preference,     $F_{\text{pref}}$
    \item Achievement/Loss Event Recency,  $t_{\text{event}}$
    \item Message Recency,  $t_{\text{message}}$
    \item Number Received,  $N_{\text{received}}$
\end{enumerate}
\newpage
\subsection{Performance Trend Slope}
What we notate in brief as \textbf{performance trend slope} refers to the rate of change in recipient performance level from the last month to the current month. This is of tantamount importance because we believe informing a provider of a recent rapid change in performance for a measure allows them to more easily see when a measure they are focusing on improving is doing so, or that their performance in a neglected measure is decreasing and needs attention. Arguably this may be the most important moderator in the algorithm, though gap size is also very important to a successful ranking. At the end of the day, however, this is a simple derivative, so we can express it as:

\begin{equation}\label{trend}
    \textbf{Performance Trend Slope} = \Delta_{\text{performance}} = \frac{\partial \text{Performance}}{\partial t}
\end{equation}

This is just a simple derivative of performance over time, but it can be simplified further; because we measure the change in performance over one month intervals, we can reduce our calculation to:  
\begin{equation}\label{trendSimp}
    \frac{\partial \text{Performance}}{\partial t} = \Bigl( \text{Performance}_{\text{\,current month}}- \text{Performance}_{\text{\,prior month}} \Bigr)
\end{equation}
\,
\subsection{Gap Size}
Gap size is another critical factor when weighting potential candidates (inputs) of the algorithm. We define gap size as the arithmetic difference in the current month's performance of the message recipient from any number of numeric benchmarks. This allows gap size to theoretically be any real number on the  closed set $[-90, 90]$. In implementation, gap size calculations add dimensions to the Esteemer algorithm that will need to be resolved, as a single performance percentage can generate gaps relative to each of the benchmarks implemented in the pipeline. This can be resolved prior to the ranking algorithm's evaluation by calculating all gaps, then assigning $G_{\text{performance}}$ as the smallest gap in the set of all gaps. 

We determine a gap size simply, with the following expression:

\begin{equation} \label{gapsize}
    \textbf{Gap Size} = G_{\text{performance}} = \bigl( \text{Benchmark} - \text{Performance} \bigr) \in [-90, 90]
\end{equation}

Where \textbf{Benchmark} is one of an array of numeric targets (integers), representing benchmark percentages (such as 90\%), which can either be determined arbitrarily as a \textit{goal} (comparator), or from a peer-performance-generated statistic we call a \textit{peer benchmark} (a type of \textit{social comparator});
\begin{equation*}
    \text{and}
\end{equation*}
Where \textbf{Performance} is a numeric percentage (integer) representing the current month's performance (for a specified measure) of the recipient provider. This performance is calculated by the expression:

\begin{equation*}
    \textbf{Performance} = \frac{N_{successful}}{\Sigma_{cases}} = \frac{\text{Cases successful by measure in past month}}{\text{Total cases in past month}}
\end{equation*}

For each measure, there is currently a single goal value and three peer benchmarks ($50^{\text{th}}$ percentile, $75^{\text{th}}$ percentile, and $90^{\text{th}}$ percentile), making the complete set of gap sizes number $4$ for each measure being evaluated. To resolve the dimensions of $G_{\text{performance}}$, we can use the following pseudocode:
\begin{equation*}
    \text{Where} \: G_{\text{performance}} = \begin{bmatrix}
        \| \text{50th Percentile Benchmark} - \text{Performance} \| \\
        \| \text{75th Percentile Benchmark} - \text{Performance} \| \\
        \| \text{90th Percentile Benchmark} - \text{Performance} \| \\
        \| \text{Goal Value} - \text{Performance} \| \end{bmatrix}
    = Gaps
\end{equation*}
\begin{verbatim}
smallest = 100
    for n in Gaps:
        if (Gaps[n] < smallest):
            smallest = Gaps[n]
    return smallest
Gaps = smallest
\end{verbatim}

\,

\subsection{Feedback Preference}
This preference value, $F_{\text{pref}}$, is a real integer which represents the message recipient's preference for a particular kind of performance feedback. User preferences are elicited by individual preference surveys, or may be assigned at an organizational level. This value can range from positive to negative, and can be used to weight the algorithm such that feedback messages that may have adverse effects on the recipient are de-prioritized. 
\begin{equation*}\label{pref}
    \textbf{Feedback Preference} = F_{\text{pref}} =\: \text{Preference utility value for X message}
\end{equation*}
\,

\subsection{Achievement/Loss Event Recency}
This is a real, positive integer which represents the time in months since the message recipient has had their performance pass a benchmark value, which we notate semantically in two ways.
\begin{itemize}
    \item A recipient's performance surpassing a comparator, called an \textbf{achievement} event.
    \item A recipient's performance falling below a comparator, called a \textbf{loss} event.
\end{itemize}
For convenience, we can refer to \textit{either achievement or loss events} in the algorithm as achievement, because the Display-Lab team is full of optimists, and because no causal pathway uses both achievement and loss events in order to provide feedback. As a simple integer tracked by the MPOG database, we can express achievement recency as:
\begin{equation*}\label{tevent}
    \textbf{Event Recency} = t_{\text{event}} =\text{Time since last achievement/loss event in months}
\end{equation*}

With that said, we require a binary switching term based on the causal pathway that Esteemer is evaluating to determine whether the $t_\text{event}$ calculation is run based on the most recent achievement or loss event. This can be incorporated in a separate code block, which is likely computationally faster if the causal pathways have some associated metadata to reference against and multiple candidate messages are being evaluated, as this strategy will lower the total number of calculations for each Esteemer iteration. Another way to integrate both of these terms is with separate terms $t_\text{achieve}$ and $t_\text{loss}$, which we can define as the time since the performance of the recipient last crossed a benchmark or goal value, either in the positive or negative direction respectively. We can modify the algorithm by re-defining our overall event recency term as:
\begin{equation*}
    t_\text{event} = \begin{bmatrix}
        B_\text{achievement} & t_\text{achieve} \\
        B_\text{loss} & t_\text{loss} \\
    \end{bmatrix}
\end{equation*}
Wherein $B$ represent boolean integers $\bigl(\therefore \; \in \{ 1, 0 \} \bigr)$ determined based on the causal pathway that the algorithm is currently evaluating. 
\,

\subsection{Message Recency}
Message recency, represented as $t_{\text{message}}$, is another simple integer which is real and positive, like achievement recency. It represents the number of months since the last time the message recipient received a precision feedback message with the same type of content as the current message candidate being evaluated. For instance, if a provider received a message congratulating them on their high performance for the measure SUS-04 four months ago, when we rank a message candidate that congratulates them on high performance in the current month for the measure SUS-04, we would expect $t_{\text{message}}$ to equal $4$.
\begin{equation*}\label{similar}
    \textbf{Message recency}=t_{\text{message}} = \text{ Time since receipt of a similar message}
\end{equation*}
\,

\subsection{Number Received}
Number received is shorthand for the number of times a message recipient has received a message generated from the same message template in the past. This is another simple integer, which is real and positive. We represent this value as $N_{\text{received}}$, and it is a value where the sign does matter when we talk about implementing it with the correct desired effects. We aim to provide candidates with insightful precision feedback, which means sending a variety of message types regarding a plethora of measures. We adjust the tuning coefficient (seen in the algorithm section) so that it is a negative number, which \textit{decreases} the weight of messages that the recipient has received repeatedly. 
\begin{equation}\label{numR}
    \textbf{Number Recieved}=N_{\text{received}} = \text{ Number of similar messages received (all time)}
\end{equation}
\,

\section{The Esteemer Algorithm}
To build up to the full algorithm, we can first break out the ranking algorithm into two seperate weighting expressions, which we can sum in the final expression. We first break out moderators related to the recipient's performance data qualities, which are the performance trend and gap size moderators. We will also take the absolute value of these moderators, as the algorithm should prioritize messages detailing a large trend and gap size, regardless of if that trend and gap are positive or negative respectively. We can also weight the overall data component with a tuning coefficient in the larger algorithm using a $C$ coefficient:
\begin{equation}\label{dataPart}
    \text{Data Component} = C_{\text{data}} \cdot F_{\text{pref}} \bigl( X_s \| \Delta_{\text{performance}} \| \bigr)\bigl( X_{gs} \| G_{\text{performance}} \| \bigr)
\end{equation}
\,
Here, $X$ and $C$ coefficients are weighting coefficients which reflect the relative importance of the associated moderator to the overall weight of the input Esteemer is ranking. In this notation scheme, we differentiate $X$ from $C$ coefficients for a reason; to denote how many moderators they impact. $C$ coefficients are applied to multiple moderators or a sum of moderators, whereas $X$ coefficients impact a single moderator.
\,
\,

We can similarly break out moderators that aren't as tied to performance data trends as they are tied to \textbf{performance history}. Our history component can be represented as a sum of the following:
\begin{equation}\label{history}
    \text{History Component} = C_{\text{history}}\biggl( \bigl( X_e \cdot t_{\text{event}} \bigr) + \bigl( X_m \cdot t_{\text{message}} \bigr) + \bigl( X_r \cdot N_{\text{received}} \bigr) \biggr)
\end{equation}

Again, note the tuning coefficients. We can describe the relation of the tuning coefficients relative to one another, now that we have them all shown:

\begin{align}\label{weights}
\begin{split}
    X_s > X_{gs} >&>> X_e > X_m > X_r\\
    C_{\text{data}} &> C_{\text{history}}
\end{split}
\end{align}

With these sets of equations (\ref{dataPart} and \ref{history}), along with the moderator $F_{\text{pref}}$, we can finally combine everything and represent the overall Esteemer ranking algorithm as the following expression:
\begin{equation}
     F_{\text{pref}} \biggl( \text{Data Component} \, + \, \text{History Component} \biggr)
\end{equation}
Which expanded gives us:

\begin{multline}\label{esteemer}
    F_{\text{pref}} \biggl( C_{\text{data}} \Bigl( X_s \| \Delta_{\text{performance}} \| \Bigr)\Bigl( X_{gs} \| G_{\text{performance}} \| \Bigr) \\
    + \\
    C_{\text{history}} \Bigl( (X_e \cdot t_{\text{event}}) + (X_m \cdot t_{\text{message}}) + (X_r \cdot N_{\text{received}}) \Bigr) \biggr)
\end{multline}

This can be expanded further, but equation \ref{esteemer} captures the intricacies of how the moderators interact and are tuned to weight the overall rank results. Further expansion is more of an academic exercise.
\\
Note that this is a one-dimensional expression, however in the software implementation of Esteemer, this will be applied across at the least an array of input message templates, where the software implementation will evaluate the weight matrix and return the message template associated with the largest Esteemer rank value, or a ranked list of message templates based on weight.

\end{document}