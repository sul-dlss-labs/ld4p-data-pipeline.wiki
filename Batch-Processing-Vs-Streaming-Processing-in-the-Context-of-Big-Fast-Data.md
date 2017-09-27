Our Infrastructure is effectively a stream processing infrastructure. Indeed, wether we process the full Dump of our Catalogue which is a finite set of Data or the Continuous Update coming from the Catalogue which is an unbounded set, we are in both scenario performing stream processing. 

This is noticeable first by the fact that while spark provide an API for batch process we don't not use it, we only use spark streaming. We stress that fact here, because a confusion usually happen as to what constitute a batch process vs a streaming process. 

In the context of Big Data / Fast Data infrastructure, the difference is not in the bounded or unbounded nature of the dataset size, but in the nature of the operation being performed on the data. The following illustrate it: 

-If for a specific operation let say an analytical operation one require to load all the data in memory then that job will be a batch job. 

-If however the data can be consumed and processed by chunk because of the nature of the operation or the requirements (We want result as they come or over period of time), then that job is a streaming job. 