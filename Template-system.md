Web pages are served by Sanic which calls a naive templating system.

## Intro
`main.html` is the application page. Here are the insertion requests of head.html, navigation.html and scripts.html and the main layout.
It instructs to the browser to start Brython (Python for the browser) on body load. 
>     <!DOCTYPE html>
>     <html>
>     ${head.html}
>     <body onload="brython(1);">

## Usage
There is a Render class in render.py. The class is invoked from main.py when there is a request with a .html extension.
First call is for obtain the instance and the second for recover the result content.
Extract of main.py:
>     # pfil = './web/filename.html'
>     tmp = Render(pfil)
>     rtn = await tmp.parse()
>     return response_html(body=rtn, headers={"cache-control": "public,max-age=216000"})

## HTML rendering
The browser need all the data for a correct rendering of the whole aplication. This data must include stylesheets and scripts, module wide as there is one time call for these resources by the browser.
The main.html page must contain the markers for the insertion of css and js and navigation menu.
The main files are:
1. main.html
2. head.html
3. navigation.html
4. scripts.html

### main.html
Main layout, calls for the other content and Brython initialization.
## head.html
`<head>` section with fonts and stylesheets.

## navigation.html
Module calling using button links.
>     <aside class="navigation">
>         <nav>
>             <ul class="nav luna-nav">
>                 <li class="nav-category">
>                     Main
>                 </li>
>                 <li class="active">
>                     <a role="button" id="link_dashboard">Dashboard (template)</a>
>                 </li>
>                 <li><a role="button" id="link_limitorders">Limit orders</a></li>
>                 <li><a role="button" id="link_settings">Settings</a></li>

## scripts.html
Script section. The scripts are loaded at the starts, so there is need to declaring the module needs also.

## Navigation menu
See [[Navigation system]]
