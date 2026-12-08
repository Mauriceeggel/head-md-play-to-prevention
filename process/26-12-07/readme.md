
# 𖨠 26-12-07 Prototype 𖨠

![cover](/process/26-12-07/img/01.jpeg)

Today we are going to create paper prototypes—in part to determine the most important interactions or elements of the experience—and this afternoon we will conduct some tests.

<hr>

# First Prototype

For this first prototype, we first had to define the main interaction screens: <br> 1. Contact | 2. Chat | 3. Chapter (secondary)

![proto](/process/26-12-07/img/IMG_2898%20-%20Grande.jpeg)

This prototype simulates a basic interaction in the form of a chat:

![paper-proto-v01](/process/26-12-07/img/IMG_2893%20-%20Grande.jpeg)

# Prototype testing

## Pierre :

- How can we understand that Camille’s video was taken out of context ? How can we grasp that it’s an awkward situation for Camille ?
    - If it’s a video, that will certainly be clearer. 
- The group must have a specific name that communicates the connection between the individuals in the group.
- The clock display seems to cause confusion — Pierre end up clicking on the clock rather than the notifications.
- How can one tell that it is Camille who is being mocked within the group? And how can one understand the connection between how Camille is treated within the group versus in one-on-one interactions ?

## Marked (Prabu) :

- How to laugh about the situation | Prabu suggests that, in the initial responses, it would be okay to laugh at Camille. --> We could send the sticker or the video.
- Being thrust into this situation happens very instantly—figuring out the dynamics...
- Prabu wondered right away whether he was a bully and if he takes part in the harassment.
- At what level does the intensity of the responses begin? Does it keep getting worse and worse?
- It needs to be understood from the start what kind of connection we have with Camille, and that the video of her in the group is awkward.

## St-Christophe (Juliana, Emily, Claire) :

- Can we control time? Control the clock?
- The relationships between the characters are unknown—it would be good to know how the characters are connected to one another.
- Is it necessary to add the contact page?

<hr>

![img01](/process/26-12-07/img/IMG_2902%20-%20Grande.jpeg)

![img01](/process/26-12-07/img/IMG_2906%20-%20Grande.jpeg)

![img01](/process/26-12-07/img/IMG_2907%20-%20Grande.jpeg)


# Paper prototype summary 

There were 3 test sessions: Pierre, Prabu, and the St-Christophe group (Juliana, Emily, Claire).

### 1. The context isn't clear (came up in all 3 tests)

This is the main problem. Players are dropped into the situation without knowing:
- who Camille is to them: what their connection to her is (Pierre, Prabu)
- how the characters are connected to each other (St-Christophe)
- what the group is: its name should already say what links its members (Pierre)

This setup should be in place from the start, before the first choice.

### 2. Players don't see that the video makes Camille uncomfortable

- Players don't understand that it's taken out of context, or that it's awkward for Camille (Pierre, Prabu).
- It isn't clear that Camille is the one being mocked in the group (Pierre).
- The gap between how Camille is talked about in the group and in private chats isn't visible (Pierre). Yet that contrast is central to the game.
- Idea: a real video (even a short one) would make the situation clearer than describing it on paper.

### 3. The player's role and how intense it gets

- Prabu immediately wondered whether he was playing a bully and whether he was part of the harassment. That shows the game makes people think, but also that the player's role isn't defined.
- He suggests letting the player laugh at Camille at first (sending the sticker or the video), so the turn feels more realistic.
- Pacing questions: how intense are the responses at the start? Does it keep getting worse? Being dropped into the situation feels too sudden.

### 4. Interface

- The clock could confusing: Pierre clicked on it instead of the notifications.
- St-Christophe asked the opposite: can we control time with the clock? We need to choose: either it becomes a real mechanic, or it should stop looking clickable.
- Is the Contacts page needed? It could actually help show how the characters are connected.

# Gameloop

```mermaid
flowchart TD
    A["<b>1. NOTIFICATION</b><br>lock screen, the clock moves forward, a message comes in"]
    B["<b>2. READ</b><br>open the conversation (the group or Camille in private)"]
    C["<b>3. CHOOSE</b><br>reply with a tag: discourage / neutral / encourage<br><i>(or don't reply: silence is also a choice)</i>"]
    D["<b>4. REACTION</b><br>the others react; Camille's avatar and the flames change"]
    E["<b>5. TIME PASSES</b><br>back to the lock screen, next notification"]

    A --> B --> C --> D
    D -->|conversation continues| B
    D -->|new message elsewhere| A
    D -->|moment is over| E
    E -.-> A
```