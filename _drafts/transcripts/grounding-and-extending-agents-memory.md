# Grounding and Extending Agent Memory with RAG

We want to use the agenda information and the video script to write a post that details what was talked about on the presentation. We are only creating the draft version. Once we approve the draft, we can move on to process the spec-post.md. 

The post follows the format used by the file port-template.md

## Our video follows this agenda:

- **Hallucination & Grounding:** Why stateless LLMs invent plausible-sounding fixes when operating without domain-specific historical memory, and how grounding resolves this.
- Agent Memory: Short Context & Blind Spots: An agent's memory is its active context window. A temporary scratchpad that holds only the current conversation and forgets everything once a session ends.
- **RAG Fundamentals:** Exploring how RAG acts as an external knowledge retrieval engine capable of consuming diverse sources (text documents, operational logs, event histories, and structured records).
- **Beyond SQL:** Why traditional database queries fail to capture subtle, multi-variable drift in streaming data.
- **Vector Memory & Purpose:** How converting data into vector embeddings and similarity search allows agents to look up past historical incidents.

**SQL (BigQuery / Data Warehouse Vector Search)**
```sql
-- Query log memory directly inside Cloud DW
SELECT 
  episode_id, 
  failure_cluster, 
  playbook_publication_id,
  ML.DISTANCE(feature_vector, @live_vector, 'COSINE') AS dist
FROM `enterprise_dw.historical_incidents`
ORDER BY dist ASC
LIMIT 2;

```

- **Agent Integration:** Grounding and extending agent memory to interpret context, invoke retrieval tools, and make informed decisions.
- **Use Case:** Detecting real-time patterns and process drift to identify maintenance needs, defects, and operational anomalies.
- **Conclusion & Impact:** How RAG prevents hallucinations, accelerates root-cause analysis, and hardens operational reliability.

## We created these images for the presentation
- Main banner  ![Main Banner](../../assets/2026/ozkary-grounding-and-extending-agent-memory-with-rag.jpg)
- Vector memory proximity analysis ![Vector Search](../../assets/2026/ozkary-grounding-and-extending-agent-memory-with-rag-vector-search-nearest-neighbor.jpg)

## Youtube video script. Create a post with this information.

