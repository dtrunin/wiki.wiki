# What distinguishes senior developer
	
- Be responsible for some key project areas and take part in all development stages		
- Understand client requirements
- Estimate
- Start new project if needed
- Provide tech solutions
- Code review, delegate and control task execution, lead group of peaple
- Performance Analysis and Optimization
- Participate in Architectural decisions on project

# Answering the questions
		
## The STAR (SOAR) Technique

- Situation: Describe the situation
- Task (Objective): Describe what task was required
- Action: Tell what action took
- Result: Conclude by describing the result of that action

## The CAR Technique

- Context: Describe the situation and the task you were faced with. When, where, with whom?
- Action: How? What action did you take? Focus on your individual contribution, not on what the group did.
- Result: What results did you achieve? Conclusions did you reach? What did you learn from the experience?

## Other

- It is good to add transitional adverbs like “first”, “then” and “lastly” to make the structure of the answer more clear.
- Provide real life examples
- Provide list of options, then if asked, describe in detail any option.		
	
# Нефункциональные требования
	
Accessability, reliability, data store, scalability, Usability, security, configurability, performance, components reusability, Extensibility, Supportability, Testability, Localizability.
	
# Estimation techniques

## Bottom-up 

Defining the detailed requirements for the product and then estimate. Accurate, time consuming.

## Top-down 

Gross/rough/high-level estimate only information currently available. After finish - new information is available - repeat. 
Quick and easy, not accurate.

## Planning Poker 

Fibonacci sequence 1, 2, 3, 5, 8, 13, 20, 40, 100.
Small and better-understood features - more accurate. Large number for poorly-understood features - 20 or a 19 or a 22 would be a waste of time.
Before iteration in which the item will be worked, it can be broken down into smaller pieces and estimated in more granular numbers (1–13).
Items with point estimates from 1–13 can generally be completed within a single iteration (1–4 weeks).
			
A Story Point is a unit of measuring, that considers the amount of work to do, the complexity of the work, any risk or uncertainty in doing the work. SP are comparative to each other.

Pros

- SP good for initial/big-high-level features estimation when lack of precise requirements - it's difficult to estimate such cases precisely
- hours make more sense for short-term projects with well understood requirements.
- Developers have different work speed in hours. Story points are developer-independent because it's an average estimate.
- SP are SP are comparative to each other, hense developer independent. A new developer appeared -> team speed decreased -> no reesimate is needed, plan next sptrint base on previous sprint velocity / need to reistimate tasks 2hr->3hr
- Opinion of all team members are considered - more precise / less precise

Cons

- doesn't have sence for team with one developer
- hard to plan first sprints
- Clients usually pay for hours
- customer could not know how work with SP
- need the hole team for estimate session - time consuming / in hours estimation requires only one developer
					
## Affinity Grouping / Bucket Estimation
The first item is placed on the wall.
The second item is read and placed on the wall - larger is to the right, smaller is to the left.
Once affinity grouping is complete, estimation unit values such as points or t-shirts can be assigned.
Estimate the weight of the buckets by estimating just a few sample items from each bucket
			
## A`nalogous Estimation 

Base a new project budget off an old one. Quick and easy, not accurate.

## `Parametric Estimation 

Bases a new project on a previous project, but adjusts for variables. More accurate, it may be hard to find data to manipulate for digital projects.

## Three Point Estimation (PERT) 

(Best + Worst + Most Likely Estimates) / 3 = Expected Estimate. Consider risks, more accurate, takes more time and is a more complicated.

## Estimate Inflation

To prevent inflation compare task with two previously estimated items - one smaller and one larger.

## Unclear requirements	

- Start with what we have and go for an iterative development cycle 
- Divide the project into different phases
- Consider risk

# Risk management	
	
## Risk sources
		
### Changing requirements and priorities 

Consequences

- overloaded (or underloaded) sprints,
- abandoned uncompleted tasks,
- complete or partial rewrite of the app,
- delays in deliveries,

Solution - analyze changes impact, tell it to customer

### Lack of commitment

Consequences

- delays in deliveries,
- negative impact on the motivation of other team members.

