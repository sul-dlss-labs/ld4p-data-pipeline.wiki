The figure below depict the Architecture of our Data-Pipeline.
It shows that our Infrastructure is based on 3 mains technologies: (i) Spark Streaming, which ensure highly parallel and distributed (Cluster)  marc21 to bibframe transformation, as marc21 records are being streamed to it; (ii) Kafka which serves as a fault tolerant temporary buffer (messaging system) within the infrastructure, effectively decoupling Producer and Consumers; and (iii) Akka-stream which enables to write reactive stream based component to support fast fault tolerant data production and consumption of the data in and out of the pipeline

***

<a href="https://drive.google.com/uc?export=view&id=0BxePiQm-pAaMbGF4U1JPbHdiV0k"><img src="https://drive.google.com/uc?export=view&id=0BxePiQm-pAaMbGF4U1JPbHdiV0k" style="width: 500px; max-width: 100%; height: auto" title="Click for the larger version." /></a>


***

Zooming further in, we can see that the Architecture actually showcase 2 pipelining jobs, represented by the "Dump" components and the "Update" Components. This is because that's actually how the pipeline is support to work, first we replicate/transform the full dump of the Catalogue, and then propagate the new creation/update/Deletion on a continuous Basis. 

The reason those 2 pipelining jobs are separated, is because their requirements are different. Where, Processing a Dump of the Catalogue, do no ordering in which records is processed first, this actually matter when processing Continous Update/New Creation/Deletion. Indeed, in the later scenario, ......