Hi everyone. Um, welcome to today's presentation on grounding and extending agent memory
1:461 minute, 46 secondswith rag. This is another wonderful session about AI and building autonomous agents. My name is Oscar and I'm really
1:551 minute, 55 secondsglad to have you here today. So, just want to say welcome. So, let's get going.
2:092 minutes, 9 secondsAll right. So let's start with the um let's start with the concept of why do we need grounding um and and what what
2:172 minutes, 17 secondsdo we mean by grounding and ext extending agent memory with rag. Okay.
2:222 minutes, 22 secondsSo to start with, let's talk about a few concepts um to make um to make sense of the need of that. Right. So the first
2:292 minutes, 29 secondsthing that that that's happening here is that agents tend to hallucinate, right?
2:352 minutes, 35 secondsAnd what's happening here is that a lot of these agents are actually built um based on um a lot of information. So
2:432 minutes, 43 secondsthey have been uh trained uh with u a lot of information and and they can hallucinate hallucinate based on that
2:512 minutes, 51 secondsinformation right so as we integrate agents in a large language model into our process and we're asking on certain
2:582 minutes, 58 secondsquestions if the agent does not have enough background information about your business data or about the processes that you run it would uh definitely just
3:073 minutes, 7 secondspull back from his training information and and basically hallucinate, tell you something. Uh it
3:153 minutes, 15 secondswill try to guess, it will try to um give you a response. Just to make an example of that, for example, let's say
3:233 minutes, 23 secondsthat we have a sensor and the sensor has sense some signal. If the agent does not have previous data, it will just try to
3:313 minutes, 31 secondsgive you an answer based on what it understand. Right? So the key here is that we need to have some kind of domain history uh data otherwise the agent will
3:403 minutes, 40 secondstend to hallucinate which is basically just pulling out information from previous from its previous training
3:483 minutes, 48 secondsdata. So this is why we need a little bit of grounding right so what is grounding? Grounding is really the ability to provide the agent with your
3:563 minutes, 56 secondshistorical data with your actual uh standard operating procedures um or relevant information about what you're
4:044 minutes, 4 secondsasking the agent to do. What it does to the agent, it basically boxes the
4:104 minutes, 10 secondsinformation or the answers of this agent in a way that uh it can basically
4:174 minutes, 17 secondsunderstand what you're trying to ask or what you're trying to work on, right?
4:244 minutes, 24 secondsSo um it is it is it is the source of truth right? So it helps you ground the agent in a way that you tell it, hey,
4:324 minutes, 32 secondswhenever we're working on something and we're asking, just use this baseline, this this data uh for you to be able to reason and give us some kind of answers,
4:414 minutes, 41 secondsright? Um and that is zero fabrication responses, right? Because it knows that it cannot just go out out of bounds and
4:494 minutes, 49 secondsstart pulling out data from other purposes uh because that is just doesn't is not what we're telling it to do, right?
4:564 minutes, 56 secondsThat's the whole concept of grounding.
4:584 minutes, 58 secondsYou're actually creating a a scope of work, a definition and boundaries of knowledge. So it can actually give you
5:065 minutes, 6 secondsresponses within that within that domain. Right? So it is traceable as well because it's something that you
5:135 minutes, 13 secondscontrol is information that comes from your system and that is how you need to be able to provide agents uh with some
5:215 minutes, 21 secondsgrounding information. But um okay so now that the agent has this information how do we deal with situations where uh
5:295 minutes, 29 secondsthe agent needs to have this information in memory to be able to understand it and apply it right properly. So how do
5:365 minutes, 36 secondswe how do we deal with aging memory? So for a and first of all what is agent memory right? So agent memory just in
5:455 minutes, 45 secondsshort is basically is what we call the active context window right uh if you think about sessions it's just really a
5:525 minutes, 52 secondssession where the agent um creates a memory creates a context window and everything that we're passing through
6:016 minutes, 1 secondinstructions and information uh and data is what it knows and as soon as that
6:086 minutes, 8 secondsmemory that session ends then that uh context window goes away unless you
6:156 minutes, 15 secondsstore it, right? But if you store it and you load it back every time you load it back again, then you start dealing into
6:226 minutes, 22 secondsproblems of token burn, right? So just first of all, so uh the context window is very short memory. It's just session
6:306 minutes, 30 secondsbased so it can go away, right? So so you try to make it like inexpensive. you don't want to put a lot of stuff in it uh because then you're going to burn all
6:396 minutes, 39 secondsof your tokens and that's not really what you want to uh be able to uh do. Um so to man so it's not only managing the
6:486 minutes, 48 secondsmemory of the agent so it has better knowledge and more capabilities to reason and give you a good answer but
6:556 minutes, 55 secondsyou actually need to also manage the the um the the context and the cost associated with it. So we have to think about this. So how do we do this right?
7:057 minutes, 5 secondsSo if it is shortterm and it's good for short term with a very small uh and temporary promps and data and
7:127 minutes, 12 secondsinstructions how do we deal with massive data? So in events where cases where we need to give them some historical
7:207 minutes, 20 secondsinformation so we can ground it properly. How do we deal with long-term data which is a more unlimited and is searchable? I mean how do we how do we
7:287 minutes, 28 secondsdo that? That seems to be that is going to run us it's going to be very expensive, right? So here is is we have
7:367 minutes, 36 secondsto deal with the long term how do we extend the agent's memory with historical information so we can ground
7:427 minutes, 42 secondsthem properly. So this is where we start using external toolings and external sources like rag. So what is rag? Let's talk about that right.
7:567 minutes, 56 secondsSo rack is stands for retrieval augmented generation which basically gives the agents on demand access to
8:058 minutes, 5 secondsdata sources right and this is the way to extend the memory. So so essentially what we're doing here is we're telling
8:128 minutes, 12 secondsthe agent hey you have access to all these uh data sources that can be unstructured data unstructured information like guides and log files.
8:248 minutes, 24 secondsUh it could be it could be event streams, right? Uh time series of events where you're actually trying to monitor a process or it could be just a
8:338 minutes, 33 secondsrelational database um where you can query tables and so on or
8:398 minutes, 39 seconds[clears throat]
8:398 minutes, 39 secondsuh vectors right numerical embeddings where you can actually um have more
8:458 minutes, 45 secondscapabilities of looking um for something that is similar. Um so let's let's kind of focus now that we understand the rag
8:548 minutes, 54 secondsum what is it and let's understand how h how to best use it right so we talked about enterprise data relational tables
9:029 minutes, 2 secondsand most of us probably are familiar with them and we sort of understand you know uh how to do SQL and how to query
9:099 minutes, 9 secondstables and so on um but maybe a lot of us are not familiar with vector stores and how to use vectors for this okay so
9:179 minutes, 17 secondslet's talk about that right let's first of all introduce is a concept of uh why do we need vectors right and let's let's
9:249 minutes, 24 secondslet's cover that all right so why do we need vectors right why do we need to go beyond SQL
9:329 minutes, 32 secondsright and why exact matching uh match queries fail for drift analysis when what does that mean right so what
9:409 minutes, 40 secondshappens is um with [clears throat] traditional databases we tend to look for exact uh queries right we tend to say hey select everything where the
9:489 minutes, 48 secondscustomer id is this or the value or the ID for that is is is such number right um and that works excellent for query
9:579 minutes, 57 secondsand we can even for SQL and even we can even uh we can do like a like word clause right where we can say where
10:0510 minutes, 5 secondscustomer last name like is like right and it will attempt to match based on that criteria [clears throat and cough]
10:1410 minutes, 14 secondsbut this is not something we can use when we start looking at um a similarity ities, right? And let's let's drill into
10:2110 minutes, 21 secondsthe similarity patterns. And what that is really for the purpose of AI to actually be more accurate, more efficient is we need to be able to
10:2910 minutes, 29 secondscompare data, massive data based on similarity, right? Based on patterns that tells us that this data that we see
10:3610 minutes, 36 secondsin here is looks familiar to this cluster of information that looks like this, right? And what that does
10:4410 minutes, 44 secondsbasically gives you this uh uh trajectory information that can tell that can you can use to be able to
10:5310 minutes, 53 secondsunderstand certain uh state in a let's let's think about a process for example if you want to detect that the process
11:0011 minutesis failing is or is healthy or or is about to fail for whatever the reason this similarity pattern can actually
11:0811 minutes, 8 secondshelp you do that. SQL is not good at that and vectors are very good at that.
11:1311 minutes, 13 secondsRight? So that's why vector databases now are very important in the world of AI and especially when using agents to
11:2111 minutes, 21 secondstry to help us. Right? So one of the [clears throat] one of the algorithms here to to think about if you if you're familiar with is the nearest
11:2911 minutes, 29 secondsneighborhood vectors, right? And nearest neighborhood really is that concept to be able to group clusters of information
11:3611 minutes, 36 secondsbased on a vector definition that are similar. And then based on accuracy, you can actually group uh you can actually
11:4411 minutes, 44 secondsdetect a new reading is similar to this records and now you have an idea what that record is telling you, what the data is telling you. So that's very
11:5211 minutes, 52 secondsimportant, right? So now that we understand kind of uh how vectors work, [clears throat] how do we use them, right? What and what is vector memory?
12:0012 minutesUm so so how do we use the vector? So for the case of AI and using agents, right? We
12:0812 minutes, 8 secondscan try to use um in part in in some use cases, we can actually basically
12:1412 minutes, 14 secondsuh try to do a pattern matching and be able to say, hey, based on this new vector reading, um what is it? What is
12:2312 minutes, 23 secondswhat is this telling me? Right? Because the goal here is to be able to analyze the data and be able to say, hey, this reading is saying something for a particular process, for example, right?
12:3212 minutes, 32 secondsuh is it healthy? Is it is it drifting?
12:3612 minutes, 36 secondsUh what is going on with it? Right? So uh when we working with vectors then we look for [clears throat] u rolling
12:4212 minutes, 42 secondsmetrics right of windows. So basically um uh we roll up some datas and we create a vector and then that vector is
12:5012 minutes, 50 secondspushed into a vector database like pine cone.
12:5512 minutes, 55 secondsSo [clears throat] don't worry if you're not familiar with that just kind of get that uh the gist of the concept which is really um the vector databases are very
13:0413 minutes, 4 secondsuseful for this purpose. So but how do we use them and how do we mix them with SQL for example how do we do that? So a lot of these modern data warehouses like
13:1213 minutes, 12 secondsfor example BigQuery and others uh now have a they're tightly integrated with AI features right so we can actually use
13:2013 minutes, 20 secondsBigQuery to uh also as a a vector database to be able to store some of the some of our information and be able to
13:2813 minutes, 28 secondsnow use native SQL to to query the data and we use and we do that because then the data warehouse uh the runtime
13:3713 minutes, 37 secondsexposes some of these models uh API size to be able to query some information. So for example here if you take a look at the SQL that is on the right side you
13:4613 minutes, 46 secondswill see that we there is something called ML.Dist distance, right? And that is really a machine language model,
13:5413 minutes, 54 secondsright? A function that we're saying, hey, measure this distance here, uh, based on this new vector that we got,
14:0114 minutes, 1 seconduh, and analyze it based on our database, uh, using this metric, right?
14:0614 minutes, 6 secondsAnd what that's doing is just doing a similarity analysis and trying to find out what are the records that are mostly
14:1414 minutes, 14 secondsfamiliar familiar to what we're looking at. So basically we're getting a reading, right? And I'll show you a visual of that.
14:2314 minutes, 23 secondsSo basically we ba basically we have a a system that is sending a reader a reading. It's a live vector. It's just
14:3114 minutes, 31 secondsan array of numbers, right? But it has meaning. What is the meaning of that? So we feed that into our um data warehouse.
14:4014 minutes, 40 secondsWe take a snapshot of that reading and then we're saying hey find me where what is this record uh similar to what to to
14:4814 minutes, 48 secondswhich clust cluster and that machine language uh distance basically is analyzing the information to previous
14:5614 minutes, 56 secondshistorical data um and detecting where is it is it a defect is mechanical wear
15:0315 minutes, 3 secondsis it an operator error is it a calibration drift we're trying to find spots right it could be many things it
15:1015 minutes, 10 secondscould be many things uh um and in many other industries right where we can actually say uh tell me what's going on
15:1815 minutes, 18 secondshere. So in this particular example what's happening is this live vector is returning an analysis that is saying that there's a calibration drift. So
15:2715 minutes, 27 secondswhat's happening here is the process is drifting a little bit uh and what we have because based on what we have seen
15:3515 minutes, 35 secondsin the past the drift means uh is is usually caused by a calibration uh problem and so the the the operators the
15:4415 minutes, 44 secondsengineers need to calibrate that device so the readings uh are actually running uh normally within the uh control
15:5315 minutes, 53 secondsparameters of the process. So that's really what we're trying to do, right?
15:5615 minutes, 56 secondsThat's that's really what the vector use case specific for for vector databases.
16:0216 minutes, 2 secondsUm so so how do we use that? How does that apply now to extend the agent memory, right? How how does that work?
16:1016 minutes, 10 secondsOkay, so uh what's happening now is that um agents um can be grounded uh is
16:1916 minutes, 19 secondsmemory can be extended by using these tools, right? So basically a tool interfaces with the with the data
16:2616 minutes, 26 secondswarehouse. So uh if you've seen some of my other presentations I talk about skills and tooling um and basically the
16:3316 minutes, 33 secondsagent can be um can be you can use uh skills that understand this specific process and understand the analysis of
16:4216 minutes, 42 secondswhat we're trying to do and also it's going to use a rack tool. And the rack tool basically is um the tool that allow
16:4916 minutes, 49 secondsensables you to connect to an SPC uh uh to a server. It's going to connect to a server and it's actually going to be able to access that information, right?
17:0017 minutesSo that so that's important because at this point this is what the agent knows to do. So based on the skill the agent
17:0817 minutes, 8 secondsknows I'm doing this is my job and these are the tools that I can use to be able to uh call and and and get information
17:1717 minutes, 17 secondsright so that's very important just the concept of now how does the agent integrates with it is really the agent
17:2517 minutes, 25 secondsis able to understand the skills uh which is really is a footprint of what it needs to be doing and the domain
17:3317 minutes, 33 secondsexpertise of what it's looking for with tools associated to that expertise.
17:3917 minutes, 39 secondsRight? And what's important in here is that it enables the agent to be autonomous to be able to when something is happening when drift is detected, it
17:4817 minutes, 48 secondscan actually use the tools to extend his memory. Right? So basically the agent can say okay so I have a reading um okay
17:5717 minutes, 57 secondswhat what does this reading mean? uh do I know that there is some kind of u uh there's a problem with it and the num
18:0518 minutes, 5 secondsbased on nominal values it may know that there is but it doesn't know exactly what's going on so it uses the tool to
18:1218 minutes, 12 secondsbe able to get more information right and then the the similarity score is going to say hey this is going to be
18:2018 minutes, 20 secondsthis looks to be around this area so what that does it enables the agent to be able to now say oh let me trigger an alert let me trigger something uh what
18:2918 minutes, 29 secondswe call human in the loop. So an so a person can review this and take action.
18:3518 minutes, 35 secondsOne thing one thing to notice here is when using this kind of integrations and extending the agent memory you're going to hear about memory poisoning. It's one
18:4318 minutes, 43 secondsof the biggest pro security problems in agents. So you have to be able to secure when you extend the um the agent memory
18:5118 minutes, 51 secondsprotect that data source right uh protect it uh a pattern is to use XML security sandbox where you actually um
19:0019 minutespackage information in such a way that you know it hasn't been tampered um and so but and there are other patterns out
19:0719 minutes, 7 secondsthere but memory poisoning is one of the things to be able to understand right so the goal here is to have zero hallucination
19:1419 minutes, 14 secondsum and be able to extend the agent with additional memory because uh we have to be mindful of token burn and and things
19:2319 minutes, 23 secondslike that. Right? So let's look at a use case. Right? Uh I know I I talked a
19:2919 minutes, 29 secondslittle bit about uh uh drifting process and so on. But let let's get more into
19:3719 minutes, 37 secondsdetail of how a particular use case and how to use this. Right?
19:4319 minutes, 43 secondsSo basically uh we want to be able to understand that when a signal comes into the system that we want to be able to
19:5119 minutes, 51 secondsunderstand if what is happening is is it out of control and and if it is an out of control condition which means the
19:5919 minutes, 59 secondsprocess is failing for some reason in what category does that fall in. Right?
20:0520 minutes, 5 secondsSo, we want to be able to detect drift early, not so the the goal here is to kind of be um
20:1420 minutes, 14 secondsuh to detect something early on so you don't just fail, right? So, you don't just like realize something is happening
20:2220 minutes, 22 secondsand the system has failed. So, you want to be able to do predictive analysis and that's basically the goal of this type of integrations, right? And you also
20:3120 minutes, 31 secondswant to be able to kind of have some kind of remediation understand what how to how to solve it. So when you trigger this human in the loop event the human
20:3920 minutes, 39 secondscan actually go and say okay I think this is the standard operating procedure and this is how we need to address it
20:4720 minutes, 47 secondsright or maybe we never seen this before. So we need to uh uh uh research it a little bit more catalog what's
20:5420 minutes, 54 secondsgoing on and address it. Right? So let's take a look at that. So enough for this
21:0221 minutes, 2 secondsuh talk. Let's just drift now. Let's just just go to the project. As usual, this is a GitHub repo. Um
21:1021 minutes, 10 secondsI I I put the link on the chat so you can actually go look at it. Uh and I'll put it in the comments as well. Um
21:1821 minutes, 18 secondsbecause at the end of the presentation, I'll send the um an article about it. Uh so where you can actually read more about this integration. But in this
21:2721 minutes, 27 secondsproject really uh what you want to do is uh you want to go to this folder and you want to visit the folder called rack
21:3421 minutes, 34 secondsagent. So the way this is structure is that we have multiple projects going on here all all um associated to building
21:4321 minutes, 43 secondsagents in different use cases. Right? So today we're focus our focus is on um
21:5121 minutes, 51 secondsextending the agent memory and grounding the agent information with uh with rags with rack tool. So what you want to look
21:5821 minutes, 58 secondshere is the pattern for this project is you always go to each folder and you go to the agent file. The agent file really is the starting point. That's the Asian
22:0722 minutes, 7 secondsdefinitions, right? Um, and what you want to look for here is I'll I'll quickly give you some background on
22:1522 minutes, 15 secondsthis. We have um uh we have an agent SDK and we're actually building agents and
22:2222 minutes, 22 secondswe're building a framework that enables us now to kind of predefine the agent behavior, the instructions, the
22:2922 minutes, 29 secondssecurity, the models that is using and so on. Right? So we do this based on different layers of the application and
22:3722 minutes, 37 secondsyou can read more about the project. Um you can read the re the readme file for every one of those. So I'll hop here
22:4522 minutes, 45 secondsreally quick. Um and it gives you all the details of how do we build this, how this is supposed to work, how you can
22:5222 minutes, 52 secondsrun it, right? And it gives you all that information that that we're comparing here. So you can actually take a look at vectors how the vectors are defined and
23:0123 minutes, 1 secondwhy do we use them for this particular use case and don't think it's over complicated or too complex for some use
23:0923 minutes, 9 secondscases you don't need um to use a vector database you may need something uh simpler to use for in this cases I I
23:1923 minutes, 19 secondsthink it shows the capabilities of using a vector database as an important use case for manufacturing um use cases, [clears throat] right?
23:2823 minutes, 28 secondsAnyway, so here what we're doing is we're actually importing some of the tools, right? We the u the tools are
23:3523 minutes, 35 secondsevaluating SPC windows which is really a process control windows which is the data that we saw in that diagram
23:4323 minutes, 43 secondsuh understand what is going on uh and be able to kind of report on the incident.
23:5123 minutes, 51 secondsSo a human in the loop can be triggered.
23:5323 minutes, 53 secondsSo the agent basically loads a skill right. So it inherits from a skill Asian and what that's going to allow enable us
24:0024 minutesto do is to inherit all the capabilities of loading the Asian CL skill uh parsing the skills making sure they are signed
24:0824 minutes, 8 secondsand secure so there's no poisoning of those of that information right uh we load the instructions also signed
24:1724 minutes, 17 secondsand with security so we make sure that um there are no uh bad actors trying to inject something wrong to us right and
24:2524 minutes, 25 secondsso on. So this is important because these are the agents who we actually loading the SPC diagnosis skill to the agent in the commands right and the and
24:3324 minutes, 33 secondsthe ski the skill really is um it's just a markdown file that gives you the knowledge the expertise of what you're
24:4224 minutes, 42 secondstrying to do right so basically that's how that's what the skill is just really a way to say this is your domain
24:5024 minutes, 50 secondsknowledge right so what's key here though is in our in our process Our agent is going to have a workflow and
24:5724 minutes, 57 secondsit's going to execute what I call worker agents. And the worker agents really is um is
25:0525 minutes, 5 secondsa live uh agent with uh with some large language model capabilities but they are
25:1125 minutes, 11 secondsreally bounded to specific uh uh single responsibility. Right? So it would it
25:1825 minutes, 18 secondsjust does one thing. It has a set of instructions that are specific on what it needs to do and it has a tool that is specific on how [snorts] to work with
25:2725 minutes, 27 secondsthat right and it and it generates an output that links into the other agents.
25:3225 minutes, 32 secondsSo this uh workflow here the build uh wafer workflow is actually defined in
25:3925 minutes, 39 secondswithin the workflow folder right and you can actually open this file here and what you will see here
25:4825 minutes, 48 secondsright if you read all this information uh you will see how this agent this workflow is is built right so the workflow first of all for us to be able
25:5725 minutes, 57 secondsto build the workflow we need to define the worker agents and the worker agents really are defined bas JSON networker agent class with a set of instructions
26:0626 minutes, 6 secondsuh and tooling associated with it, right? An output key and also an output key which is what it allows it to change
26:1426 minutes, 14 secondsthe workflow like step one output to step two and so on, right? To simplify.
26:1926 minutes, 19 secondsSo this is how we build the worker agents and we define three of them and to orchestrate that then we instantiate a workflow definition and in that
26:2826 minutes, 28 secondsworkflow we actually provide the edges of the agent right. So we have a star node that starts with this uh monitor
26:3626 minutes, 36 secondsworker agent which then connects to the memory worker agent and then the remediation worker agent and that's a sequential workflow. Right?
26:4826 minutes, 48 secondsThere are other types of workflow and you can take a look at the YouTube channel where we have uh uh other smart orchestration which is really shows
26:5626 minutes, 56 secondstalks about other type of workflows but this is just the workflow definition.
27:0027 minutesThis is how the agent is going to be able to get that information and process all those different steps. So how does that really work right now? How do we how does how does it run live?
27:1227 minutes, 12 secondsSo you can read this um read me file which is in within that folder but and you can read the details how to run
27:1827 minutes, 18 secondsthis. So here what you you are going to see uh if we simulate this. So this is
27:2527 minutes, 25 secondsgoing to run the ADK it's going to we're going to use the um ADK Google ADK uh CLI uh and we're going to run an agent.
27:3527 minutes, 35 secondsSo if you imagine uh this is how it runs on a production environment where you're actually getting telemetry data and
27:4227 minutes, 42 secondsyou're getting vector data uh based on on on different windows right of information. It could be five minutes, 10 minutes or so on and you get
27:5127 minutes, 51 secondsdifferent vectors and then the agent actually uh runs this gets this event.
27:5727 minutes, 57 secondsIt's able to now go through the process to analyze it and see if um if if what's going on. So what you see
28:0528 minutes, 5 secondshere is the entire telemetry of the agent loading right understanding hey we need to uh run this this new reading uh
28:1428 minutes, 14 secondsuh let's take a look at what is happening here. So it's loading all these tools, the skills is mounting the skills, right? Um then verifying
28:2228 minutes, 22 secondssignatures and doing all the process to make sure that the agent um that there are no uh poison information in the
28:3028 minutes, 30 secondsinstruction skills. But then it launch if you notice here um this the first one here telemetry monitor worker is running
28:3928 minutes, 39 secondsand that's really getting that that's kicking off the the workflow, right?
28:4328 minutes, 43 secondsstarting the workflow and it's actually analyzing the readings and it's saying hey I'm detecting a drift right I'm detecting a drift something is h
28:5228 minutes, 52 secondshappening my process is uh out of um out of some conditions are are out of control or drifting towards out of
29:0029 minutescontrol right so that's the goal here and it's actually saying let me go ahead and and and take take a look at what else is going on so let me go and do
29:0929 minutes, 9 secondsextend my memory so now at this point so at this point This is the the the the way to think about this is we haven't
29:1729 minutes, 17 secondsreally uh provide all this to to the um
29:2629 minutes, 26 secondsto the agent right all this historical ex additional memory to the agent we haven't done that we with now is that
29:3329 minutes, 33 secondsit's going to say I I need to extend my memory and go get more information about what's going on so so at this
29:4129 minutes, 41 secondspoint is very lightweight right is we're not loading uh the agent with a lot of prompts and a lot of information but we're actually now going to do it in
29:4929 minutes, 49 secondsreal time. So this agent now goes and starts going okay um if you can read all this information the root cause is in
29:5829 minutes, 58 secondshistorical incident right so it's actually went there and it's a wafer alignment right um so there is it's
30:0630 minutes, 6 secondsdetecting a drift on the alignment right so this is usually calibration uh and it's saying hey there's something going on here let me go ahead and dispatch uh
30:1530 minutes, 15 secondsa human in the loop right um because it's saying this is associated it to um
30:2130 minutes, 21 secondsa standard operating procedure 204 and so on. So this is just giving us a warning and telling the human in the
30:2930 minutes, 29 secondsloop, hey, this is usually the standard operating procedure. And the goal here is for the agent not to take action immediately on his own, but to actually
30:3730 minutes, 37 secondsuh get an approval from the agent because usually what this is going to lead to, it's going to lead into a shutdown of the process. So the the human can recalibrate and continue.
30:4930 minutes, 49 secondsRight? So this is essentially what it's doing. It's actually saying, "Hey, I found this. This is a remediation. Uh do
30:5730 minutes, 57 secondsyou want do you want to approve this patch in this recalibration maintenance?" Right? So the human in the
31:0331 minutes, 3 secondsloop basically is going to say yes, send that, this patch that. So usually this will trigger another process that is
31:1131 minutes, 11 secondsgoing to be able to tell the um the human hey you need to do recalibration you probably need to shut down the
31:1831 minutes, 18 secondssystem and restart it. So this just gives you showcases the capabilities of
31:2631 minutes, 26 secondsum using extended memory because this is massive information right this is data warehouse we're talking about massive
31:3331 minutes, 33 secondsinformation that the agent cannot be we cannot pass out to the agent because it's just not going to work but by by extending the the agent memory using
31:4231 minutes, 42 secondsvector a vector database we can actually keep a light way uh and be able to um
31:4831 minutes, 48 secondsuse some of our historical information um with agents.
31:5631 minutes, 56 secondsOkay. So um so that is basically a a good use case of vector databases to be
32:0432 minutes, 4 secondsable to help us um to help us uh basically extend the agent's memory. But
32:1132 minutes, 11 secondslet's let's uh just um sort of cover this up uh in a way that we kind of uh summarize this right. So, so it is
32:1932 minutes, 19 secondsimportant to ground the agents uh information right knowledge right and vector memory vector memory is very good
32:2632 minutes, 26 secondsto be able to do a fast uh analysis or similarity analysis of of of things that are happening on a
32:3532 minutes, 35 secondsmassive system when you have a lot of information because we need to be mindful of uh um burning a lot of tokens
32:4232 minutes, 42 secondsright so and we also that the intent of grounding the agent with This information is to prevent hallucination
32:5032 minutes, 50 secondsby boxing in the knowledge of this agent within the expertise of our databases.
32:5632 minutes, 56 secondsThe agent essentially stops hallucinating.
32:5932 minutes, 59 secondsRight? By extending the memory of our agent uh using rack tools, we actually can focus on doing uh analysis of
33:0933 minutes, 9 secondscertain information without having to overload the agent's memory and burn a lot of tokens. Right? So this helps us
33:1733 minutes, 17 secondsbasically um leverage um um the agents capabilities in a way that is um proper
33:2533 minutes, 25 secondsright because you know the whole concept of oh if AI should do all this body breaks or it's too expensive so we have
33:3233 minutes, 32 secondsto be mindful of those uh areas uh and use this strategically okay all right so
33:4133 minutes, 41 secondsif you want to learn more about the stuff that we do uh join the um data community um AI and data community as we
33:4933 minutes, 49 secondsdo some of these presentations um um pretty much every week we write articles and we publish them. We also I also
33:5733 minutes, 57 secondswrote this book data engineering process fundamentals. It's really good if you're interested in understanding data engineering uh with a process focus. Uh
34:0734 minutes, 7 secondsso this is very helpful. Okay. So all right so we got we got to the end of
34:1534 minutes, 15 secondsour presentation. Uh I want to thank you thank you for joining us today. Uh please uh if you
34:2334 minutes, 23 secondslike the information that you see here join uh like the uh video join the channel subscribe to the channel so you get more information.
34:3134 minutes, 31 secondsUm and we'll be uh posting additional information for uh the next month. Okay.
34:3834 minutes, 38 secondsThank you so much and I appreciate you being here with us today. Thank you. You take care.
35:1035 minutes, 10 secondsAll right, everyone. Thank you. Bye-bye.
