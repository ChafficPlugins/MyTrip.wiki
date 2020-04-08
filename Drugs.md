# Crafting

## Recipe
![](https://www.spigotmc.org/attachments/lsd-png.499358/)

All drugs are working exactly like this but with their own ingrediants.
If experimental feature druggingstation is activated you can only craft drugs in there.

## Druggingstation
![](https://www.spigotmc.org/attachments/druggingstation-png.501881/)

# Creating own drugs

## drugs.yml
*  
*  '1': //put drugnumber here
*    information:
*      Displayname: Codein //durgname
*      ingredients: SPONGE //items to craft drug
*    effects: //add as many effects as you want
*      '1': REGENERATION 
*      '2': LUCK
*      '3': DAMAGE_RESISTANCE
*      '4': CONFUSION
*    consume:
*      duration: 60 //time the drug effects last on average
*      overdose: 5 //amount of drugs you ordinary have to take to die
*    drugnumber: 1 //put drugnumber also here
*  drugnumber has to always be one higher then drugnumber of the drug above