## Overview

We use [Akka-stream](http://doc.akka.io/docs/akka/2.5/scala/stream/index.html) do build Reactive Stream Based mico-services to both produce to and consume from the pipeline. These components are necessary to produce fast enough to the pipeline and consume fast enough from the pipeline. The [Akka-stream](http://doc.akka.io/docs/akka/2.5/scala/stream/index.html) library enable to write very complex asynchronous processing graph that make an optimal use of the multi-core architecture of the node on which the final component is deployed, to provide for highly concurrent component with automated back-pressure.

## Introduction to Reactive Stream


* [Reactive Revealed](https://info.lightbend.com/webinar-async-and-message-vs-event-driven.html?utm_source=website&utm_medium=learn-resource-center&utm_campaign=WBN-2015-07-30-Async-and-Message-vs-Event-Driven&utm_term=none&utm_content=none&_ga=2.197098154.74508282.1504728931-760865218.1504409379)

* [Understanding Akka Stream, Back Pressure and Asynchronous Architecture](https://info.lightbend.com/webinar-understanding-akka-streams.html?utm_source=website&utm_medium=learn-resource-center&utm_campaign=WBN-2016-06-23-Understanding-Akka-Streams&utm_term=none&utm_content=none&_ga=2.197098154.74508282.1504728931-760865218.1504409379)


* [Exploring Reactive Integration with Akka Stream, Alpakka, and Kafka](https://info.lightbend.com/webinar-exploring-reactive-integrations-with-akka-streams-alpakka-and-kafka.html?utm_source=website&utm_medium=learn-resource-center&utm_campaign=WBN-2017-Jan-Exploring-Reactive-Integrations-with-Akka-Streams-Alpakka-and-Kafk&utm_term=none&utm_content=none&_ga=2.261577355.74508282.1504728931-760865218.1504409379)

* [Learn Lesson from Paypal: Implementing BackPressure with Akka Stream and Kafka](https://info.lightbend.com/webinar-lessons-learned-from-paypal-back-pressure-with-akka-streams-and-kafka.html?utm_source=website&utm_medium=learn-resource-center&utm_campaign=WBN-2016-Nov-Fast-Data-Lessons-Learned-From-Paypal&utm_term=none&utm_content=none&_ga=2.261577355.74508282.1504728931-760865218.1504409379)

* [Mastering AKKA - Chapter 6 - Going with the Flow with Akka](https://www.packtpub.com/application-development/mastering-akka)

* [Akka in Action - Chapter 13 - Streaming](https://www.manning.com/books/akka-in-action) 


## Illustration

-The project **ReactiveConsumers** and **ReactiveProducers** contains the components that make use of AKKA-Stream

-For a easier introduction, and to play around with, check the projects **ReactiveFolderCopier, ReactiveFolderReader, ReactiveKafkaFsProducer** within the Demos projects which aggregate all our demos.

-[Our Demo Introduction to Reactive Streams backed by the Demo project mentioned above](https://www.youtube.com/watch?v=KlNs9z5YdyY&feature=youtu.be)