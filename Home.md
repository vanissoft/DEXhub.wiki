DEX HUB

This project aims to be a portfolio management to be added to the Bitshares ecosystem.


# Design decisions
1. Python.
In finance applications there is need of confidence in the code not being doing bad things. Python offers readable code which allows the user to understand what is going behind the screen.
2. HTML client. For user interface allowing a mix between charts and plain data web technologies are best suitables.
3. Sanic. Is a fast and easy web server to code with.
4. Redis. Fast to use DB without needs of administration tasks.
5. Websockets. A must in reactive designs.
6. Brython. Javascript functionality with Python syntax.
6. Modularisation. The Brython module linked in each HTML ask data to the server and is responsible to paint to the screen.

