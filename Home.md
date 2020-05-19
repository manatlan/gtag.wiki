[Gtag](https://github.com/manatlan/gtag) is a [guy](https://github.com/manatlan/gtag) sub module.

It's purpose is to let people create a **guy app**, without using html/js/css. Like any other gui python lib.

It's like [justpy](https://justpy.io/), [remi](https://github.com/dddomodossola/remi), [fluent](https://github.com/breitburg/fluent) ... but based on [guy](https://github.com/manatlan/gtag), so it inherits of all guy's features ootb (working in its own window gui (chrome or cef), working as a web server, working on all platforms, and can be released as apk/android, or a pypi app)

It's a lot inspired from [vuejs](https://vuejs.org/) (you will find life state, data, computed parts & state (like vuex)), but for python3 only on server side.

It's pure python3, it only needs guy module.

At start, it was just a test, a proof of concept. But, while things going working very well, with a minimal number of (<100) lines : it takes life as a real project, named **gtag**.

A hello world example, could be:

```python
from gtag import GTag
from gtag.tags import Button,HBox,VBox,Text

class Starred(GTag):
    def __init__(self, v=0):
        self.value = v
        super().__init__()
        
    def build(self):
        return HBox(
            Button( "-", onclick=self.bind.addValue(-1) ),  
            Text( self.bind.value, style="text-align:center" ),
            Button( "+", onclick=self.bind.addValue(1) ), 
        )

    def addValue(self, v):
        self.value += v


class App(GTag):
    size=(400,150)
    
    def __init__(self):
        self.cpt1 = 12
        self.cpt2 = 7
        super().__init__()
        
    def build(self):
        return VBox(
            HBox( Text("Value1:"), Starred( self.bind.cpt1 )),
            HBox( Text("Value2:"), Starred( self.bind.cpt2 )),
        )

app=App()
app.run()

```