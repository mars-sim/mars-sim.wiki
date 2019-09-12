# Personality
`Revised : 12 Sep 2019`

mars-sim uses two separate personality indices, the *Myers-Briggs Type Indicator* (MBTI) and the *Big Five* (aka OCEAN).

### MBTI 

MBTI was based upon Jung's typology theories, which postulated a sequence of 3 cognitive functions (thinking, feeling, sensation, and intuition), each having one of two polar orientations (such as extraversion vs. introversion), giving a total of 6 dominant functions. 

(A). Four main functions of consciousness:
- 2 perceiving functions: `Intuition (N)` vs. `Sensation (S)` 
- 2 judging functions: `Feeling (F)` vs. `Thinking (T)` 

(B). Two main attitude types: `Extraversion (E)` vs. `Introversion (I)`

While the Jungian model offers empirical evidence for the first 3 dichotomies, it is unclear whether the Briggs had evidence for the J-P preference.

(C). The last two types are `Judging (J)` vs. `Perceiving (P)`

As a whole, the 4 conjugate pairs thus have 8 hypothetical functions, giving rise to 16 outcomes for MBTI. 

### The Big Five

The second personality index is OCEAN or the *Big Five*.

| Trait | Description |
| ---   | --- |
| Openness | The willingness to make a shift of standards in new situations and appreciation for a variety of experience |
| Conscientiousness | Planning ahead rather than being spontaneous |
| Extraversion | The willingness to communicate and socialize with people. Being energetic with people|
| Agreeableness | The adaptiveness to other people. Adopt goals in favor of others |
| Neuroticism | The extent to which one's emotion are sensitive to his environment. The degree of worrying or feeling vulnerable. The emotional sensitivity and sense of security to the situation |

The `PersonalityTraitManager` class manages a person's Big Five personalities. Each person has a score on each trait.
