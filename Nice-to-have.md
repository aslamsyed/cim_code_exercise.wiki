# The following are not required but might be nice additions to the exercise.

### * Describe a fault tolerant deployment topology for your application, and the types of failures it would and would not be resilient to.
This application can be deployed easily in Pivotal Cloud Foundary. We can create multiple instances which can run in parallel with round robin topology. Some time JVM's my not respond due to major GC's or server and network outages.

### * Discuss the advantages and disadvantages of your persistence mechanism.
> Advantages: Mongo DB is horizontal scalable and has a flexible schema. Data can be automatically replicated across multiple clusters with no down time at all and it is highly scalable. 
> Dis Advantages: No Joins & Concurrency issues


### * Add a URL to return a list of all campaigns as JSON.
> Created a REST end point which returns all the campaigns
> http://ec2-35-166-199-169.us-west-2.compute.amazonaws.com:8080/ads/all

### * Add support for multiple ad campaigns per partner.
> Add a request parameter to the POST Ad Campaign API which will allow to add multiple ads to the partnerId like below
> http://ec2-35-166-199-169.us-west-2.compute.amazonaws.com:8080/ad?multiple=true