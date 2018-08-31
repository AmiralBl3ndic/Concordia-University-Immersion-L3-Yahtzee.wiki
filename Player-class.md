# Constructors

### There are two constructors to the Player class

#### Default constructor
The default constructor generates a name based upon the number of players, here is an example:
```Java
Player player1 = new Player();
Player player2 = new Player();

player1.getName();  // Should return "Player 1"
player2.getName();  // Should return "Player 2"
```

#### Name constructor
The second constructor is the name constructor, it creates a user with the name passed as a parameter, here is an example:
```Java
Player player1 = new Player("John Doe");
player1.getName();  // Should return "John Doe"
```

<br /><br />
Both constructors handle already existing names by checking the list of all players before actually creating the instance. If a player with the same name (specified or generated) is found, a random name will be generated.
<br /><br />


# Getters

The Player class also comes with getters for its properties:

- `getName()` returns the name of the instance.
- `getTotalScore()` returns the total score of the instance.
- `getNumberOfPlayers()` returns the number of players. 