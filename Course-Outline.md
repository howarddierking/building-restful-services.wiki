# Course Outline(s)

## Building RESTful Services

1. Module 1 - Overview
  1. Motivation for the course
  1. Motivation for the module
  1. Concept Recap
    1. Client-Server
    1. Statelessness
    1. Cache
    1. Uniform Interface
      1. Resources
      1. Representations
      1. Self-Descriptive Messages
      1. Hypermedia
    1. Layered System
    1. Code On-Demand
  1. Stepping back - the lens of the Web
  1. How the course will proceed - re-introduction of RESTBugs
  1. DEMO: infrastructure setup for the course (Vagrant/CoreOS) - e.g. “how the infrastructure will proceed”
  1. Introduction of a RESTful API - Neo4j
  1. DEMO: neo4j API
  1. Preview of upcoming modules
  1. Summary
1. Module 2 - Resource modeling
  1. Recap of the course goals and overview of module goal
    1. Goal of the module is to design a read-only resource model for RESTBugs
    1. Choose RESTBugs features that will drive the model
  1. How to we typically model resources?
    1. Hierarchically 
    1. Walk through the example scenario
    1. Explain how you’re always one requirement change away from disaster
    1. This is because we conflate identity and relationship into the resource identifier
  1. How do we model using a graph?
    1. Walk through the example scenario
  1. DEMO: Create the resources
    1. Use vanilla JSON (this will then provide a starting point for exploring further in Module 3)
    1. Graph includes the resource and the documents - will discuss extending the graph to the properties themselves when describing linked data and JSON-LD in module 3
    1. *TODO* - figure out whether we want to deal with the issue of separate resources for the abstract "named thing" and the document(s) that describe the thing
      1. gut feel at the moment is to deal with this when also dealing with the topic of content negotiation
  1. Is this RESTful? Does it matter?
    1. Restate the goals from a REST perspective
      1. Client and server should be able to update independently
        1. Client-server constraint enables the client to update indepedently
        1. Uniform interface constraint enables the server to update independently
      1. Caching should be possible at multiple layers of the system
        1. TODO: does NGINX give the ability to showcase cache management (both headers for client caching as well as intermediate caching)
      1. Intermediary components can be used to extend the system without impacting the clients or the servers
        1. Our use of NGINX to serve static illustrates the layered system concept as well - in this implementation, it sits on top of a file system, but it could sit over multiple Web servers and acting as a load balancer, cache, etc.
  1. DEMO: Build a simple Web client to navigate the resources
    1. Describe the design ("hybrid-SPA")
    1. Don't want to muddy the waters using a markup framework like Angular or React - just JSON and plain old markup generation functions
    1. Foocus on building out the dashboard page
    1. Insights that highlight the value of the process of getting to consumable
      1. Don't use dashes in JSON keys - they keep you from being able to use dot notation in client-side Javascript
      1. Async is really painful
  1. One really big insight: The model didn't capture workflow state!
    1. Drop back to the model and add state explicitly to the graph
  1. DEMO: Update resources to include state
    1. Create resources for the workflow state collections
    1. Update the index resource to specify the workflow states as pipelines
    1. Update the client
      1. Insight - wow - async is still really hard!
  1. Conclusion 
    1. The process of starting early, even with a read-only API enabled us to gain valuable insights early, before there was a bunch of work that might be thrown away
    1. Async is hard - promises can help, but it's still hard
    1. The design we have at the moment fits within the constraints of REST, but it doesn't really give us all the benefits yet. Especially independent evolvability. 
      1. This is most pronounced in that when we changed the server to accommodate multiple workflow states and pipelines, we caused quite a bit of churn on the client
      1. So at this stage, we have to address the question of whether REST can really deliver on the promise of client/server independent resolution or whether maybe we're still missing something
        1. To be addressed in the next module
1. Module 3 - Representations
  1. Recap the state of the resource model
  1. Content negotiation
  1. API Documentation
1. Module 4 - Managing State
1. Module 5 - Deployment and Conclusion

## Beyond RESTful Services

