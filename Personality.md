# Personality
`Revised : 20 Oct 2018`

mars-sim uses two separate personality indices, the `Myers-Briggs Type Indicator` (MBTI) and the `Big Five` personalities (aka OCEAN).

Jung's typology theories postulated a sequence of four cognitive functions (thinking, feeling, sensation, and intuition), each having one of two polar orientations (extraversion or introversion), giving a total of eight dominant functions. 

(A). Four main functions of consciousness:
     - 2 perceiving functions: `Intuition (N)` vs. `Sensation (S)` 
     - 2 judging functions: `Feeling (F)` vs. `Thinking (T)` 

(B). Two main attitude types: `Extraversion (E)` vs. `Introversion (I)`
	
The MBTI is based on these eight hypothetical functions, although with some differences in expression from Jung's model.

(C). The last two types are `Judging (J)` vs. `Perceiving (P)`
 
While the Jungian model offers empirical evidence for the first 3 dichotomies, it is unclear whether the Briggs had evidence for the J-P preference.

As a whole, the 4 conjugate pairs above give rise to 16 outcomes.


The second index is OCEAN or the Big Five.

1. `Openness` is willingness to make a shift of standards in new situations and appreciation for a variety of experience.
1. `Conscientiousness` is planning ahead rather than being spontaneous.
1. `Extraversion` is willingness to communicate and socialize with people. being energetic with people.
1. `Agreeableness` is adaptiveness to other people and adopting goals in favor of others.
1. `Neuroticism` is the extent to which a person's emotion are sensitive to the individual's environment, if he's worrying or feeling vulnerable. It's a person's emotional sensitivity and sense of security to the situation.

The `PersonalityTraitManager` class manages a person's Big Five personalities while the Personality there is one personality trait manager for each person.
