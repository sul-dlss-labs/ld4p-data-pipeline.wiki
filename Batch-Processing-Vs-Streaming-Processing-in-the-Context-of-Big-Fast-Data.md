Our Infrastructure is effectively a stream processing infrastructure. Indeed, wether we process the full Dump of our Catalogue which is a finite set of Data or the Continuous Update coming from the Catalogue which is an unbounded set, we are in both scenario performing stream processing. 

This is noticeable first by the fact that while spark provide an API for batch process we don't not use it, we only use spark streaming. We stress that fact here, because a confusion usually happen as to what constitute a batch process vs a streaming process. 

In the context of Big Data / Fast Data infrastructure, the difference is not in the bounded or unbounded nature of the dataset, but in the nature of the operation being performed on the data. The following illustrates it: 

-If for a specific operation, let say an analytical operation, one require to load all the data in memory, then that job will be a batch job. E.g. Finding the percentage of student that succeed in one go (Bachelor to Master) in the past 5 years. 

-If however the data has to be consumed and processed by chunk because of the nature of the data (e.g. unbounded set) or the requirements of the operation (e.g. we want result as they come per time period), then that job is a streaming job. 

Our pipeline is focused on performing an ETL operation. The Dump Scenario can be handle both ways. The Update Scenario, by the nature of its data, can only be handle by chunks. We have therefore decided to use a streaming approach for both. This way the same process can be reused for both the finite case (Dump) and the unbounded case (Update), where the finite case is dealt with as a sub-case of the unbounded case. Beside, in dealing with the Dump Scenario, it is less costly in term of memory and allow to have result immediately after we start the process **(_Note, although they are both streaming process, in practice the Parallelization factor is different for both given their respective requirements_)**.