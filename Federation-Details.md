## Implementation

In addition to FolkMemory, the [Darcs Theory of Patches](http://en.wikibooks.org/wiki/Understanding_Darcs/Patch_theory) can provide inspiration to organizing sets of patches. 

The federation of pages across wikis is an implementation of [distributed version control] ( http://en.wikipedia.org/wiki/Distributed_revision_control).

One difference with this setup is the Internet location of page clones will be tracked. In the popular DVCS systems, git, mercurial, etc, the location of the server is irrelevant. Only the commit author is recorded.


## editing a page I own

* given a place I own with a page I own
* when I edit the page
* then the page should update in place
* and the page's journal should reflect the action


## editing a page I own

* given a place I own with a page I own
* when I edit the page
* then the page should update in place
* and the page's journal should reflect the action

## editing a page I don't own

* given a place I own
* when I edit a page I don't own
* then the page should fork and the fork updated in the place I own
* and the forked page's journal should reflect the fork
* and the forked page's journal should reflect the action

## editing a page for which I own a copy

* given a place I own with a page I own
* and access to a copy of the page I don't own
* when I edit the copy I don't own
* then the forked and updated copy replaces my own page (can we do better?)
