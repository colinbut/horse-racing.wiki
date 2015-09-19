Welcome to the horse-racing wiki!

# Horse Racing

This is a special version of the horse racing derby game (better known as Kentucky Derby) where you can find in several fun fairs.

![Kentucky Derby](http://www.funfairridehire.com/tuckers_funfair_rides/kentucky-derby-game.jpg)

### Game details

* The track length is 1 furlong
* There will be a maximum of 7 horses playing
* The track has 7 lanes in it (numbered from 1 to 7)
* Each horse has a name and it will be in one lane
* Each virtual player tosses a ball to a set of holes in order to move a horse
* Each hole has a number - the yards the horse will advance
* There are 11 holes for each lane (5, 5, 5, 5, 10, 10, 10, 20, 20, 40, 60)
* The winner will be the first horse to reach the goal (i.e. the first horse to go acrross 1 furlong)
* The race ends when the first horse reaches the goal. 
* The positions of the other horses will stand frozen even if more balls are thrown.

### Input

* The first line of the input contains the names of the horses ordered according to the lane they will be running in: 
```
   HORSE1, HORSE2, ... etc
```
* The rest of the lines of the input represents a ball throw. The format will be: 
```
   LANE_NUMBER YARDS.
```

### Output

The output will be the list of horses ordered by position in the race:
```
Position, Lane, Horse name
1, 2, HORSE2
2, 5, HORSE5
```