Solution - Individual approach to each team member - feel good, no preasure, focus on tasks, grow, ask how to help

### Lack of communication

Consequences

- gaps in knowledge,
- duplicated tasks,
- decreased productivity.

Solution - Regular meetings of all team members, knowledge sharing.

### Poor documentation

Consequences

- time waste on repeated questions
- insufficient knowledge for team members joining the project midway.

Solution - write documentation

### Unplanned absence of a team member

Consequences

- delays in deliveries,
- insufficient knowledge about the project if the individual was a key member

Solution - knowledge sharing.

### Failure to deliver on time
			
Consequences
- client dissatisfaction,
- delays in deliveries,
- demotvation

Solution

- Analyze possible risks and inform the client about them.
- inform about problems immediately
- check pregress every day

### Development risks

- bug fixing, additional effort on Accessibility, Tests, Cross-browser support, responsive/adaptive design, localization/globalization

### Summary

- hold regular meetings,
- address problems immediately,
- search for, share, document and understand knowledge and data,
- motivate all team members within your organization,
		
# Urgent/Important Activities

- Important activities have an outcome that leads to us achieving our goals
- Urgent activities demand immediate attention, and are usually associated with achieving someone else's goals
If you have a lot of urgent and important activities, identify which of these you could have foreseen, and think about how you could schedule similar activities ahead of time, so that they don't become urgent.
- Urgent but not important tasks are things that prevent you from achieving your goals. Avoid, reschedule or delegate  them.
		
# Resolving Team Conflict

- Speak to Team Members Individually
- Bring People Together. Ask what do they want or need? Encourage them to brainstorm some solutions. Ask them about situations where they've worked well together in the past. See if they can build on those positive experiences.
- Draw up a Plan of parties actions for reconciliation
- Follow up on the situation to ensure that conflict is finished. Uses one-to-one for feedback.

# Conflict Management Techniques

## Reframing

Statement: “He never shares any information. I don’t understand why he can’t just provide me with the numbers.”
Reframed: “It’s important for you to work cooperatively.”

## Compromising

Mutually acceptable solution which partially satisfies both parties.

# Prevention Team Conflict

- Build an environment in your team that is open, respectful, kind, fair and consistent, in which people feel 'psychologically safe.'
- Setting clear goals for every team member – when people experience the right amount of pressure , they perform well.
- Make sure that people's responsibilities match their skills. Offer learning and development opportunities to help people to realize their career opportunities
- Using regular one-on-ones to sound out potential sources of future conflict.

# SDLC Methodologies	

### Predictive

We can predict the full flow of work. Waterfall.


###- Adaptive

Adding features incrementally and making changes and refinements according to feedback.
Can easily adapt to the changing requirements based on new feedback received from the client.

## SDLC Models

### Waterfall Model

Planning -> Requirements Analysis -> Design -> Coding -> Testing

### Iterative Model

Iterative process starts with a simple implementation of a small set of the software requirements and iteratively enhances the evolving versions until the complete system is implemented and ready to be deployed.

### Spiral Model

Combines iterative and waterfall models with a very high emphasis on risk analysis. 
Gathering requirements, planning -> risk analysis, create prototypes, find less risky -> code, test -> evluate result

### V-Model

It is an extension of the waterfall model and is based on the association of a testing phase for each corresponding development stage.

### Big Bang Model

The Big Bang Model does not follow a process/procedure, all the possible resources are focused on coding, with very little or no planning.


### Software Prototype

Prototype is a working model of software with some limited functionality.
Prototyping is used to allow the users evaluate developer proposals and try them out before implementation. 


### Agile Model

Iterative model with focus on adaptability.


#### XP

Scrum + TDD (разработка через тестирование) and pair programming.
Frequent releases, short development cycles (shorter than in SCRUM, scope can change in current sprint), constant communication with the customer, cross-functional teams, TDD, pair programming.

#### Canban

Continuous tasks flow on board, no roles, no estimeates - tasks roughly equell, WIP limit.

Metrics

