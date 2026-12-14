legacy data system is given  ec2 instance or data source 

policy is given 

we have to talk to our data 

is our data structured ---- yes ///  if no image pdf text formate 

relational db  api for usual analytics


querry deatils ----> 
based on location 
based on cordinate --> 
based on perishable 
seasonal heat spikes --> 
question based on heaat spikes 
based on weather conditions 
combination of above 

security agent does not intsert / delete the data 

what does it take to build this with securtiy in mind. 

data sources 

relational data base 
are we expected to see this data grow ? yes 
api ? mcp ---> tools for the data 
agent will be interacting with the mcp we need to create the tools we have to create tools 
then how many tools what tools 



text 2 sql --> 
cons : querry is not correct we will not get result
pros : not limited 

knowledge from sop 
rag chunking strategy -----> moditication / deletion strategy 

Rag chunking --> validating sourece information 

user>> agent >> semantic search >> rag as. tool >> response >. context > response

sop ingestion logic 

data policy 
md  >> chunking >> tspliter header section text splitter
txt >> chunking >> text splitter
csv >> chunking >> panda data frame >> row > dict > string > text splitter
xlsx >> same  as csv 
pdf >> chunking >> page >> text splitter

embedding > >> open ai embedding 

local llm >> embedding 


user is going to ask a question 
llm has diffrent tools tool 1 tool 2 tool 3 
compliance sop is one tool  as a parameter and then this will be search with pine conde embedding or stored vectors >> open ai 
search is also need to be open ai 

local ai >> embedding and searching with open ai embedding 

.env open ai embedding    we us this for search with openai embedding 
.env local ai embedding.  we use this for search with openai embedding 

2 diffrent index for the better stability 



chunks of the exact data 