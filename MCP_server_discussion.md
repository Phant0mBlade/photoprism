## Discussion for the MCP server

NOTE: This is all based on my understanding while going through the docs and flows proposed in those docs.

MCP Host - PhotoPrism ? ; MCP Server - ? ; MCP Client - ?

### Some codebase details

run a server with a different port in the same host.
having separate repo for mcp server may be better, but I am not rigid or anything on it.

Look at these implementation: https://hub.docker.com/mcp

We can have something similar for PhotoPrism, I am fine with either different repo or creating a server in the same repo. But most implementation I have seen have created a another repo.


### My points

Creating a server itself seems easy, creating tools and defining JSON templates is where the most of the work lies. Though even one or two concrete implementations can quicken the whole process.

We can also separate backend and frontend into two tasks/issues. One to implement server+client with tools, etc. And another to make changes/features in frontend to actually use this server(in this regard having a complete separate repo might be great)

We may and probably will need to discuss the tools and JSON templates. But one should be able to implement a simple tool and that implementation can be the skeleton for the rest of them without waiting for tool designs.


<!-- <b>ONE CAN IGNORE THE DETAILS BELOW<b>


### MCP Server

handling of "features" in the mcp server, such as tools, what type of tools are req. we do not need to discuss this right now, once we have the mcp server we can create tools as required. But it is necessary to keep it in mind in case we are looking for implementations.

- tools - basically functions that the llm can call
- resources - read access to DBs, APIs etc.
- Prompts - templates(includes tools to use, resource to access etc) for user query, not sure how will the template change with different user queries


#### Tools

2 main APIs - tools/list, tools/call

what tool to use and "different properties of the query" are specified as JSON

SIDENOTE: these are supposed to be used by the LLM model and not the user or the application. But MCP docs suggest human oversight by giving user options to tell which tools to use

#### Resources

expeceted APIs

- resources/list - list resources available ( do not know what it will show in case of MariaDB connection)
- resources/templates/list - list of resource templates(what are resource templates?)
- resources/read - read resource (which resource to read and how to specifiy to retrieve specific data)
- resources/subscribe - monitor changes in resources(understand what it suppose to do but how?)

this API also have a payload in form of a JSON template, where we define the path to resource, name(function name?), title, description, mimetype

SIDENOTE: "resource are application driven" very little understanding of this from mcp docs. I understand so far that "resource" gets information from some exposed READ APIs for the DBs or maybe through some direct connector to the database. In any case, security requirements are elevated at this point.

#### Prompts

expected APIs
- prompts/list - self explanatory
- prompts/get - get details of a prompt

we are expected to provide a way in UI so that these prompts are available to end user


#### general

While the docs suggest mutiple MCP servers, I cannot think of PhotoPrism requiring that.
For example,
if a user ask get me all vacation pictures for the last year
  - this could be handled by a single mcp server, having access to the relevant DBs in PhotoPrism(I do not know what exactly are they, but I will get to it once we have some concrete ideas of what to do.)

### MCP clients

The UX here will mostly be handled by frontend, backend will still provide APIs for client interaction.

features

- elicitation - request specific info/data from user ( I suppose this is the very first step )
- roots - this tells client which directory(doc lingo)/db to access for a particular query (this is what I understood)
- sampling - 

#### Elicitation

Dynamic way to ask for information from users. We should be able to pause the flow and ask for required info from user.
Say, a user provide dataA but the flow required one more dataB we should be able to pause the whole flow and ask the user for this information. BY flow here I mean the whole MCP flow which the user actually interact with.

In PhotoPrism(while a advanced), could be changing settings. Say user asked to remove a tag from some images we may need confirmation from user before proceeding. This is where elicitation will help, it will make sure that the flow ask user first and proceed after user have answered the query.

TL;DR - some actions may require explicit user permission or information before proceeding. elicitation help with that.

#### Roots

I do not have great understanding of this, yet.

#### Sampling flow

This seems to tell that server should not interact with any AI model rather client on behalf of the server should do this. It also make human interaction possible.
This is again a very basic understanding the whole text and flow are present [here](https://modelcontextprotocol.io/docs/learn/client-concepts) -->
