---
layout: default
title: Lindsey McBride
---

BACKGROUND  \
	The Boeing 737 MAX is a case study frequently referenced when discussing the ethics of engineering, especially the breakdown thereof. This aircraft was announced in response to Airbus—a major competitor of Boeing—announcing the A320 NEO. This was a more fuel-efficient version of the already popular A320. Boeing tried to do the same with the 737 MAX by replacing the existing engines with larger, more efficient ones. The benefit of this decision is that by keeping the airframe essentially the same, Boeing would avoid expensive certification procedures—by avoiding certifying the aircraft as a completely new aircraft—and expensive training—because simple modifications wouldn’t require simulator training for pilots already trained on the 737. However, the modifications would prove to be anything but simple. 
	Using larger engines caused the aerodynamics of the aircraft to change, possibly resulting in a nose-up stall. In order to combat this problem, Boeing implemented the MCAS software. This software would detect a high angle of attack, which leads to stall, and forcibly correct the aircraft by deflecting the horizontal stabilizer and pushing the nose of the aircraft down. This software was not disclosed to the FAA or to pilots. 
	There were numerous problems with this software. First, it only relied on one angle of attack sensor, which reduced redundancy in the system. At first, this system was only applied to regular flight. However, it would later be expanded to include the low-speed flight of takeoff, where mistakes are most dangerous. Additionally, the control authority of the system was increased, allowing stronger deflection of the horizontal stabilizer. 
	These problems paired with the lack of pilot awareness would spell disaster. Lion Air Flight 610 was the first to pay. An erroneous angle of attack sensor would cause MCAS to activate during takeoff, repetitively pushing the nose down. The pilots fought for control but ultimately lost; the plane crashed and killed all 189 people onboard. 
	These issues were caused by multiple breakdowns in the chain of communication, from the engineers to the test pilots to the public. 

BREAKDOWNS IN THE CHAIN  \
	This disaster was caused by no single person or mistake; rather, it was caused by numerous small effects compounding into one major problem. 
	The first problem was the undue financial pressure set by Boeing executives. In an effort to compete with Airbus, the Boeing 737 MAX was announced. Additionally, Boeing had a large incentive to avoid simulator training. If the 737 MAX required intensive simulator training, Boeing would pay Southwest Airlines $1 million for each aircraft delivered. This decision played a role in the intense desire to avoid simulator training. Additionally, the financial pressure would end up emphasizing speed over safety, leading to key oversights. 
	The second breakdown was the use of software to address hardware issues. This is typically not advisable. Addressing hardware issues through software masks underlying problems, removes systems from real-world behaviors, and introduces additional levels of complexity that can be detrimental. 
	Next was the lack of redundancy in the sensors. The Boeing 737 MAX had two angle of attack sensors, but they were not used simultaneously; instead, they switched after each flight, meaning MCAS was only relying on one sensor at a time. This lack of redundancy spelled disaster if that single sensor failed. However, this alone was not the cause of disaster. This lack of redundancy could have been permissible if MCAS was not so strong. However, the lack of redundancy paired with the catastrophic nature of failure is what caused the issues. This signals a breakdown in communication where engineers did not understand the consequences of failure in their system. 
This brings me to my next point: the strength of MCAS. Both crashes caused by MCAS occurred during takeoff, which was not the original 	regime intended for MCAS. This, paired with the increased control authority granted to MCAS, would make the system hard to override, especially with the lack of pilot awareness and training. 
The lack of pilot and FAA awareness is the final issue I will address. Had pilots known about this system, and had a clear method of disabling it, these crashes could have been avoided. Instead, MCAS was deliberately concealed in order to avoid training. 
All these small mistakes—none of which were alone responsible or unethical—together compiled to cause the 737 MAX disasters. This demonstrates that mistakes in engineering ethics do not occur in a vacuum. This is why it is important to understand the failure modes of every system, and the consequences. Additionally, communication between each team working on a combined product must communicate. 

REFLECTION  \
	Because of the complex and compounding nature of this breakdown in engineering ethics, it can be difficult to assign responsibility. Everybody is responsible. Each engineer who didn’t communicate played a role in the failure. However, some are more responsible than others based on the knowledge they had. For example, the chief flight test pilot told the FAA that MCAS wasn’t a problem. It was updated to be stronger after this announcement, but he chose not to correct his statement. 
	One final thing I would like to address is how terrifying the failure mode of the 737 MAX is for a pilot. This isn’t just a loss of control; this is the aircraft doing everything it can to fight you to crash. Though the result may be the same, there is something that seems so much worse to me about actively fighting an aircraft that wants to kill you than just a loss of control. It is the ultimate betrayal of pilots executed by engineers. As someone who is becoming both—pilot and engineer—the knowledge of this disaster will haunt me for a while. 

{% comment %}
## About Me
![Profile Picture]({{ "assets/images/profile-pic.jpg" | relative_url }}){: class="profile-image"}

 
My name is {{ site.name }}, and I am a human being living on Earth. 

Take a look at <a href="{{ "/projects/" }}">my projects</a> and <a href="{{ "/cv/" | relative_url }}">CV</a>.

{% endcomment %}

