## `Users`
|       column name       |       datatype       |       details       |
|       -----------       |       --------       |       -------       |
|           id            |       integer        |      not null, PK   |
|          email          |      varchar(50)     |   not null, unique  |
|         username        |      varchar(50)     |   not null, unique  |
|      hashedPassword     |      varchar(50)     |       not null      |
|       profileImage      |        varchar       |       not null      |

## `Events`
|       column name       |       datatype       |       details       |
|       -----------       |       --------       |       -------       |
|           id            |        integer       |      not null, PK   |
|         hostId          |        integer       |       not null      |
|          name           |      varchar(50)     |   not null, unique  |
|          venue          |      varchar(50)     |       not null      |
|         address         |      varchar(50)     |   not null, unique  |
|          city           |      varchar(50)     |       not null      |
|          state          |      varchar(50)     |       not null      |
|         country         |      varchar(50)     |       not null      |
|          price          |        decimal       |       not null      |
|         rating          |        decimal       |       not null      |
|         category        |      varchar(50)     |       not null      |
|           date          |         date         |       not null      |
|        cancelled        |        boolean       |       not null      |


## `Tickets`
|       column name       |       datatype       |       details       |
|       -----------       |       --------       |       -------       |
|           id            |        integer       |      not null, PK   |
|         eventId         |        integer       |       not null      |
|         userId          |        integer       |       not null      |
|         amount          |        integer       |       not null      |

## `Reviews`
|       column name       |       datatype       |       details       |
|       -----------       |       --------       |       -------       |
|           id            |        integer       |     not null, PK    |
|         eventId         |        integer       |       not null      |
|         userId          |        integer       |       not null      |
|         review          |        varchar       |       not null      |
|         rating          |        integer       |       not null      |

## `Follows`
|       column name       |       datatype       |       details       |
|       -----------       |       --------       |       -------       |
|           id            |        integer       |     not null, PK    |
|       followerId        |        integer       |       not null      |
|       followedId        |        integer       |       not null      |