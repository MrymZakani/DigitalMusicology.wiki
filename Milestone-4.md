# Results and Analysis


# Native language and performance

![](https://github.com/MrymZakani/DigitalMusicology/blob/master/images/timeline.jpg)

The zig-zag graph of each experiment throughout the 10 minutes of the car racing game indicates that there is no learning involved during the game. This means that number of accidents do not decrease as time passes by because the user has learned how to maneuver better. The graph indicates that no such learning takes place. It might also indicate that the user’s experience during the game is not predictable since competitive cars have their own way of maneuvering in the race and the user has no idea how. 
Blue line corresponds to average of all users' performance in each of above charts.

![](https://github.com/MrymZakani/DigitalMusicology/blob/master/images/lyrics-comparision.jpg)

The left chart demonstrates the proportion of accidents whereas the right chart shows number of accidents.
Based on left chart within the lyrical song of the mother tongue, the French users seem to have performed the best (had less accidents) compared to the other two languages. It is also below the average of all languages combined. In case of familiar songs Spanish users perform the worst in case of numbers(right chart). However, in foreign language lyrics, the tables turn and the French users have the highest proportion of accidents while the Spanish users the lowest. When no lyrics are played. Spanish has a slightly higher proportion of accidents over French and Persian, who perform the same. 
Based on this chart we could conclude that **our hypothesis about having more accidents(performing worse) during listening to familiar music will be rejected** As French users does not obey this rule and they have more accidents when they listen to foreign music.There is no trend order between these three types of musics among these three languages but in both Persian and Spanish users tend to have more accidents when they listen to familiar(mother tongue) music. In all cases users perform better during listening to no lyrics musics than familiar.


![](https://github.com/MrymZakani/DigitalMusicology/blob/master/images/Screen%20Shot%201397-02-27%20at%2001.24.45.png)

![](https://github.com/MrymZakani/DigitalMusicology/blob/master/images/Screen%20Shot%201397-02-27%20at%2002.14.24.png)
When comparing how users perform between the three musical pieces, it shows that French users are the only users whose proportion of accidents is highest with the foreign lyrical song as opposed to the other users whose highest accidents are when they listen to the song with their mother tongue. However, when combining all users together, it shows that accidents are higher when the song with lyrics of the mother tongue is performed.  It also shows that there is no difference between foreign language song and the song without any lyrics. It would imply that users get distracted by the lyrics of their mother tongue. They try to listen to what the singer is saying, which affects their performance. 
This could relate to Patel’s theory of language processing, where specific syntax is applied in the cognitive system. This additional application of syntax to the mother tongue increases the chance of distraction and hence affects the performance negatively. Foreign language seems not to affect the application of syntax as the language is not understood and hence no such language process is applied, hence the outcome is similar to the one as if there were no lyrics performed. 

![](https://github.com/MrymZakani/DigitalMusicology/blob/master/images/lyrics-comparision-box.jpg)

In the boxplot it is observable that the greatest proportion of accidents is significantly higher than the upper 25% limit of the boxplot indicating that the variation of proportion of accidents in the mother tongue between Persian users is quite high, while with the other users the highest values are not that far away from the main box. 
It is interesting to observe how the foreign lyrical song had a different effect on French users than it did on the other users. Russian, being the foreign song, caused the French users the same proportions of accidents as the other users when they listen to the song with lyrics of their mother tongue. It would be worth to get more information on the similarities of Russian with Spanish and Persian, and the dissimilarities of syntax and other properties of Russian and French. Even the lowest value of the Russian song is higher than basically any lowest point of all other experiments and musical pieces of other users. It seems like the Russian song had a significant distraction to the French users. 
For Spanish users, the Russian song seems to cause a very concentrated proportion of accidents as shown in the boxplot – meaning that higher 50% of the values are essentially the same proportion of accidents, while the lower 50% have a higher interval and the number of accidents are more distributed. 
Overall, as mentioned before, the song with the lyrics of the mother tongue caused a higher proportion of accidents compared to the other variables, but it has also a taller boxplot, so the distribution is quite high and not concentrated. This could potentially imply that users either zoom into the lyrics, causing them to be distracted in addition to the background song, or they might have musical experience already and hence the processing of the music and lyrics might affect them as much. 

# Songs Valence
One of the aspects demanded of the participants was to rate on a scale from one to seven, how pleasant they have found the songs played through the game. The song without lyrics have an average score of 4.7(sd.1.53)-mostly pleasant, the song in a different language of the native tongue has an average score of 3.7(sd.1.66)-mostly dis pleasant, and the songs in the native tongue, this is, in French, Spanish and Persian have an average score of 4.1, 4.2, 4.4 respectively-mostly pleasant.

One of the interests in this research was to notice whether the task performance was related with the valence of the song. This is if given a pleasant song, the participant was more prone to distract, and therefore to have more accidents. The following image shows the situation for the seven possible scores of the valence of the songs.
![](https://github.com/MrymZakani/DigitalMusicology/blob/master/images/Valence_Accidents_byLanguage-001.jpg)

From there, one can notice that there is not a direct linear relationship between those variables. Nonetheless, for the native Spanish and Persian speakers, one can notice that in the extreme values of the valence of the song, there seems to be a relationship with the proportion of accidents. This means, that for those two types of participants if they strongly dislike the song is more probable that they have a lower proportion of accidents than if they strongly like the song. 

Additionally, it was found that if the song was one in the native tongue, the Pearson correlation between the valence of the song and the task performance is 0.40. This linear weak relation suggests that as a song from the native tongue is more pleasurable, there are made more accidents. 

# Personalities

Another measured aspect was the score in the 5 BIG traits of personality: openness, conscientiousness, agreeableness, extraversion, and neuroticism. The average in openness was 53.26(sd.23.75)-balanced between traditional and liberals, in conscientiousness was 63.03 (sd.23.27)-mostly organized,  in extraversion was 63.87 (sd.21.35)-mostly extroverts, in agreeableness was 56.87(sd.19.66)-mostly competitive and in neuroticism was 61.8 (sd.20.56)-mostly easily stressed and emotional.

The correlation between the total number of accidents and the score in openness is 0.35. This linear weak relation suggests that as a person is more liberal, there are more accidents in the game. Traditional would imply that users follow certain rules to get to the goal, while liberal users are more willing to experiment. In the case of this experiment, traditional users might follow a certain pattern within the car racing game to avoid accidents and perform better in laps, while liberal users might be more risk-taking and hence make more accidents. 

The correlation between the total number of accidents and the score in conscientiousness is 0.51. This linear moderate relation suggests that as a person is more organized, there are more accidents in the game. 

As those two variables have a correlation with the number of accidents a linear regression model was proposed. The model just with the intercept has as Residuals Sum of Squares 411.99, meanwhile, the model that includes openness and conscientiousness has a Residuals Sum of Squares of  251.94, reducing significantly the variance explained by the error (p value= 0.0013). By its part openness and conscientiousness are both significant (p value= 0.023, p value= 0.002, respectively). From its estimate parameters, it can be concluded with 95% level of confidence that for an increment of 10 units in the score of conscientiousness, the number of accidents increments in  0.83. Additionally, it can be concluded that for an increment of 10 units in the score of openness, the number of accidents increments in  0.57.

Another perspective results from the fact that each personality trait goes on a scale from 0 to 100, and that the categorizations are made having into account if the score is higher or lower than 50. With this definition, the thirty participants are divided into 22 extroverts and 8 introverts, 18 liberal and 12 traditional,  19 impulsive and 11 organized, 20 competitive and 10 team workers, 25 easily stressed and emotional and 5 relaxed. The following figures show the effect of personality treats in the music impact on the proportion of accidents.

![Agreeableness](https://github.com/MrymZakani/DigitalMusicology/blob/master/images/interaction%20effects/Style_Accidents_Agreeableness.jpg)

![Conscientiousness](https://github.com/MrymZakani/DigitalMusicology/blob/master/images/interaction%20effects/Style_Accidents_Conscientiousness.jpg)

![Extraversion](https://github.com/MrymZakani/DigitalMusicology/blob/master/images/interaction%20effects/Style_Accidents_Extraversion.jpg)

![Neuroticism](https://github.com/MrymZakani/DigitalMusicology/blob/master/images/interaction%20effects/Style_Accidents_Neuroticism.jpg)

![Openness](https://github.com/MrymZakani/DigitalMusicology/blob/master/images/interaction%20effects/Style_Accidents_Openness.jpg)

Competitive personalities mostly performed better than personalities that are more team players when the song with their mother tongue was played, but performed slightly worse when foreign lyrics were played, and there was no difference between the two personalities when the song with no lyrics was played. 

Extroverts consistently perform better than introverts on all musical performances. However, the difference is negligible when no lyrics are played, while the difference is higher when the foreign lyrical song is played. It would coincide with Eysenck's Theory of Personality and the Role of Background Music in Cognitive Task Performance since he claimed that adding external stimuli to extroverts would improve their performance while introverts do not require such stimuli – introverts’ performance would decline when external stimuli are introduced. In the case of no lyrics, the stimulus is small compared to the other songs, so the difference between extroverts and introverts is the smallest. However, when you introduce additional stimuli like lyrics, the difference in performance between the two increases. With foreign lyrical songs showing the biggest difference in performance, it could be supposed that introverts have a hard time processing non-familiar lyrics and hence perform much worse than the extroverts who thrive on external stimuli. 

Users who are more emotional perform worse than those who are more relaxed. Users who are emotional also have a low confidence interval, meaning that more consistent with their performance relative to the relaxed users who have a higher interval. The biggest difference is when the song with no lyrics is played. This is when the relaxed users have the lowest number of accidents. It could be related to Eysenck’s theory that background stimuli without lyrics could enhance performance of those who are usually relaxed, while users who are emotional consistently perform at the same level no matter what song is played. It would mean that the song would evoke certain emotions in the user which affects its performance. 


# Musical sophistication
Users were asked to fill questionnaire about music sophistication. The questions were based on Goldsmiths Musical Sophistication index. 

## Musical Training

Low Musical Training     20


High Musical Training    10

![](https://github.com/MrymZakani/DigitalMusicology/blob/master/images/Screen%20Shot%201397-02-27%20at%2001.46.47.png)

Users with higher musical training have performed slightly better in familiar lyrical songs and better when there were no lyrics to the song. However, users with low musical training have performed better in the foreign lyrical song. The lower performance could be associated with Patel’s article on “Language, music, syntax and the brain”, which involves processing of music and language. For users with higher musical training, the background music might have little effect of how the brain processes it as the cognitive system has already been exposed to such melodic genres, however, when the foreign language was introduced, the cognitive system might put more processing power of the foreign lyrics since it is unexpected. This unexpected event has a higher impact on the cognitive system and hence affects performance. For users with low musical training, the expectation of hearing a specific pattern within a musical piece is smaller, so processing remains constant no matter what lyrics. 


# Musical sophistication
Users were asked to fill questionnaire about music sophistication. The questions were based on Goldsmiths Musical Sophistication index. 

## Musical Training

20 users had Low Musical Training and 10 users had High Musical Training.

![](https://github.com/MrymZakani/DigitalMusicology/blob/master/images/Screen%20Shot%201397-02-27%20at%2001.46.47.png)

Users with higher musical training have performed slightly better in familiar lyrical songs and better when there were no lyrics to the song. However, users with low musical training have performed better in the foreign lyrical song. The lower performance could be associated with Patel’s article on “Language, music, syntax and the brain”, which involves processing of music and language. For users with higher musical training, the background music might have little effect of how the brain processes it as the cognitive system has already been exposed to such melodic genres, however, when the foreign language was introduced, the cognitive system might put more processing power of the foreign lyrics since it is unexpected. This unexpected event has a higher impact on the cognitive system and hence affects performance. For users with low musical training, the expectation of hearing a specific pattern within a musical piece is smaller, so processing remains constant no matter what lyrics. 

## General Musical Sophistication

22 users had low general musical sophistication and only 8 users could pass average of sophistication.
![](https://github.com/MrymZakani/DigitalMusicology/blob/master/images/Screen%20Shot%201397-02-27%20at%2001.46.57.png)

Users with high musical sophistication, meaning that they can sing songs from memory, or have been complemented for their musical talents, generally have a lower number of accidents than those with low musical sophistication. However, the confidence interval of those with high musical sophistication is larger than the one of low musical sophistication, which means their performance is less homogeneous than the users with low musical sophistication. This can lead back to the way the users process the musical piece. People with high musical sophistication might have a stronger opinion about the songs they are hearing than those with low sophistication. The stronger the opinion, the higher variance in processing is involved of the melody as well as lyrics. Some users have replied that they did not enjoy the songs performed, so it might affect their performance. 

## Perceptual Abilities

18 users had low perceptual abilities and 12 users were higher than average.
![](https://github.com/MrymZakani/DigitalMusicology/blob/master/images/Screen%20Shot%201397-02-27%20at%2001.46.38.png)

Users with a higher music perceptual abilities, meaning those who are able to judge if someone is a good singer or not, or spot mistakes in a musical piece, perform better when the song has lyrics of their mother tongue or no lyrics at all, compared to those with low musical abilities – though the difference is small. The performance reverses when foreign lyrical song is played also with a small difference. The foreign lyrical song might again throw off the users with higher musical abilities due to the unexpected as explained above.

## Singing Abilities

13 users had high singing abilities though 17 users had low abilities.
![](https://github.com/MrymZakani/DigitalMusicology/blob/master/images/Screen%20Shot%201397-02-27%20at%2001.46.09.png)

Users with high singing abilities, meaning those who sing the pitch given without any problems, performed better than those who have lower singing abilities in the songs with no lyrics and the one with lyrics of their mother tongue. Given that they have the “ear” for music, it would make sense that their cognitive system processes songs with no lyrics and familiar lyrics better than those with low singing abilities. In the case of foreign lyrics, the one with higher abilities has a slight higher number of accidents than the one with low abilities. It would go back to the cognitive system trying to process the foreign language, which can affect performance. 

## Emotions
Exactly half of users have high emotions and other half have low emotions.
![](https://github.com/MrymZakani/DigitalMusicology/blob/master/images/Screen%20Shot%201397-02-27%20at%2001.47.06.png)

There is no obvious difference between users with high and low emotions in case of performance. 

## Active Engagement
17 users have low active engagement and 13 users have high.
![](https://github.com/MrymZakani/DigitalMusicology/blob/master/images/Screen%20Shot%201397-02-27%20at%2001.47.14.png)

The results for users with high or low active engagement are identical in all three types of music.

# Literature

The experiment refers to Eysenck’s Theory of Personality which refers as improving performance of certain personalities by providing external stimuli. In this case, the stimuli is background music during a video game, a car race, where the user needs to compete for the best lap time. This experiment, however, focuses on the lyrical aspect of background music. The effects of familiar to non-familiar lyrics are factors that need to be examined on the performance of the user in the car race game. Erin Hannon’s approach to perceiving speech rhythm in music according to the language or origin was the inspiration to quantify if language of origin would affect performance versus a language that is not understood by the user. In addition, having no lyrics in a musical piece might also contribute differently to the performance than having lyrics at all. Moreover, Aniruddh Patel describes how there is an overlap in processing of syntactic relations in language and music. Therefore, this experiment is meant to examine how language, when sung within a specific musical piece, is acting a stimulus to enhance of hinder user’s performance, one of the language they are familiar with, a foreign language, and no lyrics at all.

    “Language, music, syntax and the brain” by Aniruddh D Patel
    “Perceiving speech rhythm in music: Listeners classify instrumental songs according to language of origin” by Erin E. Hannon
    “Eysenck's Theory of Personality and the Role of Background Music in Cognitive Task Performance: A Mini-Review of Conflicting Findings and a New Perspective” by Mats B. Küssner