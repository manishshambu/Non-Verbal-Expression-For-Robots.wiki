# Nonverbal Expression for Robots
_Anuj Pasricha, Manish Shambu_

## Abstract:
We intend to build a system to generate body language (specifically beat gestures [1], for programmatic ease) for robots. We want to test the role of body language for robots in conveying emphasis, emotion, and personality in solo robot performances (accompanied by human speech). Specifically, our contributions are twofold: building a system that generates gestures based on the prosody and emotional features of accompanying speech; and, evaluating the effectiveness of robot body language (this subjective evaluation being our most significant contribution).

## Major Deliverables:
-- A system for generating beat gestures based on given text
-- A system for mapping human DoF to Kinova MOVO DoF
-- A (primarily subjective) evaluation for characterizing the ‘human-ness’ of generated gestures

## Technical Components:
Motion Capture System -- We will record 5 pairs of human beings having face-to-face conversations (while standing up) about generic (ideally neutral) topics (eg: course schedules, video games). The subjects will be asked to keep extraneous movement and other types of gestures (emblems, iconics, metaphorics, deictics) [1] to a minimum. While they are conversing, we will use a Kinect sensor (or a stereo camera setup if Kinect is not available) to record the entirety of their body movements. We will then perform skeletal tracking on each of the 20 joints modeled by the Kinect. [2] Kinect’s API provides support for skeleton tracking. If we don’t have access to a Kinect, then we’ll use OpenCV for skeletal tracking. [Create skeletal tracker -- Anuj; Design dialog -- Manish]
Speech Feature Extraction System -- This module extracts prosody and emotion features from raw audio waveform. Pitch and intensity features characterize prosody. Emotion features consist of a vector of Emoji labels for a given sentence or phrase extracted from DeepMoji. Pitch and intensity can be extracted from the raw waveform itself. Emotion features require that the speech be transcripted into sentences first. It will be easier and more robust to transcribe speech manually than apply an off-the-shelf algorithm for speech transcription. This is obviously not a scalable approach but we require robust transcription for gesture modeling, which is really the main focus of this research. The output of this system is a single vector of pitch, intensity, and Emoji label features. [Emotion features -- Anuj; Prosody features -- Manish]
Speech-to-Gesture Modeling System -- This module takes as input the speech features from the Speech Feature Extraction System and corresponding human joint position data frames from the Motion Capture System and outputs a mapping from speech to gestures that can then be used by the Gesture Synthesis System to generate new gestures. Hidden Markov Models (HMMs) can be used to create such a model. However, this approach may limit generated gestures to the existing library of gestures from the data collection phase. To overcome this, an unsupervised learning approach (such as a restricted Boltzmann machine (RBM) can be used. [HMM approach -- Manish; RBM -- Anuj]
Gesture Synthesis System -- This module take as input an English sentence and the model outputted by the Speech-to-Gesture Modeling System and outputs corresponding joint position data frames for the robot or animated character. (path planning?) Since we must generate gestures to accompany speech, we cannot wait until the end of a sentence to generate gestures. It makes sense to use a Markov Decision Process (MDP) in this case. [Anuj]

Look at [3] for a system diagram.

## Evaluation:
Hypothesis -- Animated robot gestures are just as ‘convincing/natural’ as human gestures. Real robot gestures might seem less natural due to a combination of the unhuman appearance of the robot and the non-fluidity of movements caused by joint speed/torque limitations (noise associated with joint movement might also add to the unnaturalness of robot gestures).

We will record two kinds of videos:
Humanoid robot portraying beat gestures for a given sentence in Gazebo
Kinova MOVO portraying beat gestures for a given sentence in reality
We will use sentences from the skeletal tracking training set AND we will generate new, unseen sentences for the robots to perform with. Robots will only display physical movements -- accompanying speech will be a playback of recorded human speech.

The recorded videos will span 5 conditions:
Robot stays still. Only human speech plays.
Robot generates random gestures. Human speech plays in background.
Robot generates gestures based on prosody. Human speech plays in background. 
Robot generates gestures based on emotional content of speech. Human speech plays in background. 
Robot generates gestures based on prosody AND emotional content of speech. Human speech plays in background. 

MTurkers (Mechanical Turk workers) will provide a subjective evaluation of the videos. This evaluation will consist of 7-point Likert scale questions and space for related comments after each question. (Maybe add prompts for further subjective evaluation and a space for extra comments?) The Likert scale questions will center around the human-like nature of robot’s physical performance and how well the gestures go with the speech. Questions concerning synchronization of speech and gestures could also be worth asking. The main bulk of questions will revolve around themes of appropriate emphasis of speech via gestures, nonverbal conveyance of emotions, and perceived personality of the robot.

All videos will contain a frontal view (perhaps slightly angled to make it seem more natural?) of the robot. The robot will be placed in front of a lightly textured background to add some natural-ness to the surroundings.

The study will follow a between-subjects design to avoid ‘comparison effects.’ Each MTurker will be randomly assigned to one of the ten aforementioned conditions (humanoid/Kinova still/random/prosody/emotion/prosody+emotion). This should allow for an unbiased assessment for each given condition. Ideally, multiple MTurkers will provide evaluation for a given condition. This will allow for a better average view of the condition being evaluated.

[Designing subjective evaluation questions, generating gestures on Kinova MOVO (Gazebo+real) -- Anuj; Setting up the MTurk study, generating humanoid animations in Gazebo -- Manish]

### Schedule:
Week of 2/26:
Related work research, knowledge acquisition - gesture generation from speech, RBMs, HMMs, MDPs
Get up to speed on ROS
Week of 3/5:
Work on and complete Speech Feature Extraction System
Set up the skeletal tracking pipeline (no coding yet, only high-level diagramming) and recruit people for data collection. (Need IRB approval?)
Week of 3/12:
Design dialog for motion capture data collection, finalize data collection protocol
Finish coding skeletal tracking pipeline
Collect dataset from at least 1 pair of conversing humans
Week of 3/19:
Complete skeletal tracking dataset collection
Explore approaches for Speech-to-Gesture Modeling System
Finalize approach for speech-to-gesture and write pseudocode for implementation
Familiarize self with Kinova MOVO’s hardware/software
Week of 3/26:
Implement speech-to-gesture
Create human-like model in Gazebo (or use existing humanoid robot model) to make human-robot DoF mapping easier
Implement Gesture Synthesis System
Generate animation sequences in Gazebo for humanoid for given input sentences (sentences from recorded dataset + new sentences)
Week of 4/2:
Generate animation sequences for Kinova MOVO in Gazebo (figure out DoF mapping from human to Kinova)
Deploy generated animation sequences on real robot (collision detection?)
Week of 4/9:
Record Kinova MOVO showing body language for various sentences
Create repository of Kinova MOVO body language videos and humanoid animation sequences (from Gazebo)
Create Likert questions
Deploy questions+performance videos on Mechanical Turk (MTurk)
Week of 4/16:
Catch-up week
Do an unofficial in-person study to get preliminary results?
Week of 4/23:
Analyze MTurk results
Write paper (related work, components, evaluation protocol, abstract, conclusion)
Week of 4/30:
Add figures/diagrams/visuals to report
Work on results and discussion section for report
Prepare presentation
Week of 5/7:
Proofread final report, edit for formatting and cohesion
Present research

## Concerns/Risks/Challenges:
We have never designed evaluation protocols. We are not sure if there is a specific way to design Likert scale questions or even data collection protocols to get the most unbiased ‘performance.’
We are concerned about the reliability of results from MTurk. (What prevents MTurkers from picking random answers in order to minimize time spent and maximize income?)
Mapping human DoF to Kinova DoF will be a challenge. We predict we’ll have to do the mapping manually (we haven’t had the chance to explore automatic methods yet).
We are not sure if there is a way to quantitatively compare recorded data and generated gestures to get a measure of ‘similarity.’ (Is this even necessary?)

## Example Demo:
A final demo will consist of the Kinova MOVO performing a monologue or a series of sentences. Speech will be a human recording. All gestures will be generated on-the-fly by the robot based on accompanying words.



[1] http://www.tc.columbia.edu/faculty/so2269/faculty-profile/files/SynchronizedGesture_IROS_2010.pdf 
[2]

(https://www.researchgate.net/publication/285574233_Automated_extraction_and_validation_of_children's_gait_parameters_with_the_Kinect)

[3]
![](https://github.com/manishshambu/Non-Verbal-Expression-For-Robots/blob/master/HRIProcess.png)



