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

## Navigation
See [[Navigation system]]
