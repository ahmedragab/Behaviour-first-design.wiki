#Behavior-driven design

**Behavior-driven design** is a software development pattern that simplifies implementing user stories in an agile environment. In software engineering, Behavior-driven development introduced an advancement to test-driven development in which it decouples unit testing from implementation and makes writing unit tests more agile. But although domain-driven design is breaking the gap between the business domain and the technologies used in implementation, it lacks a strong link to user stories in an agile environment. This is the problem which behavior-driven design came to solve. The propose of behavior-driven design is to translate a user story into an implementation just during reading it. Besides that testing a business behaviour unit is so meaningful to the business space so more agile as aimed by behavior-driven development. The simplicity of implementation using behavior-driven design shows up when using a software framework that implements it.

##Definitions

Behaviour-driven design is built on top of Domain-driven design.

**Role**: An object that holds the behaviours of a user role and it can be queried for them.

**Behaviour**: An object that represents a piece of the logic behind a user story in an agile environment. All behaviours have the same interface through which a behaviour can obtain inputs and deliver outputs. A behaviour can be self-executed or executed by a controller. The behaviour knows which repository it operates on.

**Goal**: An object or a collection that is delivered from a behaviour and can be directly bound to a user interface or sent to a client through a web service.

**Operation**: An enumeration that defines the life cycle of all behaviours. A behaviour selects all or some of the life cycle operations.

**Extension**: A middleware that can be provided to a behaviour to be executed before or after a life cycle operation.

**Dependancy**: A behaviour can use another behaviour. When a behaviour uses one or more other behaviours, it is suspended at its current life cycle operation till receiving the output of the last behaviour in the dependency chain.

**Controller**: An object that executes behaviours and maintains the dependency chain of each behaviour.

**Failure Condition**: A condition provided to the controller when the output of a behaviour is being delivered to indicate the failure or the success of the behaviour so the controller can manage the dependency chain.

**Cancel Object**: An object obtained once a controller started executing a behaviour to have the ability to cancel it later.

##Relation to other patterns

**Domain-driven design**: Behaviour-driven design can be implemented as a layer on top of an implementation of domain-driven design but not dependant on it.

**Command pattern**: Behaviour-driven design inherits some ideas from command pattern but is different in the solid projection on the user stories in an agile environment and the try to simplify the other side of behavior-driven development.

**Middleware**: Middleware is a concept that can be implemented on different levels of software. Behaviour-driven design uses it in a simple way to inject a cross functionality into behaviours.

**Workflow patterns**: Behaviour-driven design uses the workflow patterns in a simple way to enable the controller to manage the dependancy chain.

**Naked objects**: Behaviour-driven design inherits the idea of encapsulating the business logic onto the business objects from naked objects pattern but it is different in two things that it does not force the user interface to be automatically created from a goal and the other thing is that the intent of behaviour-driven design as a pattern is not only for the logic behind a user interface but also for web services.

**Model view controller**: Behaviour-driven design is compliant with the MVC pattern and it can be implemented behind MVC as a model layer. Behaviour-driven design is considered as enhancement to MVC because it is hard to test the controller unit without the view unit in MVC considering that testing only a model unit is not enough because it is commonly not reflecting the view state but behaviour-driven design guarantees that the goal is reflecting the view state so in most cases it is enough to test a model unit which implements behaviour-driven design.

**Model View ViewModel**: Behaviour-driven design inherits the idea of reflecting the view state using a viewModel like the goal delivered from a behaviour but behaviour-driven design is different in not forcing that the binder belongs to the view layer as in XAML case which makes the view is not separately testable. In behaviour-driven design with MVC, the controller owns the binder and the view is separately testable.