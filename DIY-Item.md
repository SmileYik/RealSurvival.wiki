# DIY Item  
  
I will tell you how to create a RealSurvival Item  

Before the beginning, you need know the command which about DIY items.You can send that command in game to know which command you need.  
 **`/rs help item`** 


At first, You need hold an item in your main hand. You can hold any item in you hand.  
And now you can use there the command to DIY your item.  
You just need to know what mean about the label in RealSurvival.  

    label:
      split: "=>"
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
        - "Hungr:Hungry"
        - "Strainer:Strainer"
  
### The label of `Thirst`,`Sleep`,`Energy` and `Hungr`
If you want your items to make you no longer thirsty, you need hold your item in your hand and send the command:  

`/rs item lore %thirst% %split% 100%`.  

After do that right-click your item, you will find that your no longer thirsty.  
As same as `Sleep`,`Energy` and `Hungery`,you can use this to make you full sleep, full of energy or no longer hunger:  

    /rs item lore %sleep% %split% 100%
    /rs item lore %energy% %split% 100%
    /rs item lore %hungery% %split% 20
  
This is the command's format:  
  
    /rs item lore [label] %split% [a number]%
    /rs item lore %hungery% %split% [a number]  
  
tip: [label] is `%sleep%`,`%energy%` or `%thirst%`  
  
### The label of `DrugEffect`, `MedicineDuration` and `Treatable`  
You need taking medicines whan you get ill. So that you need some medicines. This is a way to DIY a medicine.
Be sure your DIY item has two labels if you want to DIY a medicine. The first one is `MedicineDuration`, it means
 that medicine duration. The second is `DrugEffect`, it means how many percents will be recoveried per second.  
You can use these commands to create a simple medicine:  
  
    /rs item lore %drugeffect% %split% 0.1%
    /rs item lore %medicineduration% %split% 60  
  
The two commands can create a medicine what can recovery 0.1% per second and duration 60s.  
  
And now you have a simple medicine, on the basis of that we add another label --- `Treatable`. `Treatable` means only effect on the illness what you set. Let us use this command:  
  
    /rs item lore %treatable% %split% cold;fever  
  
Then your medicine only effect on `cold` and `fever`.

There is the format of medicines:  
  
    /rs item lore %drugeffect% %split% [a number]%
    /rs item lore %medicineduration% %split% [a number]
    /rs item lore %treatable% %split% [illness1's name];[illness2's name];[...];[illness3's name]
  
  
<audio controls="controls">
  <source src="http://m10.music.126.net/20180417133717/f05be8bc6c4d7e8449b49673d936e73b/ymusic/6ca5/3d32/f43b/147399e3042530046ffbbcbb1965ac83.mp3" type="audio/mp3" />
<embed height="100" width="100" src="http://m10.music.126.net/20180417133717/f05be8bc6c4d7e8449b49673d936e73b/ymusic/6ca5/3d32/f43b/147399e3042530046ffbbcbb1965ac83.mp3" />
</audio>  
  
### The label of `Weight`  
`Weight` label can set an item's weight.  
You can use this command to set an item's weight:  
  
    /rs item lore %weight% %split% [a number]  
  
If you want have an item which weight is 2, you can do that:  
  
  /rs item lore %weight% %split% 2  
  
### The label of `Strainer`  
The format is:  
  
    /rs item lore %strainer% %split% [a number]  
  
This indicates the durability of the filter.  
  
### The label of `Illness` and `IllnessProbability`  
If you want use an item and then make you ill, you can do that:  
  
    /rs item lore %illness% %split% cold;fever  
    /rs item lore %illnessprobability% 20%  
  
And now if you use the item you will have a 20% chance of catching a cold and have a 20% chance of catching a fever.  
The format is:  
  
    /rs item lore %illness% %split% [illness1's name];[illness2's name];[...];[illness3's name]  
    /rs item lore %illnessprobability% [a number]%
  
### The label of `Temperature`
**This will only work for clothes.**  
**If other item has this label, the item will work for workbench which type is FURNACE, you should hold the item and right-click workbench, the workbench's temperature will rise**  
The format is:   
  
    /rs item lore %temperature% %split% [a number]%  
  
If you send this command:  
  
    /rs item lore %temperature% %split% 120%  
  
Your somatosensory temperature will be 120% of the normal somatosensory temperature.  
  
### `EffectName`  
Format:  
  
    /rs item lore %effectname% %split% [Illness's name]  
  
It will let you get Illness's effect, but not let you sick.