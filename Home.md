[Gtag](https://github.com/manatlan/gtag) is a [guy](https://github.com/manatlan/gtag) sub module.

It's purpose is to let people create a **guy app**, without using html/js/css. Like any other gui python lib.

It's like [justpy](https://justpy.io/), [remi](https://github.com/dddomodossola/remi), [fluent](https://github.com/breitburg/fluent) ... but based on [guy](https://github.com/manatlan/gtag), so it inherits of all guy's features ootb (working in its own window gui (chrome or cef), working as a web server, working on all platforms, and can be released as apk/android, or a pypi app)

It's a lot inspired from [vuejs](https://vuejs.org/) (you will find life state, data, computed parts & state (like vuex)), but for python3 only on server side.

It's pure python3, it only needs guy module.

At start, it was just a test, a proof of concept. But, while things going working very well, with a minimal number of (<100) lines : it takes life as a real project, named **gtag**.

A hello world example, could be:

```python
#!/usr/bin/env python3
from gtag import GTag, bind
import gtag.gui as g

"""
A basic simple example
With all main features:
    - dynamic compute with @bind
    - nested gtag (reusable component)
    - bind/call a method
    - reactive prop (share the same state)
    - sized main window
"""

class Starred(GTag):
    def init(self, v=0):
        self.value = v

    def build(self):
        return g.HBox(
            g.Button( "-", onclick=self.bind.addValue(-1) ),
            g.Text( self.bind.value, style="text-align:center" ),
            g.Button( "+", onclick=self.bind.addValue(1) ),
        )

    def addValue(self, v):
        self.value += v


class App(GTag):
    size=(400,150)

    def init(self):
        self.cpt1 = 12
        self.cpt2 = 7

    @bind
    def compute(self):
        return self.cpt1 * self.cpt2

    def build(self):
        return g.VBox(
            g.HBox( g.Text("Value1:"), Starred( self, self.bind.cpt1 )),
            g.HBox( g.Text("Value2:"), Starred( self, self.bind.cpt2 )),
            g.Text("Value1 x Value2=",self.compute(),style="text-align:center")
        )

app=App()
app.run(log=False)
```