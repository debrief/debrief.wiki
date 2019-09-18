I'm working on automating steps of the manual TMA process.

We have a genetic algorithm that's quite effective at optimising the identification of target legs, for when we know the subject is on steady course and speed.

Automatically spotting target legs has proven a challenge.  Analysts can do spot them quite quickly by eye, particularly when they're dragging a candidate TMA leg and viewing the stacked errors. They can quickly see when the bearings stop matching the leg of data, and see where to terminate (slice) that leg.

Changes in both ownship and subject course and speed contribute to the bearing rate, and so far I've always concentrated on determine ownship legs first, then determining periods of target steady state (or, conversely zigs) within periods of ownship steady track.

But, playing with the data this week, I've seen a strange phenomena.  The error graph (measured bearing vs calculated bearing to the candidate TMA solution) shows strong turning points at times when the subject is changing course (2 and 4 below) - but not when ownship is (1 and 3 below).

![Turning points](images/TurningPoints2.png)


The candidate solution has to be dragged around a little to get the exaggerated turning points - which may essentially require human intervention.

Here's what I _think_ is the reason.  When we turn, we carry on producing valid bearing lines to the contact - so the measured bearings continue to loosely match the calculated bearing.  But, when the target turns, the measured bearings no longer match the calculated ones.

Aah, I _think_ I've now spotted something else. As the track plot indicates, in this scenario ownship makes very slow turns, whereas the subject vessel takes much sharper turns.  Maybe that's why the subject zigs are more prominent.

Here's a recording of the dynamic behaviour of the error lines as the candidate solution is adjusted.  I can't immediately see how to optimise the exaggeration of the errors, it feels like trial and error:
https://www.youtube.com/watch?v=3KFGrQv32To&feature=youtu.be