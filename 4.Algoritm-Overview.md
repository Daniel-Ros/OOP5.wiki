As was written in the over view, this project has 4 aspects

# Server
Running on its own thread, the server( Client/ClientData) is responsible with dealing with all communication with the server, sending moves,
and parsing data

# GUI
responsible for drawing the data, also runs on its custom Thread so the drawing process wont affect the preformance of the app

# Game
 responsible for firing all the threads, handling communication between server and agents regarding the pokemons

# agents
each agents tun on its own thread, and its mission is to get the path to the closest pokemon, and reporting it to the server side