# Models

Have students to discuss the data this game needs.

1. What data is required?
2. How data should be grouped or separated? (Tables, Schemas)
3. What do we need to calculate?
4. What do we need to validate?
5. What are the constraints for each data field?

## Live Version

This is the implementation of the live version. But there are many possible ways!!!

### `CustomUser`

CustomUser -|-< Games

-   Uses the default Django Auth table
-   Customized to use email as login field

```py
email = models.EmailField(unique=True, ...)
REQUIRED_FIELDS = ["username"]
USERNAME_FIELD = "email"
```

### `Word`

Word -|-< Games
Game -|- Word
| column name    |   data type   | details                |
|:---------------|:-------------:|:-----------------------|
| `id`           |  PrimaryKey   |                        |
| `word`         |   CharField   | unique, max_length = 5 |
| `published_at` | DateTimeField |                        |

### `Game`

Game -|- CustomUser (player)
Game -|- Word
| column name  |      data type       | details                                                        |
|:-------------|:--------------------:|:---------------------------------------------------------------|
| `id`         |      PrimaryKey      |                                                                |
| `player`     |      ForeignKey      |                                                                |
| `word`       |      ForeignKey      |                                                                |
| `attempts`   |      CharField       | each word joined by `,`                                        |
| `tries`      | PositiveIntegerField | min = 0, max = 6                                               |
| `won`        |     BooleanField     | won = `True`, lose = `False`, in-progress or unfinied = `None` |
| `created_at` |    DateTimeField     |                                                                |
| `updated_at` |    DateTimeField     |                                                                |

## Alternative

### `Attempts`

Break out attempts into a separate table: 

CustomUser -|-< Game -|-< Attempts

### `Stats`

Instead of calculating stats using `Game`, separate into a table: 

User -|- Stats

| column name      |      data type       | details                                                     |
|:-----------------|:--------------------:|:------------------------------------------------------------|
| `player`         |    OneToOneField     |                                                             |
| `distribution`   |      CharField       | eg. `"000000"` and increase each character when game is won |
| `played`         | PositiveIntegerField |                                                             |
| `current_streak` | PositiveIntegerField |                                                             |
| `max_streak`     | PositiveIntegerField |                                                             |

