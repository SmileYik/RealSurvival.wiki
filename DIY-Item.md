# DIY Item  
  
I will tell you how to create a RealSurvival Item  

Before the beginning, you need know the command which about DIY items.You can send that command in game to know which command you need.  
 **`/rs help item`** 


At first, You need hold a item in your main hand. You can hold any item in you hand.  
And now you can use there the command to DIY your item.  
You just need to know what mean about the label in RealSurvival.  

    label:
      split: "=>"
      remove:
        - "秒"
        - "℃"
      labels:
        - "Thirst:Thirst"
        - "Sleep:Sleep"
        - "Energy:Energy"
        - "Weight:Weight"
        - "Illness:IllnessName"
        - "Treatable:Treatable"
        - "DrugEffect:Drug Effect"
        - "Temperature:Temperature"
        - "IllnessProbability:Illness Probability"
        - "MedicineDuration:Medicine Duration"
        - "Hungery:Hungry"
        - "Strainer:Strainer"
  
## The label of `Thirst`,`Sleep`,`Energy` and `Hungery`
If you want your items to make you no longer thirsty, you need hold your item in your hand and send the command:  

`/rs item lore %Thirst% %split% 100%`.  

After do that right-click your item, you will find that your no longer thirsty.  
As same as `Sleep`,`Energy` and `Hungery`,you can use this to make you full sleep, full of energy or no longer hunger:  

    /rs item lore %Sleep% %split% 100%
    /rs item lore %Energy% %split% 100%
    /rs item lore %Hungery% %split% 20
  
This is the command's format:  
  
    /rs item lore [label] %split% [a number]%
    /rs item lore %Hungery% %split% [a number]  
  
tip: [label] is `%Sleep%`,`%Energy%` or `%Thirst%`  
  
## The label of `DrugEffect`, `MedicineDuration` and `Treatable`  
You need taking medicines whan you get ill. So that you need some medicines. This is a way to DIY a medicine.
Be sure your DIY item has two labels if you want to DIY a medicine. The first one is `MedicineDuration`, it means
 that medicine duration. The second is `DrugEffect`, it means how many percents will be recoveried per second.  
You can use these commands to create a simple medicine:  
  
    /rs item lore %DrugEffect% %split% 0.1%
    /rs item lore %MedicineDuration% %split% 60  
  
The two commands can create a medicine what can recovery 0.1% per second and duration 60s.  
  
And now you have a simple medicine, on the basis of that we add another label --- `Treatable`. `Treatable` means only effect on the illness what you set. Let us use this command:  
  
    /rs item lore %Treatable% %split% cold;fever  
  
Then your medicine only effect on `cold` and `fever`.

There is the format of medicines:  
  
    /rs item lore %DrugEffect% %split% [a number]%
    /rs item lore %MedicineDuration% %split% [a number]
    /rs item lore %Treatable% %split% illness1's
