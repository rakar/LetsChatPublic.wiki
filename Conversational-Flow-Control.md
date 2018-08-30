In the games this platform is intended for, instead of navigating through rooms, one would navigate through the conversation. The basic construct is a Dialog. These contain major discussion lines. Within Dialogs, Intents form the conversational exchanges. These Intents are only "visible" if the Dialog is active. Additionally, Intents containing Context tags are only visible if both the Dialog is active and the Context is active. Any number of Dialogs and Contexts can be active at the same time. Dialogs allow the author to add or remove entire discussion lines as the story progresses while Contexts can control the player's way through a given Dialog.

```xml
  ...
  <Dialog Name="Scene.Intro" Domain="Scene.Intro">
    <Intent Name="mustBeWorking">
      <Expression Value="@sys.text" />
      <Context Name="Question.Working" />
      <Response Text="will u Help me pls">
        <x:Topic Set="Question.HelpMe" />
      </Response>
    </Intent>
    
    <Intent Name="helpYes">
      <Context Name="Question.HelpMe" />
      <Expression Value="@sys.positive" />
      <Expression Value="how" />
      <Expression Value="what do you" />
      <Expression Value="with what" />
      <Response Text="thx so much. i will contact you soon|UNTIL:17:00|DELAYED RU THERE">
        <x:Topic Set="Question.2munichDelayedLoopback" />
      </Response>
    </Intent>
    ...
  </Dialog>
  ...
```

I use a pair of extension tags x:Scene and x:Topic to control active Dialogs and Contexts. I admit the language is a little choppy, x:Scene for Dialogs and x:Topic for Contexts but this may eventually all be hidden by a precompiler anyway. 

Both Scene and Topic work the same way. You can Set, Add, or Remove a value. Add simply adds the value to the list of active items, and Remove simply removes it. Set is a little more complicated. Set will split the value on the last '.' and use the left hand side as a "category". Set removes every item in the list (Dialogs or Contexts) with a matching category and then adds the entire value being Set to the list. 

For example assuming nothing active to start...
```xml
<x:Topic Set="Family.dinnertime">    // topics: Family.dinnertime
<x:Topic Set="Work.latenight">       // topics: Family.dinnertime,Work.latenight
<x:Topic Add="Family.schoolplay">    // topics: Family.dinnertime,Work.latenight,Family.schoolplay
<x:Topic Set="Family.doghouse">      // topics: Work.latenight,Family.doghouse
<x:Topic Remove="Work.latenight"     // topics: Family.doghouse
```

The Set operation uses the last '.' so you could prefix the Topic value with the Scene value if you felt like it, but Contexts don't inherently belong to any particular Dialog. So you could turn on Juliet.InLove across the entire game in one shot. 

The following snippet might be activated when the player is asked for help and the Question.HelpMe Topic/Context made active. If the player says "Why should I help you?" or simply "no", the game will try to convince the player by sequentially trying the two "item" responses below. On the third try the game gives up and asks for a call back if the player changes their mind. At this point it also sets the Topic again to move on and this snippet becomes inactive. 

```xml
      <Intent Name="helpNo">
       <Context Name="Question.HelpMe" />
       <Expression Value="@sys.negative" />
       <Expression Value="why should" />
       <Expression Value="do not know" />
       <Response>
         <x:Select Counter="noHelp">
           <Item>its easy for you. please!</Item>
           <Item>i'm really in trouble. i need ur help.</Item>
           <Default>contact me if u change ur mind
            <x:Topic Set="Question.NoHelp" /></Default>
         </x:Select>
         <x:Counter Inc="noHelp" />
       </Response>
     </Intent>
```
You may notice that there is no "yes" option here. That would be handled by another intent. 

Intents can have multiple Expressions and multiple Contexts. Matching is done against any of the Expressions, but only if all of the Contexts are active and the enclosing Dialog is active.  


