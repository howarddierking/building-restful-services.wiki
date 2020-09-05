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
    1. DEMO: infrastructure setup for the course (Docker compose) - e.g. “how the infrastructure will proceed”
    1. Introduction of a RESTful API - Neo4j
    1. DEMO: neo4j API
    1. Preview of upcoming modules
    1. Summary

1. Module 2 - Resource modeling
    1. Recap of the course goals and overview of module goal
        1. Goal of the module is to design a read-only resource model for RESTBugs
        1. Choose RESTBugs features that will drive the model
    1. Why do we model?
        1. Enables us to reason about our domain
        1. By reasoning about the domain, we can automate aspects the domain
    1. How to we typically model resources?
        1. Hierarchically 
        1. Walk through the example scenario
        1. Explain how you’re always one requirement change away from disaster
        1. This is because we conflate identity and relationship into the resource identifier
    1. How do we model using a graph?
        1. Walk through the example scenario
    1. Explanation of the process
        1. Goal is to enable us to quickly and simply "try out" different API choices without having to commit to an implementation
        1. The way to know whether a choice is a good one is to evaluate it through the lens of the client
        1. Therefore, the strategy is quickly make resources available and then build a client to consume them
        1. Create resources as static documents
        1. Use NGINX go serve those static documents as a Web API
            1. Great static file server
            1. Easy to spin up as a container
            1. Powerful configuration system which allows us to test out different settings for things like cache, response headers, content negotation, etc.
    1. DEMO: Create resources from a graph model
        1. Use vanilla JSON (this will then provide a starting point for exploring further in Module 3)
            1. show the very basic nginx configuration file that we will use to serve the static documents
            1. cURL the documents to illustrate the accessibility
                1. Make sure to show the cache headers since this will be a discussion point in the next section
    1. Is this RESTful? Does it matter?
        1. Client-Server - enables clients to update independent of server
        1. Statelessness - enables system resiliency and infrastructure evolution by making state explicit
        1. Cache
            1. mention that while the demo showed only the setting of simple cache headers, using nginx to test gives you the ability to do a lot more experimenting wrt cache settings and intermediary caching
        1. Uniform Interface - enables the server to update independent of clients
            1. Resources - named things, identified with URLs
            1. Representations - we've serialized resources to JSON in this case
                1. in this case, our representations are themselves resources (named things)
                1. there's nothing anti-RESTful about this; we've simply said that we've got resources that describe a document; those resources can then describe more abstract resources 
                1. we'll address this more when talking about content negotiation
            1. Self-Descriptive Messages - the documents (and therefore messages) have all of the metadata needed to process them
            1. Hypermedia - other resources are referenced with URLs that can themselves be dereferenced
        1. Layered System
            1. Intermediary components can be used to extend the system without impacting the clients or the servers
            1. Our use of NGINX to serve static illustrates the layered system concept as well - in this implementation, it sits on top of a file system, but it could sit over multiple Web servers and acting as a load balancer, cache, etc.
        1. Code On-Demand
            1. We are not emitting code on demand, but it's an optional constraint
    1. DEMO: Build a simple Web client to navigate the resources
        1. Don't want to muddy the waters using a markup framework like Angular or React - just JSON and plain old markup generation functions
        1. Focus on building out the dashboard page
        1. Insights that highlight the value of the process of getting to consumable
            1. Don't use dashes in JSON keys - they keep you from being able to use dot notation in client-side Javascript
            1. Async is really painful
            1. the model didn't capture workflow state!
        1. Add worfklow state
            1. Update individual bug resources to include state
            1. Update the index resource to specify the workflow states as pipelines
            1. Update the client
    1. Conclusion 
        1. The process of starting early, even with a read-only API enabled us to gain valuable insights early, before there was a bunch of work that might be thrown away
        1. *Async is hard* - promises can help, but it's still hard
        1. The design we have at the moment fits within the constraints of REST, but it doesn't really give us all the benefits yet. Especially independent evolvability. 
            1. This is most pronounced in that when we changed the server to accommodate multiple workflow states and pipelines, we caused quite a bit of churn on the client
            1. So at this stage, we have to address the question of whether REST can really deliver on the promise of client/server independent resolution or whether maybe we're still missing something

