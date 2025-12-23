# How Color Vision Works
The retina at the back of the human eye has two types of light receptor cells: **rods and cones**
- The rods are sensitive to overall brightness 
	- We don't really use our rods at all anymore, they only function at low levels of light.
	- They are for getting around in poorly lighted environments
- The three types of cones are sensitive to different frequencies of light
- **Low frequency**. These cones are sensitive to light over almost the entire range of visible light, but are most sensitive to the **middle (yellow) and low (red) frequencies.** 
- **Medium frequency**. These cones respond to light ranging from the high-frequency blues through the lower middle frequency yellows and oranges. Overall, they are **less sensitive than the low-frequency cones.** 
- **High frequency**. These cones are most sensitive to light at the upper end of the visible light spectrum—**violets and blues**—but they also respond weakly to middle frequencies, such as green. These cones are much **less sensitive overall than the other two types of cones,** and also less numerous. 
- ![[Pasted image 20251011155120.png]]

One might wonder how the brain combines the signals from the cones to allow us to see a **broad range of colors**. The answer is by **subtraction**.
- Three **color-opponent channels:**
	- Neurons in the visual cortex at the back of our brain subtract the signals coming over the optic nerves from the medium- and low-frequency cones, producing a red–green difference signal channel.
	- Other neurons in the visual cortex subtract the signals from the high- and low-frequency cones, yielding a yellow–blue difference signal channel
	- A third group of neurons in the visual cortex adds the signals coming from the low- and medium-frequency cones to produce an overall luminance (or black–white) signal channel.

# Vision is Optimized for Contrast, Not Brightness
All this subtraction makes our visual system much more sensitive to differences in color and brightness—that is, to contrasting colors and edges—than to absolute brightness levels.
- ![[Pasted image 20251011155413.png]]

# The Ability to Discriminate Colors Depends on How Colors are Presented
Even our ability to detect differences between colors is limited. Because of how our visual system works, **three presentation factors** affect our ability to distinguish colors from each other:
- **Paleness**. The paler (less saturated) two colors are, the harder it is to tell them apart 
- **Color patch size**. The smaller or thinner objects are, the harder it is to distinguish their colors. 
	- Text is often thin, so the exact color of text is often hard to determine. 
- **Separation**. The more separated color patches are, the more difficult it is to distinguish their colors, especially if the separation is great enough to require eye motion between patches 
- ![[Pasted image 20251011155727.png]]
- Bad example, using white and pale yellow to indicate the step of the reservation process the user was on.
![[Pasted image 20251011155736.png]]

On websites, a common use of color is to distinguish unfollowed links from already followed ones. On some sites, the “followed” and “unfollowed” colors are too similar
- ![[Pasted image 20251011155823.png]]

# Color-Blindness
Having color-blindness doesn’t mean an inability to see colors. It just means that one or more of the color subtraction channels (see the “How Color Vision Works” section) don’t function normally, making it difficult to distinguish certain pairs of colors.
- The most common type of color-blindness is red–green; other types are much rarer. 

Tip: If you are not color-blind, you can get an idea of which colors in an image will be hard to distinguish by converting the image to grayscale,
- as described in the “Guidelines for Using Color” section later in this chapter, it is best to run the image through a color-blindness filter or simulator

# External Factors that Influence the Ability to Distinguish Colors
Factors concerning the external environment also impact people’s ability to distinguish colors. For example:
- **Variation among color displays.** Computer displays vary in how they display colors, depending on their technologies, driver software, or color settings. 
	- Even monitors of the same model with the same settings may display colors slightly differently. 
		- Something that looks yellow on one display may look beige on another.
		- Colors that are clearly different on one may look the same on another. 
- **Grayscale displays.** Although most displays these days are color, there are devices, especially small handheld ones, with grayscale displays.
- **Display angle.** Some computer displays, particularly LCD ones, work much better when viewed straight on than at an angle. When LCD displays are viewed at an angle, colors—and color differences—often are altered. 
- **Ambient illumination.** Strong light on a display washes out colors before it washes out light and dark areas, reducing color displays to grayscale ones
	- Anyone who has tried to use a bank ATM in direct sunlight knows this. 
	- In offices, glare and venetian blind shadows can mask color differences.

These four external factors are usually **out of the software designer’s control.** Designers should, therefore, keep in mind that they don’t have full control of users’ color viewing experience. Colors that seem highly distinguishable in the development facility on the development team’s computer displays and under normal office lighting conditions may not be as distinguishable in some of the environments where the software is used.

# Implications / Guidelines for Using Color
In interactive software systems that rely on color to convey information, follow these five guidelines to assure that the users of the software receive the information:
1. **Distinguish colors by saturation and brightness, as well as hue**. 
	- Avoid subtle color differences. 
	- Make sure the contrast between colors is high (but see guideline 5). 
	- One way to test whether colors are different enough is to view them in grayscale. If you can’t distinguish the colors when they are rendered in grays, they aren’t different enough. 
2. **Use distinctive colors.** The colors that people can distinguish most easily are those that cause a strong signal (positive or negative) on one of the three color-perception channels, and neutral signals on the other two channels. 
	- Not surprisingly, those colors are red, green, yellow, blue, black, and white 
3. **Avoid color pairs that color-blind people cannot distinguish**. Such pairs include:
	- dark red versus black
	- dark red versus dark green
	- blue versus purple
	- light green versus white. 
- Don’t use dark reds, blues, or violets against any dark colors. Instead, use dark reds, blues, and violets against light yellows and greens. 
- Use an online color-blindness simulator to check web pages and images to see how people with various color-vision deficiencies would see them. 
4. **Use color redundantly with other cues.** 
	- Don’t rely on color alone.
	- If you use color to mark something, mark it another way as well. 
		- Apple’s iPhoto uses both color and a symbol to distinguish “smart” photo albums from regular albums.
5. **Separate strong opponent colors**. Placing opponent colors right next to or on top of each other causes a disturbing shimmering sensation.

