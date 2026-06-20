# Docs Streaming Notes

> Legacy Trac archive page imported from `docs_streaming_notes`. Source: [https://genapp.rocks/wiki/wiki/docs_streaming_notes](https://genapp.rocks/wiki/wiki/docs_streaming_notes). Review age, links, and examples before treating as current.

# streaming notes

## links
- [why so many libraries / python landscape](https://www.anaconda.com/blog/developer-blog/python-data-visualization-2018-why-so-many-libraries/)
- [tornado](https://www.tornadoweb.org/en/stable/) a web server library in python (used by matplotlib streaming & bokeh streaming)
- [dash github](https://github.com/plotly/dash) plotly based python framework
- [dash install](https://dash.plot.ly/installation)
- [bokeh server](http://bokeh.pydata.org/en/latest/docs/user_guide/server.html)
- [bokeh server architecture](http://bokeh.pydata.org/en/latest/docs/dev_guide/server.html#devguide-server)
- [matplotlib example](https://matplotlib.org/examples/user_interfaces/embedding_webagg.html)

## initial thoughts
- python based
- websockets are used
- complexity increasing maybe matplotlib, dash, bokeh
  - could be wrong

## done
- test for matplotlib done
  - [dockerfile](https://genapp.rocks/wiki/browser/genappalpha/dockerfiles/streamingtests/matplotlib/Dockerfile)
  - tested ok
  - as is, setups a server per job
  - would have to multiplex somehow

## todo
- [matplotlib notes](Archive-Trac-docs-matplotlib)
- build simple arch diagrams for matplotlib
- figure out how to get a general matplotlib plot into a streaming version
- get example of matplotlib usage from SASSIE
- dynamic creation of matplotlib jobs
- wss ?
- can we multiplex ws/wss traffic for matplotlib over the same channel as regular traffic?
  - https://www.rabbitmq.com/blog/2012/02/23/how-to-compose-apps-using-websockets/
  - https://github.com/sockjs/websocket-multiplex
  - https://metacpan.org/pod/Mojolicious::Plugin::Multiplex

## later todo
- test instances
  - dash
  - bokeh
