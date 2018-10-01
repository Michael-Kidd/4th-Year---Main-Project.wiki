The first condition that seemed to be an important aspect of the project was to allow for Multiplayer gaming.
Multiple users is essential to idea of the game and a racing game with just one person would not be a lot of fun and probably would not help with our results as a college project.

So the first thing to do was to find out how we could implement this. One option I had thought of was to try and use firebase as a backend for the project that would allow for a player to change values on a firebase database that each other could retrieve and translate, then in turn each other player could do the same. This seemed heavy handed, probably would cause a lot of issues with latency and consume more data and resources than needed.

So I moved on from this idea and decided to see if unity had any features or APIs that could be used to achieve the same thing. Luckily enough they do and I used a Grouping of Tutorial videos on YouTube to create a small project that could create a Client Server setup for a simple multiplayer game. That Project can be found in this Project.

The feature i called UNET, this allows for a host server to send the information needed for multiplayer gaming to each client. it also allows each client to send commands to the server, for example "My character is moving left", the sever then knows the character is moving left and informs the clients. This is useful to keep the movement of each character as accurate as possible.
