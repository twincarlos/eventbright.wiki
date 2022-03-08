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
|          name           |      varchar(50)     |       not null      |
|          venue          |      varchar(50)     |       not null      |
|         address         |      varchar(50)     |       not null      |
|          city           |      varchar(50)     |       not null      |
|          state          |      varchar(50)     |       not null      |
|         country         |      varchar(50)     |       not null      |
|         category        |      varchar(50)     |       not null      |
|          date           |         date         |       not null      |

## `Tickets`
|       column name       |       datatype       |       details       |
|       -----------       |       --------       |       -------       |
|           id            |        integer       |      not null, PK   |
|          name           |      varchar(50)     |       not null      |
|         eventId         |        integer       |       not null      |
|          price          |        decimal       |       not null      |
|         amount          |        integer       |       not null      |

## `Order Details`
|       column name       |       datatype       |       details       |
|       -----------       |       --------       |       -------       |
|           id            |        integer       |     not null, PK    |
|         orderId         |        integer       |       not null      |
|        ticketId         |        integer       |       not null      |
|         userId          |        integer       |       not null      |
|         amount          |        integer       |       not null      |

## `Orders`
|       column name       |       datatype       |       details       |
|       -----------       |       --------       |       -------       |
|           id            |        integer       |     not null, PK    |
|          empty          |         string       |       -------       |

## `All Orders`
|       column name       |       datatype       |       details       |
|       -----------       |       --------       |       -------       |
|           id            |        integer       |     not null, PK    |
|         orderId         |        integer       |       not null      |
|      orderDetailsId     |        integer       |       not null      |

## `Follows`
|       column name       |       datatype       |       details       |
|       -----------       |       --------       |       -------       |
|           id            |        integer       |     not null, PK    |
|       followerId        |        integer       |       not null      |
|       followedId        |        integer       |       not null      |