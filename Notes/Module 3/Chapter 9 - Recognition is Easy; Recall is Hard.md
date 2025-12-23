# Recognition is Easy
An interesting aside is that face recognition is a special type of recognition: it has its own dedicated mechanisms in our brains, hardwired in by evolution; we do not have to learn to recognize human faces

Similar mechanisms make our visual system fast at recognizing complex patterns, although unlike face recognition, they develop largely through experience rather than being wired in from birth.
- You can easily recognize a map of Europe, maybe even without labels

# Recall is Hard
Recall is long-term memory reactivating old neural patterns without immediate similar perceptual input. 
- Much harder than reactivating a neural pattern with the same or similar perceptions

The coordination and timing required to recall a memory increase the likelihood that the wrong pattern or only a subset of the right pattern will be activated, resulting in a failure to recall.

# Implications for UI Design
The relative ease with which we recognize things rather than recall them is the basis of the graphical user interface (GUI)

**See and choose is easier than recall and type.** Show users their options and let them choose among them, rather than force users to recall their options and tell the computer what they want
- This rule is the reason GUIs have almost replaced command-line user interfaces (CLIs) in personal computers
- By contrast, using language to control a software application sometimes allows more **expressiveness** and **efficiency** than a GUI would.
	- This is why CLIs are still good if users can easily recall what to type

**Use pictures where possible to convey function.** People recognize pictures very quickly, which also stimulates the recall of associated information
- Today’s user interfaces often use pictures to convey function
	- Ex. desktop or toolbar icons, error symbols, etc.
- Pictures that people recognize from the physical world are useful because they can be recognized without needing to be taught (as long as pictures match meanings)
- **Memorable** icons and symbols hint at their meaning, are distinguishable from others, and consistently mean the same thing, even across applications.
![[Pasted image 20251013173344.png]]

## Use thumbnail images to depict full-sized images compactly
Recognition is fairly **insensitive** to the size in which objects and events are displayed. 
- After all, we have to be able to recognize things independently of their distance from us. 
- What is important are **features**

Displaying small thumbnails instead of full-sized images allows people to see more of their options, their data, their history, etc., at once

## The larger the number of people who will use a function, the more visible the function should be
If a software application hides its functionality and requires its users to recall what to do, some percentage of users will fail
- Make functions that many people need highly visible, so users see and recognize their options rather than having to recall them
- Functionality that few people will use—especially when those few people are highly trained—can be hidden

## Use visual cues to let users recognize where they are
It is a well-known Web design rule that all pages in a Web site should have a common distinctive visual style so people can easily tell whether they are still on the site or have gone to a different one.
- Slight but systematic variations on a site’s visual style can show users which section of the site they are in.

Some desktop operating systems allow users to set up multiple desktops as locations for different categories of work. Each has its own background graphic to allow easy recognition.

## Make authentication easy to recall
People know that it is hard to recall arbitrary facts, words, and sequences of letters or digits.
- That is why they often write passwords and challenge-question answers down and keep the information in places that are easy to reach and thus insecure. 
- Or they base passwords on their children’s initials, their birthdates, their street address, and other information they know they can recall.
- Both are bad

We can at least not make it hard for people to recall their login information
- we can give users the freedom to create passwords they can remember and challenge questions for which they can remember
- let users supply password hints that the system can present to them, under the assumption that users can devise hints that will serve as a recall probe for them but not others