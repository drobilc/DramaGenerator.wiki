# Extending


## Create your own parser

Do you want to create drama but your favourite messaging app isn't supported by DramaGenerator? Well, worry not. You can create your own parser!

But how do I do that? Well, you can do that by extending our `Parser` object. This object has two functions that you can override:

- `parser._setup_argument_parser(self, argument_parser)` - a function that is called once on our object initialization. The `argument_parser` argument is an [argparse](https://docs.python.org/3/library/argparse.html) object. You can add your own flags here. The user can then use our command line interface to pass in values for your custom flags.
- `parser.parse(self)` - a function that returns a list of `Message` objects.

```python
class Parser(object):

    def _setup_argument_parser(self, argument_parser):
        pass
    
    def parse(self):
        return []
```

### Google Hangouts

In this tutorial, we'll write a parser that will be able to parse your [Google Hangouts](https://hangouts.google.com/) messages.

Let's use the methods defined above to create our own Google Hangouts parser and make some D R A M A!

First, we'll need a copy of our Google Hangouts chat history. You can export it on [Google Takeout](https://takeout.google.com/settings/takeout) site. When your data is ready to download, Google will send you an email with a link where you can download your chat history.

#### Chat format
A Google Hangouts chat is exported as a JSON file. 


## Create your own generator