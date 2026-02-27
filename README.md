For this homework, I took my webpage from HW6 and decided to adjust it so that it would look good on mobile and at different screen sizes.

1. Changes I made
    I added a lot of media queries and ended up with 5 breakpoints. For most of the changes at any given breakpoint I had to change the elements of the flex-box so that items changed from being in rows to columns or vice versa. One big change I had to make was with my page layout at the breakpoint of 700px. I had to change my grid template areas, because my sidebar looked really bad on the side of the smaller page so I moved it to the bottom, so that was a fun little challenge to figure out, but I was surprised how simple that was.

2. Why my breakpoints?
    I chose the custom breakpoints I did a lot based on trial and error. I had my webpage open and then dragged the screen from the right, whenever something started to look off or unnatural I would use the inspect to get the pixels and think about how to make an adjustment so that it looked better. Then once that adjustment was made, I would do the same process of seeing at what point things looked off or strange and using that as a breakpoint. My breakpoints were at (1200px, 1010px, 860px, 700px, and 385px). 

    I looked it up and these are the breakpoints for bootstrap: (576px, 768px, 992px, 1200px, and 1400px)
    Honestly I'm surprised at how similar my breakpoints were. Obviously that are not the exact same, but in both cases there are five breakpoints and I feel like they are in the same general range. I don't know much about bootstrap so it would be interesting to learn why they have those values.

3. What would I have done differently?
    One thing that I want to learn how to do more is really on more relative measurements instead of hardcoding so much like this many px for this or that. Doing that works really well if you are just building a website for one size, but you have to do a lot of adjustment when you are making it for other sizes. So if I were to start the project from scratch, focusing on making it responsive I would try and not specify as much with px, but maybe try other things like % and vw/vh just to see if that helps. 