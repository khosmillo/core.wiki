*  Client authentication process  
    1. reach authentication server
    2. provide credentials and client type
    3. auth server sends back target server and port ID
    4. client connects to appropriate server and port

*  Use Google Maps API to superimpose user on a map
    1. world server tracks users
    2. on interaction, client moves users to interaction server
    3. interacting clients are seen by non-interacting clients and can join interaction
    4. client actively sends world server location
        1. break in sending will clear user after timeout
        2. new login attempt will clear user

*  interactions
    1. trade
    2. combat
    3. site inspection

*  site generation
    1. landmarks
        1. parks
        2. museums
        3. historical sites
        4. Points of interest
        5. transit stations
