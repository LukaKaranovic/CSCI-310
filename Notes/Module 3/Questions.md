## How context impacts perception (past, present, and future)
**Past (our experience):** 
- Perceptual Priming
	- When your perceptual system has been primed to see something beforehand, other things barely register in your perception.
- Mental Frames
	- Mental frames for situation bias our perception to see the objects and events expected in each situation.
		- Can sometimes make us see things that aren't there.
- Habituation
	- Repeated exposure to the same perceptions dulls our perceptual system's sensitivity to them.
- Attentional Blink
	- After we spot or see something important, we are nearly deaf and blind to all other stimuli for 0.15-0.45 seconds.

**Present (current context):**
- We see, hear, or smell things based on the current context.
- The pattern of neural activity that corresponds to recognizing a letter, a word, a face, or any object includes input from neural activity stimulated by the context  
	- This context includes other nearby perceived objects and events, and even reactivated memories of previously perceived objects and events.  

**Future (our goals):**
- Goals guide our perceptual apparatus, so we sample what we need from the world around us. 
- Goals filter our perceptions: things unrelated to our goals tend to be filtered out preconsciously, never registering in our conscious minds
- Goals bias our perception by:
	- Influencing where we look (look for stuff related to goal only)
	- Sensitizing our perceptual system to certain features (Ex. looking for a friend's car who is red makes you only register red cars in a parking lot)

## What each of the Gestalt Principles are, and how they can be used to group things together _and_ make items stand apart

Proximity:
- The relative distance between objects in a display affects our perception of whether and how the objects are organized into subgroups.
	- Objects near each other (relative to others) appear grouped
Similarity:
- Objects that look similar appear grouped, all other things being equal.
Continuity:
- Our visual perception is biased to perceive continuous forms rather than disconnected segments.
	- Ex. we will see sliders has one continuous line rather than two separate lines separated by the handle
Closure:
- Our visual system automatically tries to close open figures so that they are perceived as whole objects rather than separate pieces
Symmetry:
- We tend to parse complex scenes in a way that reduces the complexity
Figure/Ground:
- Our mind separates the visual field into the figure (foreground) and ground (background)
	- Foreground consists of elements of a scene that are the object of our primary attention, background is everything else.
Common Fate:
- Objects that move together are perceived as grouped or related.

## How to apply the Gestalt principles to best layout an interface
The Gestalt principles should work together and not in isolation.
- Proximity 
	- separate groups of on-screen controls, group related data/elements by making them closer to each other than other elements.
- Similarity
	- separate groups of on-screen controls, group related elements by making them look similar to each other.
- Continuity
	- align elements horizontally/vertical, or even on a curve/line to guide the users' attention smoothly
- Closure
	- represent collections of objects as stacks
	- use implied shapes (through closure) to simplify complex pages, reducing visual clutter
- Symmetry
	- have a consistent design across screens
	- align elements symmetrically to make it easier to comprehend
- Figure/Ground
	- pop-up information over content, but keep old content as background so users remember where they were before the pop-up
- Common Fate
	- when selecting multiple things, show them moving together to tell user all of them are being affected.

Make sure to view it under the lens of each Gestalt principle to see if the design suggests any relationships between elements that you do not intend.

## How to structure an interface to make it easier to use and understand
Use terse, structured information such as headings, bullet points, and indentation/formatting. Avoid burying information in repetitive wording.
- The more structured and terse the presentation of information, the more quickly and easily people can scan and comprehend it.
- Long numbers are easier to scan if they are structured (Ex. spaces between every 4 numbers)

Segmenting data fields provides useful visual structure.
- Long numbers are easier to scan if they are structured (Ex. spaces between every 4 numbers)
- Dates being segmented help too

Data-specific Controls:
- Designers can use controls designed specifically to display (and accept as input) a value of a specific time
	- Drop downs showing only valid inputs, etc.

Visual Hierarchy:
- Breaks information into distinct sections, breaks large sections into subsections
- Labels each section/subsection prominently
- Presents sections and subsections as a hierarchy
	- Higher-level sections presented more strongly than lower-level ones

## What factors impact colour perception (including human anatomy, culture, and physical design)
Anatomy: 
- Three types of cones / frequencies and subtraction channels
- Colour-blindness

Environment:
- Display angle
- Variation among colour displays
- Ambient Illumination - Ex. Using an ATM outside on a sunny day

Physical Design:
- **Paleness**. The paler (less saturated) two colors are, the harder it is to tell them apart 
- **Color patch size**. The smaller or thinner objects are, the harder it is to distinguish their colors. 
	- Text is often thin, so the exact color of text is often hard to determine. 
- **Separation**. The more separated color patches are, the more difficult it is to distinguish their colors, especially if the separation is great enough to require eye motion between patches 

## How working memory impacts the user’s ability to use an interface
Working memory is our combined focus of attention: everything that we are conscious of at a given time.
- It is highly limited and very volatile
- We only pay attention to what goal we are trying to achieve and barely anything else.

These things draw our attention **involuntarily**:
- Movement, especially movement near or toward us. 
- Threats
- Faces of other people
- Sex and food

**Implications:**
- Provide adequate mode feedback if your interface has different "modes"
- Showing search terms in search bar along with search results
- Avoid putting competing calls to action on a page
- Allow users to have instructions open while completing the steps
- If navigation depth is greater than two levels, provide navigation "breadcrumb" paths to remind users where they are.

## How attention impacts the user’s ability to use an interface
Attention is highly limited in capacity.
- People think about their tools only superficially and only when necessary
- We notice things more when they are related to our goals
- Inattentional blindness - when our mind is intensely occupied with a task, goal, or emotion, we fail to notice objects and events in our environment that we otherwise would have noticed.
- Change blindness - People are blind to change of things they weren't paying attention to
- We prefer familiar paths or ways of doing things to avoid thinking more
- Thought-cycle is goal, execute, evaluate
- We often forget cleanup steps after achieving a goal.

**Implications:**
- Have to make information "scent" towards a goal clear. 
- Include what users have done vs. what they have not yet done
- Allow users to mark or move objects to indicate which ones they have worked on vs. haven't worked on
- Vibrate things like error messages or create pop-ups that move briefly to draw users' attention to them.
- Perform cleanup steps for the users if possible, or remind them of it (Ex. "You have unsaved changes" pop-up or autosave feature)

## The difference between long- and short-term memory
Short-term memory covers situations in which information is retained for intervals ranging from a fraction of a second to a few minutes. Long-term memory covers situations where information is retained over long periods.

Long-term memory can be inaccurate as details are dropped and the neural activity path may differ when recalling.

Short-term memory is a combination of perceptual and reactivated long-term memories.

## Recognition vs. recall in terms of interface design
Recognition is easy and recall is hard:
- See and choose is easier than recall and type
	- Show users their options and let them choose among them, rather than force users to recall their options
	- GUI > command line
- Use pictures where possible to convey function
- Use thumbnail images to depict full-sized images compactly
- The more people who will use a function, the more visible the function should be
- Use visual cues to let users recognize where they are
- Make authentication easy to recall
	- Let users make their own security questions
	- Let users supply password hints that the system can present to them