- Throughput - capacity via the amount of completed tasks in a day/week etc.
- Lead time - is the time between a request being made and a task being released. It’s the total time the client is waiting for a task to be delivered. Cycle Time + waiting of implementation time.
- Cycle time - is calculated from the time a card is worked on by the team until the time the card is delivered
- WIP limit - the number of tasks being worked on by an individual or team at one time. Can be set for an entire Kanban process or per step. To avoid multi-task that slows down person's speed.
- Cycle Time = WIP/Throughput. 3 (days) = 6 (tasks on a board) / 2 (amount of completed tasks in a day)

#### DoD and DoR

Definition of Done (DoD) - it is checklist, that defines when a product backlog item (i.e. user story) is considered “done” - ready for sheeping.

Definition of Ready (DoR) - it is a checklist of what needs to be done to a product backlog item before the team can start implementing it in the next sprint.
	
#### SCRUM
	
A cross functional team - product owner- (Their mission is to maximize the value of the project by filtering and comparing stakeholder needs based on business value), scrm master, team. 
Backlog with prioritized, estimated tasks, sprints, daily meetings, retro, backlog refinement/grooming. 
	
	
	
	
# HTTP/2

- Header field compression. In HTTP/1.x, this metadata is always sent as plain text.
- Prioritization of requests.

## Streams, messages, and frames

In HTTP/1 only one response can be delivered at a time (response queuing) per connection. 
HTTP/2 allows multiple concurrent exchanges on the same connection. That reduces number of used TCP connections.

- All communication is performed over a single TCP connection that can carry any number of bidirectional streams.
- Each stream has a unique identifier and optional priority information that is used to carry bidirectional messages.
- Each message is a logical HTTP message, such as a request, or response, which consists of one or more frames.
- The frame is the smallest unit of communication that carries a specific type of data—e.g., HTTP headers, message payload, and so on. Frames from different streams may be interleaved and then reassembled via the embedded stream identifier in the header of each frame.

	
## Server push
	
Server push - is the ability of the server to send multiple responses for a single client request. 
The server can push the associated with requested HTML page resources ahead of time (scripts, styles etc).
The server first pushes a PUSH_PROMISE frame with headers of resourcers the server intents to push.
The client then can decline the stream.
Also a clent can disable server push on connection creating. 
	
https://developers.google.com/web/fundamentals/performance/http2	

# CI/CD

- Continuous integration - project build and test on each commit
- Continuous delivery - continuous integration + deploy on staging
- Continuous deployment - continuous delivery + deploy on prod
	
# TDD, BDD

- TDD - write test for a function, then write code
- BDD - TDD extension, instead a test of function write test for a module
> - **Given** the user has entered valid login credentials
> - **When** a user clicks on the login button
> - **Then** display the successful validation message
	
# Clean Code Principles

- KISS - Keep It Simple, Stupid.
- DRY - Don’t Repeat Yourself.
- YAGNI - You Aren’t Gonna Need It.
- BDUF - Big Design Up Front - the program's design is to be completed and perfected before that program's implementation is started.
- SOLID
  - Single-responsibility principle.
  - Open–closed principle - opened for extension, but closed for modification. 
    ```
    class Service {
      save(param) { 
        if (param instanceof Foo) { /* Foo logic */ }
        // For adding Bar logic Service is modified
        if (param instanceof Bar) { /* Bar logic */ }
      }
    }
    interface BaseService<T> {
      save(param: T)
    }
    class FooService implements BaseService<Foo> {
      save(param: Foo) { /* Foo logic */ }
    }
    // For adding Bar logic nothing is modified, a new class is added
    class BarService implements BaseService<Bar> {
      save(param: Bar) { /* Bar logic */ }
    }
    ```
  - Liskov substitution principle - derived classes must be substitutable for their base classes. If a module depends on some type T then the module must work with any type derived from T.
  - Interface segregation principle - once an interface has become too large, it needs to be split into smaller and more specific interfaces so that any client of the interface will only know about the methods that the client uses.
  - Dependency inversion principle - modules should depend on abstractions, instead of implementations.

# Todo

- Richardson Maturity model
- Event loop, micro, macro tasks
- Recap clean code principles like 
- Basics of functional programming

