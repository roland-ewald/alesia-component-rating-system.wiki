still under construction...

# Using The Component Rating System

## What it does...
...comming soon...
- rating components
- adaption
- uses (for what)

## Scala, Java
The  TrueSkill Rating System (TSRS) is written in Scala, which is bytecode compatible with Java, so it runs on the JVM. The TSRS can be embedded in your Scala or Java application. One easy way of setting up a Scala developement enviroment is the Scala IDE for eclipse: http://scala-ide.org/ 

TSRS runs in Scala 2.9.2 .

## Simple Example Setup of TrueSkill Rating System
To simply use the TrueSkill Rating System you need to instantiate the class

    val tsrs = alesia.componentrating.TrueSkillRatingSystem()

This instance holds the knowledgebase; updates are also submitted to it. Initially, nothing is known about your components. This changes, as more comparison results are submitted. 

A comparison result is an ordering of components resembling their relative results at the time of the comparison. A simple example will help understand comparison results:

    val comparisonResult = List("Pentium", "486", "C64")

Components are identified by a string. In the above example, a comparison of three components resembling computer models has resulted in an ordering according to their computation power with the "Pentium" model scoring first place, the 468 second and the C64 last.

The TrueSkill Rating System was build to rank compound "teams" formed out of one or more components each. This means, the three components above need to be in teams of one member each:

    val compResult = List( Set("Pernium"), Set("468"), Set("C64") )

For the comparison result to take effect and TSRS updating the knowledgebase accordingly, the comparison result needs to be submitted to the instance of the ranking system:

    tsrs.submitResults(compResult)

Each submission changes the knwoledgebase and updates what TSRS believes to be the real strenght of each component. After several updates, if the submitted comparison results are not to noisy and each component show up in at least some updates, TSRS comes up with a ranking of the components somewhat resemling their "real" (with regards to the submitted comparison results) strengt.

The knowledge base can be accessed in two ways. One, the components can be compared with regards to their current strength using the comparator interface:

    val comparisonOfTwoComponents = tsrs.compare("486", "C64") // will yield some double < 0 here

Second, the strength and uncertainty of each component in the knowledge base can be accessed directly:

    val strength = tsrs.getPoints("Pentium") // will yield some double around 30.0 here
    val uncertainty = tsrs.getUncertainty("Pentium") // will yield some double around 9.0 here

The meaning of thise values are straight forward: the component with higher points is more likely to win a comparison and a higher uncertainty means that the lately submitted comparison results have been somewhat contradictory.

## Advanced Features
### Setting the Rating of a Component
To overwrite the rating of one component or to add a component with a certain rating instead of the default one `injectRating` can be used:

    tsrs.injectRating("ComponentName", 40.0/*Points, Mean*/, 8.0/*Uncertainty*/)

### Partially Reusing the Rating of an old Component after it was updated
It may happen that a component has been updated, that is, its strength has supposedly changed greatly, but the old rating should still be taken into account. In that case, use the same name for the new rating as you did for the old one and call `componentUpdated`:

    tsrs.componentUpdated("ComponentName")

The uncertainty of the Component is increased in the knowledge base to take account of the update. At the point of writing this, it is multiplied by 1.5. 

### Default Values
The TrueSkill algorithm relies on some basic variables that influence its work***
For those variables default values are given in the papers that introduced TrueSkill. The Alesia Component Rating System holds these variables in the class `TrueSkillDefaultValues`, an instance of which can be implicitely passed to `TrueSkillRatingSystem`. For most purposes, nothing needs to be passed and the default values as given by the paper of Herbrich are used. 

If you want to change a variable refer to the following example (setting the "skill chain" beta to 500):

    val myDefaultValues = new TrueSkillDefaultValues(beta = 500.0)
    val tsrs = alesia.componentrating.TrueSkillRatingSystem()(myDefaultValues, new AdvancedOptions)

Note that `new AdvancedOptions` part is necessary here due to a limitation of Scala (both parameters need to be stated).
The default values you can change are: the default skill consisting of mean and uncertainty (example: `defaultSkill = new NormalDist( myMean, myUncertainty )`), draw propability `pDraw`, skill chain `beta`, uncertainty additive factor tau `tau`, accuracy of the approximative algorithm `delta` (note: the closer to 0 the more accurate) and the debug flag `debug`.

### Partial Play Component Factors
The original inventors of TrueSkill considered a scenario, where a player, could propably not participate in the whole game but rather leave or join after some time. To take account of that partial play was develloped. 
When submitting game results to the TrueSkillRatingSystem a player can be marked as contributing only partly to his teams performance in this game. To set the partial play factor for a component to 50%:

    tsrs.setPartialPlayFactor("myComponentName", 0.5)

This is persistent within the TrueSkillRatingSystem instance.

### The Influence of Team Size
One of the more controversial features of TrueSkill is the influence it gives to team size on the supposed team strength: the strenght of the team equals the sum of the strength of its components. The result is, that components, which play in bigger teams more often, are ranked lower. 

There are some applications, for which a different approach is prefered. For example, the team strength could be around the average strength of this teams components, so the influence of team size (almost) removed. 
This can be set in the `advancedOptions`, which are then passed to the TSRS on construction:

    val tsrs = TrueSkillRatingSystem()(new DefaultOptions, new AdvancedOptions(useVPBalancing=true))

Note that, if any options are passed, both must be present. The above example uses the Virtual Player Team Size Balancing which was observed to be somewhat closer to the desired effect than the Partial Play Team Size Balancing.