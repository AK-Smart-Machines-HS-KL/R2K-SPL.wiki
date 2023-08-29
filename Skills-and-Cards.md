## Usefull macros, functions, and defines
### functions
tbw. 
### Was sind nützliche Macros bei B-Human?   
OUTPUT_TEXT()  
PLOT()  
ASSERT(), VERIFY()  
debugging: DEBUG DRAW 

### defines
compiling: #ifdef TARGET_ROBOT  
 


## 6.1 Skills and Cards

This is an excerpt of the Skills and Cards system introduced by B-Human for behavior control, as introduced in their 2019 code release, chapter 6.

Decomposition and hierarchy are necessary to specify behaviors for complex tasks such as playing soccer. From 2013 to 2017, B-Human used a single hierarchy of CABSL [20] options to specify the behavior. This approach had some shortcomings: Adding or removing high level behaviors required modification of other options. This also meant that an option would often be in a different place than the conditions under which it would become active, which is not easy to maintain. Furthermore, some behaviors are simply not suitable to be modeled with finite state machines, need large calculations, or keep additional state. Some functionality was therefore outsourced to so-called _libraries_, which also spread closely related code across different places. Another minor point were static parameters that are normally defined explicitly in order to be able to load them from a configuration file or modify them from the simulator (cf. Section 3.3.5). Since the complete behavior was a single module, parameters for all options had to be defined in a single place (actually, a representation `BehaviorParameters` existed for that purpose). However, it was rather impractical to have all those parameters in one large file, and thus seldom used. In 2018, we already started to move away from a single hierarchy of CABSL options (cf. [24, p. 34]). The main problem with the _behavior options_ in 2018 was that they could not be passed any parameters, making them useless for behaviors such as walking to a point or doing a specific kick. On the other hand, this anonymity was a desired property to achieve exchangeability of behavior components. We realized that it might not be a good idea to try to fit all behavior levels in the same formalization, but instead split the behavior into two layers: one that would decide _what_ the robot should do, where options could easily be added or removed, and another one that would realize _how_ the robot fulfills this request. This insight has been the foundation of our new behavior framework which we call the _Skills and Cards_ system.

### 6.1.1 Skills

A _skill_ is a behavior component that executes a task because a higher-level component requests it to do so. It can be passed parameters by its caller. Skills can call other skills to further decompose the behavior into sub-tasks, forming a hierarchy eventually filling the low-level commands to the motion system. Technically, skills consist of two code constructs: a _skill interface_ and a _skill implementation_. The interface exports the signature by which it can be called by other skills. This also allows to have multiple implementations for the same skill without the callers needing to know which of them they should use.

Skill interfaces are declared in the `Skills` namespace in the file `Representations/BehaviorControl/Skills.h` using the `SKILL_INTERFACE` macro. The first argument to the macro is the name of the skill. Optional further arguments specify the parameters that the skill takes, starting with the type in parentheses followed by its name (similar to the definition of members in streamable classes, cf. Section 3.4.3). Default arguments are possible by specifying the default value in parentheses after the type, but as usual, can only be followed by other default arguments. This is an example:

``` c++
namespace Skills
{
    SKILL_INTERFACE(GoToBallAndKick, (const Pose2f&) kickPose,
                                     (KickType) kickType,
                                     (float)(10000.f) length);
}
```

This macro actually declares a struct with the given skill name that functions as container for the parameters. Additionally, a class called `<name>Skill` is generated which is a proxy object that dispatches external calls to the skill implementation.

The definition of a skill interface is similar to that of a module (cf. Section 3.3.2), i. e. a base class is macro-generated which is inherited by the actual implementation. The following statements are available in a skill interface definition:

- `IMPLEMENTS` declares that this class contains an implementation for a specific skill interface. It adds the virtual methods `reset`, `isDone`, `isAborted`, `preProcess` and `postProcess` and the pure virtual method `execute`. Each of them takes a constant reference to the skill interface, allowing a method to access the values that have been passed to the skill and overloading them in case multiple skills are implemented in the same class. `preProcess` and `postProcess` are called every frame before respectively after the behavior is executed. This is useful e. g. to declare debug drawings. `reset` is called immediately before `execute` if the skill has not been called in the frame before. `isDone` and `isAborted` can report the status to the caller.
- `CALLS` declares that this skill implementation calls another skill. It is available under the name `the<name>Skill` and can be called with the function call operator. The status can be queried with `isDone` and `isAborted`.
- `REQUIRES` declares that this skill implementation accesses a representation that has to be provided before the behavior is run.
- `USES` declares that this skill implementation accesses a representation which does not necessarily have to be updated before the behavior is run.
- `MODIFIES` declares that this skill implementation modifies a representation that is provided by the module in which the skill is run. This is restricted to the representations that are part of the `SkillRegistry`.
- `DEFINES_PARAMETERS` and `LOADS_PARAMETERS` have exactly the same meaning as in module definitions. However, `LOADS_PARAMETERS` prepends `BehaviorControl/` to the generated file name.

