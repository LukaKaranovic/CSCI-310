# We Focus on Our Goals and Pay Little Attention to Our Tools
Attention (i.e., short-term memory) is limited in capacity

People think about their tools only superficially, and then only when necessary.
- When people refocus their attention on their tools, it is pulled away from the details of the task
	- This shift increases the chances of users losing track of what they were doing or exactly where they were in doing it.

- Ex. If your lawn mower stops running while you are mowing your lawn, you will immediately stop and focus on the mower. 
	- Restarting the mower becomes your primary task, with the mower itself as the focus. 
	- You pay scant attention to any tools you use to restart the mower, just as you paid scant attention to the mower when your primary focus was the lawn. 
	- After you restart the mower and resume mowing the lawn, you probably wouldn’t remember where you were in mowing the lawn, except that the lawn itself shows you

# We Notice Things More When they are Related to Our Goals
Our environment is full of perceptual details and events. Obviously, we cannot notice and keep track of everything that happens around us
- When an event happens, the few details about it that we notice and remember later are usually those that were important for our goals at the time of the event

## Inattentional blindness
Inattentional Blindness - When our mind is intensely occupied with a task, goal, or emotion, we sometimes fail to notice objects and events in our environment that we otherwise would have noticed and remembered.

## Change blindness
Ex. show people a picture, then show them a second version of the same picture and ask them how the two pictures differ.
- the second picture can differ from the first in many ways without people noticing
- researchers gave people questions to answer about the first picture, affecting their goals in looking at it, and therefore what features of the picture they paid attention to:
	- people don’t notice differences in features other than those their goals made them pay attention to - **change blindness**

The user-interface design guideline that follows from such findings is to **make changes obvious** and take steps to **draw users’ attention to the change.**
- Ex. A way to draw users’ attention to a new error message is to vibrate it briefly when it first appears

## What happens in our brains
When people passively watch a computer display with objects appearing, moving around, and disappearing, the visual cortex of their brains registers a certain activity level.
- When people are told to **look for** (i.e., pay attention to) certain objects, the activity level of their **visual cortex increases significantly.**
- When they are told to **ignore** certain objects, the neural activity level in their visual cortex actually **drops when those objects appear**

# We Use External Aids to Keep Track of What we are Doing
Because our short-term memory and attention are so limited, we learn not to rely on them. Instead, we mark up our environment to show us where we are in a task
- **Counting objects**. If possible, we move already counted objects into a different pile to indicate which objects have already been counted.
- **Reading books**. When we stop reading, we insert bookmarks to show what page we were on.

Implications:
- interactive systems should indicate what users have done versus what they have not yet done.
- interactive systems should allow users to mark or move objects to indicate which ones they have worked on versus which ones they have not worked on.
![[Pasted image 20251014205904.png]]

# We Follow the Information “Scent” Toward Our Goal
Focusing our attention on our goals makes us interpret what we see on a display or hear in a telephone menu in a very literal way

Ex. If the goal in their head is to make a flight reservation, their attention will be attracted by anything displaying the words “buy,” “flight,” “ticket,” or “reservation.”

The goal-seeking strategy of following the information scent, observed across a wide variety of situations and systems, suggests that interactive systems should be designed so that the scent is strong and really leads users to their goals.
- designers need to understand the goals that users are likely to have at **each decision point** in a task, and ensure that:
	- each choice point in the software provides options for every important user goal 
	- interface clearly indicates which option leads to which goal

# We Prefer Familiar Paths
While pursuing a goal, people take **familiar** paths whenever possible rather than exploring **new** ones, especially when working under deadlines.
- Exploring new paths is problem solving, which severely taxes our attention and short-term memory
- Even if we discover or are told that there is a “better” way, we may stick with the old way because it is familiar, comfortable, and, most important, requires little thought

Implications
- **Sometimes mindlessness trumps keystrokes**. With software intended for casual or infrequent use, such as bank ATM machines or household accounting applications, allowing users to become productive quickly and reducing their need to problem-solve while working is more important than saving keystrokes
	- With software that is used all day by highly trained users, unnecessary extra keystrokes needed to perform a task are very costly
- **Guide users to the best paths**. From its homepage, software should show users the way to their goals. Provide a clear information scent!
- **Help experienced users speed up**. Make it easy for users to switch to faster paths after they have gained experience.
	- Slower paths for newcomers should show users faster paths if there are any
		- Ex. hovering only copy icon shows the 'Ctrl + C' shortcut.

# Our Thought Cycle: Goal, Execute, Evaluate
Cyclical pattern:
- Form a **goal** (e.g., open a bank account, eat a peach, or delete a word from a document). 
- Choose and **execute** actions to try to make progress toward the goal. 
- **Evaluate** whether the actions worked—that is, whether the goal has been reached or is nearer than before. 
- Repeat until the goal is reached (or appears unreachable).

How can software support users in carrying out the goal–execute–evaluate cycle?
- **Goal**. Provide clear paths (including initial steps) for the user goals that the software is intended to support.
- **Execute**. Software concepts (objects and actions) should be based on the task rather than the implementation. Provide a clear information scent at choice points to guide users to their goals
- **Evaluate**. Provide feedback and status information to show users their progress toward the goal. 
	- Allow users to back out of tasks that didn’t take them toward their goal.

# After We Achieve a task’s Primary Goal, We Often Forget Cleanup Steps
The goal–execute–evaluate cycle interacts strongly with short-term memory.
- Part of the focus of attention is our current goal. 
- The rest of our attentional resources are directed toward obtaining the information needed to achieve our current goal.

When we complete a task, the attentional resources focused on that task’s main goal are freed to be refocused on other things that are now more important.
- once we achieve a goal, everything related to it often immediately “falls out” of our short-term memory (we forget about it)
