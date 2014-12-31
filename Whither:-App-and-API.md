@hazardj writing (my core dump on API):

I understand the app (or environment) as having three custom components (as well as using a lot of standard stuff like editors and github).

# Content - the stuff I tend to work on.  Lists (maps) of key/values.  Currently (and perhaps canonically) organized as files.  But doesn't need to be files. Lists can be entries in a database, in a graph, in JSON.  Some standard transport protocol will need to emerge for interoperability, but for the moment a call to a URI can be expected to return a file with carriage returns marking the breaks in key/values (and stuff that is not key/value is ignored).  (For reasons @mdangear encountered, there is good reason to treat two carriage returns instead of one as the separator.)
# Action - which is what I take to be the "API".  Render, show me the key/values (aka fields?). Create/modify/delete, etc. 
# Framing - how stuff is presented, what it is next to, what you click to get something.

I think I'm restating MVC.

So - work on API - this means what?  Rewriting the parser?  Expanding it?

"The" parser (or compatible ones) will likely be used in a lot of places, including in apps, on the blockchain, in websites (let's get GitHub to add a button!), as a graph query.    

The parser currently handles stuff like render, edit, show the file, show the list of files.  It doesn't:
# Create, rename, move, delete.
# Render in a rich view - with metadata relating to the structure of the rendering.  (This was a powerful aspect of an earlier implementation.)
# Have some additional features that are consistent with the model that will be useful, e.g. deprefixing (Buyer.=Licensor.[Prior_Deal]), overriding list references ([Acme_Inc]=[Quake_Inc]), perhaps relative include links (Misc.=[.Sec/Misc.md]).

 