1. Module 3 - Representations
    1. Recap the state of the resource model
        1. Seems to be a complete picture of a basic bug management domain
        1. There are 2 major challenges with the implementation at present
            1. Resources are highly partitioned, which results in lots of async calls
            1. Changes to the server resources (like those required when we extended the data model to support workflow states) caused disruption on the client
        1. We also haven't yet dealt with the issue of API documentation
    1. Goals for this module, then
        1. Explore how media types can address some of the challenges that we have in the current resource model (from the perspective fo the client)
        1. Address pros/cons of different media types
            1. What's the goal?
            1. What's the impact on the server?
            1. What's the impact ont the client?
            1. Other impacts?
    1. Principles for representations
        1. Representation design is _not_ a side effect
            1. This typically happens when the representation is a generated artifact of a programming framework (e.g. object serialization)
        1. Client ignores what it doesn't understand
        1. The selection process should incorporate both the client and the server perspectives
    1. Review vanilla JSON media type
        1. What's the goal?
            1. [design goals](https://www.ietf.org/rfc/rfc4627.txt) were for it to be minimal, portable, textual, and a subset of JavaScript
        1. What's the impact to the server?
            1. Easy storage if using many document databases such as MongoDB
        1. What's the impact to the client?
            1. following lots of links means coordinating lots of async operations - and heavy async work is just difficult. It can also prove to be expensive from a network perspective.
            1. As a basic serialization format, there's no way to know what's a link vs. what's data. That comprehension logic has to be baked into the client code, creating coupling between the client code and the data.
        1. Other impacts?
            1. API documentation
                1. Vanilla JSON lends itself nicely to API markup languages like Swagger
                1. DEMO: Swagger documentation for vanilla JSON API definition
                    1. Create the documentation
                        1. API endpoints
                        1. Model definitions (JSON-schema)
                    1. Show how NGINX configuration can be updated to enable cross-origin calls from the online tool http://editor.swagger.io
                    1. Show how client is generated for swagger documentation
                        1. Option: editor.swagger.io + Browserify
                        1. Option: dynamic library that takes in the swagger file
                        1. What would the client look like as a result
                            1. instead of links, client code calls functions
                            1. resources need to be modified to include IDs - this is because the swagger client is all about calling functions rather than following links, and it needs parameters
                    1. Concclusions on swagger
                        1. Resource identifiers (URLs) are insufficient for working with a Swagger _client_ because it expects to be able to build up the URLs from data and templates. This means that you need to expose entity details like IDs for a usable client
                        1. While you can use Swagger and still have a RESTful system, you have to use it for only documentation. Once you go beyond that and use it for generating clients and/or servers, the requirement absence of support for the hypermedia aspect of the uniform interface makes this approach decidedly *not* RESTful
                        1. Concerns such as versioning are managed the same way as any code API. A change to the swagger doc (for either endpoint or model change) is a change in version. It's the moral equivalent of IDL or a C# interface
    1. HAL-JSON
        1. What's the goal?
            1. [HAL](http://stateless.co/hal_specification.html) provides a set of conventions for expressing hyperlinks in either JSON or XML
            1. Explanation of HAL's data model
        1. What's the impact on the server?
            1. DEMO: Representing RESTbugs as HAL-JSON
                1. Create server representations to show what our data model will look like represented as HAL
            1. Recap/thoughts
                1. HAL-JSON imposes top-level structural constraints on the serialized data model
                1. The top-level separation between embedded resources and links could prove brittle as the API evolves
        1. What's the impact on the client?
            1. DEMO: RESTbugs client to consume HAL resources
                1. One of the benefits of more specific media types like HAL is that there are client libraries written for them, so we'll get to see how much those help
                1. client - [hyperagent](https://github.com/weluse/hyperagent)
                1. Hyperagent appears to provide 2 main features
                    1. Use of promises to simplify async a bit
                    1. Ability to use Javascript dot notation to access data in the various HAL data sections - as well as the ability to dereference items in the links section
            1. Recap/thoughts
                1. The Hyperagent client library does bring some higher level coding constructs, and abstracts away the logic for dereferencing links
                1. Hyperagent seems like a pretty thin veneer over the raw JSON representation
                1. While Hyperagent uses promises to make async a bit easier, it doesn't significantly simplify the async problem
        1. Other?
            1. API documentation
                1. Describe how the more heavy-handed structural aspects of HAL-JSON end up bleeding into the Swagger documentation's models section
    1. JSON-LD
        1. What's the goal?
            1. Design goal is to provide a lightweight, JSON-based serialization for linked data
            1. While the full details of linked data are beyond the scope of this course, the big idea is that it lets us extend the graph-based approach that we used for resource modeling all the way to the individual properties of resources
            1. It's also fully valid JSON, so it can be treated like a regular JSON document
                1. with the added bonus that it provides a standard way for identifying URLs
        1. What's the impact on the server?
            1. DEMO: Updating RESTbugs representations for JSON-LD
                1. Demonstrate that we could introduce no changes to our vanilla JSON representations by simply specifying the right level of details in the @context
                1. Demonstrate the usefulness of going ahead and taking advantage of embedding JSON-LD's @id construct directly into the body of representations
                1. Show how @context can be supplied as a part of the document itself or specified/applied via header
            1. Recap/thoughts
                1. JSON-LD gives the developer the ability to choose the level of impact that the format imposes on representations
                1. There is some benefit to going ahead and making even links into their own objects consisting only of @id properties - this is to get longer term flexibility which we'll see more of next.
                    1. _TODO_: maybe - see if having a client always process the compacted view changes this
        1. What's the impact on the client?
            1. DEMO: Update RESTbugs client to consume JSON-LD resources
                1. Show how when JSON-LD semantics are added to the context, the representations can be consumed using the exact same client code used to process the vanilla JSON representations
                1. Show how the code can be modified to take advantage of the embedded @id documents
                1. _TODO_: lightweight client for resolving IDs when necessary
            1. Recap/thoughts
                1. A more involved context enables us to treat JSON-LD the same as the vanilla JSON client
                1. Even the modified resources to support embedded @ids require very little server change
                1. There is a JSON-LD client library that focuses on transformations; while it's focus is pimarily more around linked data, it can be useful for applying aspects of the @context in cases where @context is applied to a more vanilla JSON
        1. Other?
            1. API documentation
                1. Because JSON-LD is a very thin addition to JSON (and sometimes not at all), the impact to API documentation formats like Swagger is negligible
    1. Conclusion
        1. We've seen a process that enables rapid prototyping and experimentation with a few different content types
            1. Getting to consumable quickly is key
            1. Static files for representations get us there fastest
            1. Through this process, we not only were able to experiment with different representation formats, but also discovered some gaps in our resource model and were quickly able to correct those
        1. We've presented 3 different JSON-based content type, each with different goals
            1. JSON - serialize data in a way that can be easily parsed - especially in JavaScript 
            1. HAL-JSON - provide hypermedia semantics to JSON documents
            1. JSON-LD - serialize linked data to JSON
        1. We've evaluated some of the pros and cons of different serializations through the lens of building a real client
            1. Async coordination is challenging
            1. Client libraries don't add as much as we may have hoped
            1. Tools like Swagger may be useful for documentation, but make it easier to take an API in a non-RESTful direction
        1. And all of this was discovered just creating the first iteration...
  
1. Module 4 - Handling Change
    1. As with any software system, change is inevitable and comes in a variety of forms
        1. Unfortunately, the way that we tend to model and construct our APIs seems to make far too many assumptions about the relative stability of the world that those APIs operate in
        1. This module will examine change through 3 different scenarios
            1. Changing requirements - in this case, performance optimization
            1. Changing clients - how to support new clients with new representation needs - content negotiation
            1. Changing business - how to version
    1. Changing requirements: Optimizing the resources for the client
        1. While HAL and JSON-LD both address the problem of vanilla JSON not expressing links, we still have the 2 key problems addressed at the beginning of the module
            1. Resources are highly partitioned, and while link-driven, add quite a bit of complexity to the client in dealing with all of the async calls
            1. Changes to the server resources (like those required when we extended the data model to support workflow states) caused disruption on the client
        1. To create a simpler client, let's update the index resource so that it contains all of the data that the client will need to render the home page
        1. We'll do this for each media type and see which one is able to accommodate the changes with the least disruption to the client
        1. DEMO: Optimizing the JSON index resource
            1. Links are treated as string values in properties
            1. This means that to include additional details for those resources, we need to change all of the resources
                1. all string values need to become objects
                1. we need to create a property key for describing a link (taking a cue from HTML, we'll go with 'href')
                1. this impacts the client code
            1. Recap/thoughts
                1. Meeting this requirement change required changing the structure of the representations
                1. Server changes were significant enough to require changes to the client
                1. Changes made the client a good bit similar
                1. We had to introduce our own convention ('href') for identifying links
        1. DEMO: Optimizing the HAL-JSON index resource
            1. Change all of the server resources
                1. Links need to move to embedded resources 
                1. This needs to go all the way down the representation model
            1. Change the client
                1. Need to change the client code to look for values in a different part of the document
            1. Recap/thoughts
                1. Links and embedded resources are segmented at the top level of a representation
                1. This means that meeting this requirement involves moving JSON from one top level section to another
                1. This level of change on the server has a significant impact to the client code (moreso than either of the other 2 approachs)
        1. DEMO: Optimizing the JSON-LD index resource
            1. Remember when I said that one of the big idea with linked data is that it extends the graph all the way down to the individual properties?
            1. The implication of treating all levels of the model as a part of the same graph is that it frees the graph from the contraints of the set of documents
            1. Simply add the properties from the linked resource directly into the index resource
            1. Adjust the client code to consume those properties from the index rather than from following links
        1. Conclusion
            1. For 2 of the 3 representation types, the change on the server *required* changing the clients - which would require versioning the server in order to retain compatibiliy
                1. This is because those 2 (HAL and JSON) representations required structural change to the documents in order to meet the optimization requirement
                1. JSON-LD, by contrast, added information without changing structure; clients could choose to continue dereferencing links until ready to upgrade; this means that server versioning would not be required
            1. For JSON, string values in representations changed to objects, and a new term was created to represent links
                1. This was medium impact for the server and medium impact for the client
            1. For HAL-JSON, data that was found in the \_links section was moved to the \_embedded section; this flowed all the way down that hierarchy
                1. This had the highest impact on both the server and the client
            1. For JSON-LD, because we embedded @ids in the representation earlier, we simply added the properties that we wanted to display
                1. This had the lowest impact on the server and about the same level of client impact as vanilla JSON
    1. Changing clients: Content negotiation
        1. Over time, a succesfull API will get more and a more diverse set of clients
        1. These clients will inevitably have different needs with regard to the content types they require
        1. What is content negotitation?
            1. Strategies and mechanics for allowing clients to obtain different representations of a resource
        1. Styles of content negotiation
            1. Client-driven content negotiation
                1. Maximum control for clients
                1. Can be harder in that clients must be built to do the selection
            1. Server-driven content negotiation
                1. Generally easier for clients - attach an accept header and call it done
                1. Can have unexpected problems for clients in that it's not completely deterministic - the accept header many times contains a list of acceptable types and the server can choose to to return any of those types or a completely different one. 
        1. Principles for content negotiation
            1. The client is in control
                1. Be deterministic - avoid the situation where the client asks for something and gets back something else and therefore breaks
                1. This follows the design goal of REST's client-server and uniform interface constraints in that it enables clients and servers to evolve independently
            1. Maintain transparency
                1. Consistent with the uniform interface constraint
            1. Strategies should not be coupled with implementation details (e.g. frameworks, serializers, etc.)
            1. In general, follow the principles of the Web
        1. Strategies and tactics
            1. Mint new resources (e.g. URLs) for each representation
                1. Semantically, this decouples the abstract thing from the document or set of documents that describe that thing into different resources
                1. our approach thus far already aligns to this strategy!
                1. A graph-based approach to modeling can be extended in a straightforward manner to accommodate this change
                1. Each document resource emits link headers ('rel=alternate') specifying all other possible representations
            1. Mint new resources for the abstraction via extensionless URLs
                1. These core concept resources should be stable across all representations (and really across all versions)
            1. Enable server-driven content negotiation for requests made to the abstract resources
                1. Use the Accept header as input
                1. There are [different strategies here](https://www.w3.org/2001/tag/doc/alternatives-discovery.html) - they tend to come from the linked data community, though I'm taking some liberties for the sake of practicality
                    1. Strategy: respond with a 303 redirect for requests to the abstract resource to a default document resource
                    1. Strategy: respond with the content of a default document resource and provide appropriate headers to indiciate the resource identifier to the client
                        1. Make sure to include VARY header so as to not break caches (either on content-type or on canonical)
                1. For the sake of reducing network traffic (e.g. not having 2 requests for every one logical request), I'm going to promote the second approach in this course
            1. What about emitted links in documents?
                1. The linked data school of thought - always emit links to the abstract resources because those links could be shared with a client that has different requirements and should always be renegotiated
                1. I depart from this viewpoint in the context of API development in that in I believe the majority cases will have clients that want to negotiate the content type initially, but then stay with that same content type
                    1. I recommend emitting links that are typed to the negotiated document resource
                    1. There should also be a link in each of those documents to the abstract resource in the event that a client wants to get a "shareable" link
            1. Show the graph for what all of these links and relationships look like
        1. DEMO: Content negotiation
            1. NGINX configuration is already written in module5-a demo.conf file. Script out demo from that code
        
    1. Changing business: Versioning
        1. Preface
            1. If your API is oriented primarily around data rather than function, and if your clients are ignoring what they don't understand, you should not need to version very often compared to a more traditional "API"
        1. Conditions for versioning 
        1. Principles of versioning
            1. The version should be explicit and obvious to an observer
            1. Version selection should be explicit to the client
        1. Versioning practicalities
            1. Once a version is selected, it should be effortless to stay with that version across links
            1. Versioning should assume that a client can ignore what it doesn't understand
            1. Every change is a potentially breaking change to a client - hence, there's no need to use dot versions or semantic versions
            1. Because every version is a potentially breaking change, try not to do it often
            1. If a document is itself a resource, then creating a new version means simply creating a new document
  
    1. Conclusions
        1. The content type chosen for your representations can impact your versioning frequency

1. Module 5 - Managing State
    1. Introduce the demo
        1. Scenarios addressed
            1. Create and update issues 
            1. Make assignments
            1. Move through different workflow steps
        1. Technology
            1. We've com a long way using nginx to manage read only requests, but the amount of nginx configuration starts becoming cumbersome in trying to simulate mutations
            1. As such, we're going to start module 5 with a more traditional application architecture
                1. API layer in Node
                1. Back end database using rethink db
            1. We're not going to go into all the details of getting to parity with the static file API, but the code is available
    1. General challenges of managing state changes with REST
        1. The hypermedia constraint
            1. Go into the details of the challenges with the different hypermedia camps (custom profiles -- forms)
    1. State management with vanilla JSON
        1. Because JSON doesn't have any hypermedia affordances by itself, you as the designer need to either come up with your own if you want to drive state changes with hypermedia, or you can simply not follow the constraint and use an API definition language like Swagger to convey state change details out of band
            1. To be clear, this does make the API not RESTful
            1. It is understandable how developers arive at this place though when looking at some of the challenges in alternate approaches 
        1. Demo: JSON
    1. State management using HAL-JSON
    1. State management using JSON-LD + Hydra

1. Module 6 - Conclusion
    1. Reviewing the approach
        1. Modeling data as a graph provided more flexibility as we developed our understanding of the domain
        1. Implementing each representation as its own resources allowed us to apply the same graph model to the artifacts as to the abstractions
    1. Reviewing different implementation choices
        1. All of our APIs meet the definition of REST
        1. Approaches that over-emphasize prescriptive documentation and code generation tend towards not meeting the definition of REST
        1. Vanilla JSON 
            1. Easiest to implement on the server because the documents can be managed directly as entities using a document database
            1. Easy to build a client around using plain JavaScript
            1. Clients are subject to churn as the server changes because all comprehensions of links and data structures are baked into the client logic
        1. HAL-JSON
            1. Likely requires some kind of entity->representation on the server
            1. Client libraries exist work with HAL representations
            1. Clients are subject to churn as the server changes because data can be moved around between different top level objects
        1. JSON-LD
            1. Can store entities as JSON documents in a document DB (just like vanilla JSON)
                1. Context be embedded or managed and applied separately
            1. Client can be vanilla JSON or can transform using JSON-LD client libraries
            1. Clients more resilient to server change because of graph-oriented serialization format
    1. Stepping back
        1. So it's RESTful...is that helpful?
    1. DEMO: GraphQL on top of JSON-LD back end

## Beyond RESTful Services