Skill implementations have to be published to the system using the `MAKE_SKILL_IMPLEMENTATION` macro which takes the name of the skill implementation class as an argument. The following is an example of a skill implementation:

``` c++
SKILL_IMPLEMENTATION (GoToBallAndKickImpl,
{,
    IMPLEMENTS(GoToBallAndKick),
    CALLS(Stand),
    CALLS(WalkToTarget),
    REQUIRES(MotionInfo),
    REQUIRES(RobotPose),
    MODIFIES(MotionRequest),
});
class GoToBallAndKickImpl : public GoToBallAndKickImplBase
{
    void execute(const GoToBallAndKick& p) override
    {
    if(isReadyToKick(p.kickPose, p.kickType) ||
       (theMotionRequest.motion == MotionRequest::kick &&
        theMotionInfo.motion != MotionRequest::kick))
    {
        theMotionRequest.motion = MotionRequest::kick;
        theMotionRequest.kickRequest.kickMotionType = p.kickType;
    }
    else
    {
        theWalkToTargetSkill(p.kickPose);
    }
};

MAKE_SKILL_IMPLEMENTATION(GoToBallAndKickImpl);
```

There can be multiple implementations for the same skill. To select which one should be used, the file `skills.cfg` exists. Skills that only have one implementation _must not_ be mentioned in this file. It looks like this:

``` c++
skillImplementations = [
    {skill = WalkToPoint; implementation = WalkToPointImpl;},
];
```

### 6.1.2 Cards

A _card_ is a behavior component that associates actions with the conditions under which they should be executed. While skills execute requests, cards can decide for themselves whether they should be run. The following example illustrates this: The `GoToBallAndKick` skill takes a kick pose and a kick type as parameters. It does not decide whether and where to kick. In contrast, the `KickAtGoalCard` evaluates whether it is possible to do so and then calls the `GoToBallAndKick` skill with the appropriate parameters. Of course, the `GoToBallAndKick` skill is also called from other cards, such as passing to a teammate.

Technically, this conceptual difference to skills manifests in the following ways:
- Cards cannot take parameters and do not need separate interface declarations. Since a card contains only one behavior, its methods do not take a parameter as no overloading is necessary.
- Cards cannot modify output representations (they should call skills for that).
- Cards are invoked in a different way than skills (not via the `CALLS` macro).
- Cards do not have the `isDone` and `isAborted` methods.
- Cards have the `preconditions` and `postconditions` methods to influence when they are run. The preconditions specify the conditions under which the card can be entered, i.e. whether it should be run when it was not active in the previous frame. The postconditions specify the conditions under which the card should be left, i. e. whether it should not be run when it was active in the previous frame. By default, the postconditions are the negation of the preconditions.

Otherwise, the definition of a card is very similar to that of a skill:

``` c++
CARD(KickAtGoalCard,
{,
    CALLS(GoToBallAndKick),
    REQUIRES(BallModel),
    REQUIRES(RobotPose),
    DEFINES_PARAMETERS(
    {,
        /** Distance of the ball to the goal to enable kicking . */
        (float)(3000.f) maxGoalDistance,
    }),
});

class KickAtGoalCard : public KickAtGoalCardBase
{
    bool preconditions() const override
    {
        return (theRobotPose * ballPosition
                - Vector2f(4500.f, 0.f)).norm() < maxGoalDistance;
    }

    bool postconditions() const override
    {
        return (theRobotPose * ballPosition
                - Vector2f(4500.f, 0.f)).norm() > maxGoalDistance + 1000.f;
    }

    void execute() override
    {
        const Pose2f kickPose = getKickPoseFromBallAndDirection(ballPosition,
                                (theRobotPose.inversePose * Vector2f(4500.f, 0.f)
                                - ballPosition).angle(), KickType::walkForwards);
        theGoToBallAndKickSkill(kickPose, KickType::walkForwards);
    }

    const Vector2f& ballPosition = theBallModel.estimate.position;
};

MAKE_CARD(KickAtGoalCard);
```

To build hierarchies of cards the system uses so-called _decks_ and _dealers_. Decks are collections of cards that a dealer can choose from. The only dealer that is currently implemented is the `PriorityListDealer`. It simply takes the deck as a list sorted from highest to lowest priority and selects the highest priority runnable card, where _runnability_ is determined based on the preconditions and postconditions. A deck can have the _sticky_ property which leads to slightly different behavior in the dealer: Before going through the deck, it checks whether the postconditions of the card from the previous frame are still not fulfilled, and if so, it is dealt again. This means that the previously selected card can continue to run even if there are higher priority cards that can also run.
