# api/bound-user-check  
  
possible statuses after this call are $\color{#5DD05D}{\textsf{productive}}$, $\color{#ADD8E6}{\textsf{unknown}}$     
  
## When $\color{#5DD05D}{\textsf{productive}}$ app is provided with this call  
  
we will set employee status to $\color{#5DD05D}{\textsf{productive}}$ if the app provided with this call is $\color{#5DD05D}{\textsf{productive}}$

With this call, we will set employee status to productive if the app provided with this call is $\color{#5DD05D}{\textsf{productive}}$, or if the app is not productive we should set it to $\color{#ADD8E6}{\textsf{unknown}}$ without making DB insert even if the app with this call is $\color{#F47A70}{\textsf{unproductive}}$ because mostly during the call of this app employee is not able to start $\color{#5DD05D}{\textsf{productive}}$ app.  