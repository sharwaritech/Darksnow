# Darksnow
import random 
# greetings to the user 
name = input("what is your name? ")
print("Hello",name )
# random Fact Box
animals = ["Elephants can't jump" , "Immortal jellyfish" , "Giraffes hum" ,
            "Dolphins have names for each other" , "Dolphins have names for each other" ,
             "Butterflies taste with their feet" , "Cows have best friends" , 
              "Polar bear skin is black" ]
humans = ["Your brain has no pain receptors" , "Your eyes see the world upside down" , 
            "Your eyes see the world upside down" , "The liver can regenerate itself" ,
            "You're more bacteria than human" , "Some people can hear their eyeballs move" ,
            "You're born with ~270 bones, but end up with 206" , "Goosebumps are a leftover survival trait"]
places = ["Bhangarh Fort, India - so haunted, it's illegal to enter after sunset" ,
          "Aokigahara Forest, Japan - called the Suicide Forest, eerily quiet due to dense trees"
          , "There's a town called 'Dull' in Scotland" , "Boiling River exists in Peru" ,
          "There's an island inside a lake, inside an island, inside a lake, on an island" ,
          "Africa is the only continent in all 4 hemispheres" , "There's a 6-million-bone catacomb under Paris" ,
          "A ticking sound comes from Earth's ocean floor in the Pacific" , "In Mexico, there's an island full of dolls hanging from trees"]
facts = animals+humans+places
# ask user if they want a fact or not 
ask = input("Do you want to know a cool fact? cause it looks like you need it. (yes/no) ").lower()

if ask == "yes":
    #ask for category
    category = input("which category would you like beautiful? (animals/humans/places): ")

    if category == "animals":
        fact = random.choice(animals)
        print("Animal Fact:", fact)
    elif category == "humans":
        fact = random.choice(humans)
        print("Human Fact:", fact)
    elif category == "places":
        fact = random.choice(places)
        print("Place Fact:", fact)
    else:
        print("Sorry, I don't know that category dumbo.")
elif ask == "no":
    print("Oh ok, rude:(")
else:
    print("Are you dumb? I said type yes or no!")
