# esque - an operational Kafka ecosystem administration tool

In the Kafka world nothing is easy, but esque (pronounced esk) is an attempt at it.
Esque is a user-centric command line interface for Kafka administration. 

### ## Why should you care?
Some stuff is hard, and that is okay, but listing your kafka topics shouldn't be.
While adopting kafka at real.digital we noticed the immense entry barrier it poses to newcomers. We can't recount how often we wrote Slack messages asking for the script to check the status of topics or consumer groups. This is partly (but not only) due to a fragmented and unclear definition of tooling and APIs for kafka. In a wide array of administration tools, Esque distances itself by striving to provide Kafka Ops for Humans, in a usable and natural way. We feel that the goal of Esque embodies one of the Perl design principles: “keep easy things easy, and make hard things possible”. 

### ## Principles
Our driving objectives can be summed up through these five principles:
comes with batteries included,
feature rich,
robust,
insightful,
made by engineers for engineers

### ## Scope
Esque is focused on the Kafka ecosystem, including Kafka and any possible other service that is part of the kafka administration and maintenance procedures. This includes many aspects that fall under the category of common Kafka administration tasks.
Esque was developed with Unix distributions and Python 3 in mind. While we offer rpm and deb packages, the source code provided here should run on any modern operating system (not even Unix-based).

