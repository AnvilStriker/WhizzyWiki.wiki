Welcome to the WhizzyWiki wiki!

This is where I experiment with the GitHub wiki facility. Things I'm curious to explore include:
* How does it compare with the Bitbucket wiki facility?
* Can I really use *any* Git/GitHub workflow (including pull requests) to manage its content?
* How useful is it as a more general document preparation environment for collections of webpages
  intended to be hosted on other sites?
* How useful might it be as my long-sought "All-Singing, All-Dancing Generalized Link-Capturing 
  Note-Taking Utility"?

Right off the bat, one specific question is: "Why, when I choose reStructuredText as the edit mode, 
does it grey out all the edit menu items? Are we just waiting for an implementation? Will 
those get turned on in the future?"

Another question is: "Hey, this editor and its integration with Git/Hub is pretty cool: 
any chance I can get the source code so I can host this same edit/preview/commit environment 
on my own machines (so I can add/edit pages even when I don't have an internet connection)?"

## Some Inspiration

Tim Berners-Lee has a nice set of webpages for his personal notes on [architectural and philosophical issues in the design of the World Wide Web](http://www.w3.org/DesignIssues/Overview.html). 
The [preface](http://www.w3.org/DesignIssues/Preface.html) to those pages discusses why a collection of 
webpages is such a compelling choice for maintaining and publishing such notes. 





I'm currently the content maintainer for a set of web pages and documents on the [Burning Man](http://www.burningman.org) website covering the [guidelines for fire art](guidelines for fire art) at the Burning Man Event. There's a fair bit of repetition across whole document collection, which is reasonable considering that readers of the documents may approach them via a number of different avenues and angles. But that sort of redundancy is a nightmare for a maintainer whose only tool is MSWord (which, up until 2015, was *exactly* how those documents were maintained). I'm a big believer in DRY and "one source of truth," so this was a pretty major annoyance for me. So starting in 2015, I refactored all the content into a collection of reStructuredText source documents, and used the `include::` directive to generate end-user documents by pulling common content into a set of specific, top-level "skeleton" documents, and the `class::` directive to control which content would be included or excluded in a particular context. 

Currently I maintain these reStructuredText source documents in a regular Mercurial repo on Bitbucket, and I edit them offline in emacs. At some point I'd like not to be the (only) one maintaining these documents, but since it's likely that whoever else gets into that game *won't* be a tech geek, a simpler interface for editing them (at least) will be a necessity. This wiki's direct editing interface is a step in that direction, although a fair bit of work would probably be needed to make it as simple and intuitive as it needs to be for such users. 