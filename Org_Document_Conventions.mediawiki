The Cmacc data model is completely flexible, and the names given to Lists and Keys is absolutely flexible, with a few limitations.  

But we (royal) have developed some conventions, and we need to adapt to some other conventions.  

==Foreward - things we should Adopt==

# Address information - this information already exists and we should only interface rather than reinvent.
#* OpenStreetMap?  Google?  Post Offices?  ... LMK (royal)
# Party information - same.  With one caveat - to the extent that we need to enable the full complement of ways that people use names in documents, letters, other languages, formats, etc., we need great granularity.  Does anyone know of such a system?
# Deal term codifications.  Many sectors of business have their own vocabularies.  

Note that most differences of vocabulary can be bridged by any of a couple of methods, either in the interface or internally to CommonAccord.

==Org Conventions==

Remember that all of these are conventions, and have no syntactic meaning.  They are just handles.

* Agt  - is shorthand for Agreement
* Cl - is sometimes used to mean a clause.  A clause is less than a full sentence.  Notably a clause that begins with a capital letter.  cl can mean a clause that does not begin with a capital letter (starts in the middle of a sentence).
Cmacc - means the CommonAccord data model.  The "List, Key, Value, Render" stuff.  Even when used for something else.
* Library - is a List name for a set of resources. 
* Org - means the CommonAccord content - the <u>use</u> of Cmacc to codify law.  
* Sec  - is short for Section.  In its canonical sense, it means a document Section composed of title (Ti) and text (sec).  We over-use it to also include some other strings of text in a document, since it is easy to remember and the point is more or less that we need some blob of text. 
* sec - note h
* T01 - is a way of forking a Library or other List.  "T" stands for "type."  Library_T02 means a different type of use or different view point.
* Ti - means a title.  (Adopted this when dealing with Title, Titre, Titel in the EN, FR, DE versions. 
* V01 - is a version.  A version means the same idea, but improved.  Of course, there are differences of opinion about "improved" and fine lines between different and improved (T01 and V01).  Library_T03_V02 would be the third variation on the Library, in its second version.  (Note that git takes care of "versioning" in its strict sense.  We may have oversolved and overcomplicated the idea of versioning. TBD.)
  


   