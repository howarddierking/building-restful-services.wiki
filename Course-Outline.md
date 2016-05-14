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

Recap of the course goals and overview of module goal
Goal of the module is to design a read-only resource model for RESTBugs
Choose RESTBugs features that will drive the model
How to we typically model resources?
Hierarchically 
Walk through the example scenario
Explain how you’re always one requirement change away from disaster
This is because we conflate identity and relationship into the resource identifier
How do we model using a graph
Walk through the example scenario
DEMO: Create the resources - show that they can be accessed with cURL
Graph includes the resource and the documents (of different types that describe the resources)
TODO TODO TODO TODO
Module 3 - Representations
Recap the state of the resource model
Module 4 - Managing State
Module 5 - Deployment and Conclusion
