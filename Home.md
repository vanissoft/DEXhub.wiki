DEX HUB

This project aims to be a portfolio management to be added to the Bitshares ecosystem.

## Starting
Download project and its dependencies and:
1. Start main.py
2. When Sanic is started start dexhub_worker.py
3. Go to url http://127.0.0.1:8808/main.html

At this moment only "Limit Orders" function is enabled, the others modules stay here for borrowing widgets.

## Design decisions
1. Python.
In finance applications there is need of confidence in the code not being doing bad things. Python offers readable code which allows the user to understand what is going behind the screen.
2. HTML client. For user interface allowing a mix between charts and plain data web technologies are best suitables.
3. Sanic. Is a fast and easy web server to code with.
4. Redis. Fast to use DB without needs of administration tasks.
5. Websockets. A must in reactive designs.
6. Brython. Javascript functionality with Python syntax.
6. Modularisation. The Brython module linked in each HTML ask data to the server and is responsible to paint to the screen.

## Documentation progress
[[Template system]]


