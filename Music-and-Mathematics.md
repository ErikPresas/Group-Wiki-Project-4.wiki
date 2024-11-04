# Music and Mathematics

## Intro
From the times of lyres and lutes in ancient Greece, to the works of classical composers like Bach, to the modern music genres of today, music has been inextricably linked with the rise and fall of civilizations across the world. Similarly, the advancement of mathematics that have occurred since the first mathematicians began thinking of how numbers interacted has shaped the modern world as well. With both of these forces growing alongside the advancement of civilization, it makes sense that they may be linked to one another.

## The Basics of Music and Math
### Notes
When speaking of how math and music relate, the easiest point to begin looking at is how notes and rests are divided amongst themselves. A note indicates when a sound should be played, while a rest indicates a period of silence. The most basic form of both notes and rests is the whole note (since notes and rests share the same subdivision process, they will both be referred to as a note from henceforth), which will mean to play a full measure worth of sound. Following this would be the half note, indicating that half the measure would be sound. Next would be the quarter note, then the eighth note, and so on. What this shows is that the most simple of notes follow a pattern of powers of 2 to determine how each note can be further subdivided (Wildridge, 2019). While there are more complex note markings, such as triplets and fifths, those are more advanced and need not be mentioned at this time.


![Note Sub Snipped](https://github.com/user-attachments/assets/52dc9074-4e17-45da-9c10-8becd1405f2b)

https://www.m5music.hk/en/dictionary/semiquaver-note/, Graph of Note Subdivisions

### Frequency
Frequency, in music, refers to the number of sound wave cycles that occur in a second, which end up determining the pitch of the notes that are heard. Higher frequencies created higher pitched notes, while lower frequencies will create a lower pitched note. Interestingly, though two different instruments may play a note at the same frequency they will end up sounding different. While a given note has a base frequency, called the **fundamental frequency**, different instruments will play that same note at the instruments **harmonic frequency**, which is an exact multiple of the fundamental frequency of the note (Stansfield, 2021). Each instrument will play this harmonic frequency at a different volume from one another, allowing it to distinguish itself from other instruments playing the same note.

### Harmonies
When playing more than one note at a time in music, some combinations will produce pleasant sounds while others produce sounds that seem to clash with each other. When these notes come together to create a nice sound, this is known as a **harmony**. What causes these harmonies to actually sound pleasant however is the ratio of the frequencies between the notes. When one note is played at twice the frequency of another note, they are known as being an octave apart from one another. When the numbers in the ratio of a harmony are small and simple, it results in a pleasant sound (Stansfield, 2021). Some other examples of simple harmonies are fifths (ratio of 2:3) and fourths (ratio of 3:4).

![harmonics snipped](https://github.com/user-attachments/assets/1c9fb16a-2349-4367-8ea1-e6942224f0ae)

https://samim.io/p/2023-04-23-fundamental-frequency-harmonics-resonance/, Image showing the frequencies of different harmonies as well as how the waveform changes for different harmonies

## Beethoven

### Biography
Ludwig van Beethoven was a classical composer who lived from December 17th, 1770 to March 26th, 1827. From a young age, he showed talent in music and was taught by his father until being taken under the wing of Christian Neefe. At the age of 21 he moved to Vienna, where he gained notoriety as a pianist, and where he remained to live for most of his life. In 1802, Beethoven began showing signs of deafness, which continued until 1812 when he completely lost his ability to hear. Despite this devasting blow that would stop any other composer, Beethoven continued to create musical pieces. Some of his most famous pieces, such as his first, third, and fifth symphonies were created during this time. Despite having gone totally deaf, he continued to write music until his eventual death after months of illness. Today, Beethoven is regarded as one of the best classical composers in all of history (Buddin & Knapp, 1999).

![Beethoven2](https://github.com/user-attachments/assets/c1471503-db57-460a-9e22-d090414b962a)

https://www.britannica.com/biography/Ludwig-van-Beethoven, Image of Ludwig van Beethoven

### Beethoven's Music and Math
One may wonder, "If Beethoven went deaf, how was he able to continue creating musical pieces that sounded good?" The answer to that lies in the mathematics of music. As previously discussed, when playing different notes together at the same time, harmonies are able to occur. When creating these harmonies, there are 2 main types of sounds to be heard: **Consonance** is when the sounds are pleasant, and **Dissonance** is when they do not (LaBracio, 2016). Beethoven was a master of weaving consonance and dissonance together to create emotion in his pieces. He accomplished this by stacking notes into harmonic triads, for example, D, F sharp, and A, which are the first, third, and fifth notes respectively in their harmonic scale. These numbers actually follow a basic geometric series (LaBracio, 2016).

Another example of the math behind Beethoven's music can be seen when examining measures 143 to 176 of the second movement of his 9th Symphony. Within these measures can be found a sequence of 19 chords whose topology is quite interesting. **Topology**, the study of geometric properties and spatial relations unaffected by the continuous change of shape or size of figures, can also be applied to music as seen in the image below. What is fascinating about the graph below, where each chord is a vertex and the functions L and R act as the edges, is that the neighbors of a chord are exactly the 3 other chords that are maximally close to it, or that the neighboring chords overlap the original in 2 pitch classes (Fiore, n.d.). An example of this is the neighbors of D being b, f#, and d. Numerically this would be D = [2,6,9], b = [6,2,11], f# = [1,9,6], and d = [9,5,2] (Fiore, n.d.).

![9thSymphGraph](https://github.com/user-attachments/assets/c89254fd-e100-4889-998c-4194d27a0c25)

https://www-personal.umd.umich.edu/~tmfiore/1/musictotal.pdf, Graph showing how the 19 chords (plus 5 additional) from Beethoven's 9th Symphony progress. Each vertex is a chord, and edges are denoted by the functions, L and R, applied to get to next chord

## Fibonacci Sequence and Music
### Basics of the Fibonacci Sequence
The **Fibonacci Sequence** is the mathematical sequence of numbers [1,1,2,3,5,8,13,21,etc.] where each number after the second is the sum of the two previous numbers (F<sub>n</sub> = F<sub>n-1</sub> + F<sub>n-2</sub>). This sequence of numbers was found by the Italian mathematician Fibonacci and was popularized in his famous work _Liber Abaci_. The initial problem that Fibonacci posed to his readers when using this sequence was to find out how many pairs of rabbits one would have if every month a pair produced a new pair and that new pairs could begin producing after 2 months (Encyclopaedia Britannica, 2024). The sequence is also found often occurring in nature, and so it is not a big leap to assume that one could find the sequence being expressed in music as well.

![Fibonacci squares](https://github.com/user-attachments/assets/dbf58f77-6c4c-48f3-9ad2-57b280f69ad3)

https://en.wikipedia.org/wiki/Fibonacci_sequence, Image demonstrating the Fibonacci Sequence using unit squares of equal size

### Relations to Music
When it comes to the general relations between the Fibonacci Sequence and music, the easiest place to begin looking is in the foundations of **octaves**, a series of eight notes occupying the interval between (and including) two notes. When looking at the **1**st note in a scale, a combination of notes **1** and **2** steps from the root tone then create the **3**rd and **5**th notes, which are the basic foundations of all chords. Furthermore, a scale is composed of **8** notes and there are **13** notes in the span of any note through its octave (Meisner, 2012).

Another place in which the Fibonacci Sequence can be seen in music is within the keys of a piano. The number of keys involved when going up one octave of a note, C (lower octave) to C (higher octave), for example, is 13.  Of these 13 keys, 8 are white, and 5 are black. These keys are then further split into groups of 2 and 3 (Meisner, 2012). Another interesting property of how piano keys relate to the Fibonacci Sequence is how there are 8 notes in the octave scale and 13 notes in the chromatic scale. As can be seen in the image below, the Fibonacci numbers fall on the same keys for both types of scale (Meisner, 2012).

![PianoFib](https://github.com/user-attachments/assets/d292bd0b-6931-483d-8cbc-079c8f545afc)

https://www.goldennumber.net/music/, Image showing how the Fibonacci numbers (in red) fall on the same keys when looking at both the octave and chromatic scales

One final, more specific example of the Fibonacci Sequence being present in music can be found in Chopin's Prelude op.8 in C major. The piece itself is 34 measures long with the climax of the piece occurring at bar 21. The first major chromatic event of the piece begins in bar 13, and the opening statement of the piece lasts 8 bars (Bruce, n.d.). From this, we can see the Fibonacci numbers [8,13,21,34] exist within just this one piece. Later on in the 1900's, many different composers began to write pieces centered around the use of the Fibonacci Sequence as well.

## Conclusion
From everything talked about here, it is quite obvious to see that music and mathematics are inextricably linked. From the foundations of how notes are composed, to how a famous composer like Beethoven was able to use math to make music while deaf, to how the Fibonacci Sequence is present in different aspects of music, it is clear that music has some roots in mathematics. For readers who are musicians, many of these facts may be new to you and may have intrigued you to learn more about these different mathematical concepts. For those who are mathematicians, perhaps these facts have encouraged you to learn how to play an instrument or maybe have left you wanting to know more about how these 2 subjects are interlinked. If you want to learn more about how music and mathematics play work together one thing you could try to do is look up some famous mathematicians who were also musicians in their spare time (Albert Einstein was quite well known for playing the violin). What you may come to find is that many of the most brilliant minds we think of today were also quite notably musically inclined as well.

## Sources
1) Bruce, D. (n.d.). Music, the Fibonacci Series and the Golden Mean. 8notes.com. Retrieved October 25, 2024, from https://www.8notes.com/school/lessons/all/music-fibonacci-series-and-the-golden-mean.asp#:~:text=Fibonacci%27s%20work%20really%20came%20to%20wider%20public%20knowledge,the%20work%20of%20composers%20like%20Debussy%20and%20Ravel
2) Buddin, J., & Knapp, R. (1999, July 26). Ludwig van Beethoven. Britannica.com. https://www.britannica.com/biography/Ludwig-van-Beethoven/additional-info#history
3) Encyclopaedia Britannica. (2024, October 24). Fibonacci Sequence. Britannica.com. https://www.britannica.com/science/Fibonacci-number
4) Fiore, T. (n.d.). Music and Mathematics. Umich.edu. Retrieved October 25, 2024, from https://www-personal.umd.umich.edu/~tmfiore/1/musictotal.pdf
5) LaBracio, L. (2016, March 24). The Math behind Beethoven’s Music. TEDEd. https://ed.ted.com/blog/2016/03/24/the-math-behind-beethovens-music-in-ted-ed-gifs
6) Meisner, G. (2012, May 4). Music and the Fibonacci Sequence and Phi. Goldennumber.net. https://www.goldennumber.net/music/
7) Stansfield, K. (2021, November 2). Maths in a minute: Maths and Music. Plus.maths.org. https://plus.maths.org/content/maths-minute-maths-and-music
8) Wildridge, J. (2019, May 4). Classical Music and Mathematics. Cmuse.org. https://www.cmuse.org/classical-music-and-mathematics/