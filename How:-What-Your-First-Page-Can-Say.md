Try the following (copy from edit or raw view):

# First Page:

Model.Root={MyPage}

MyPage={Hello} {Content} {Goodbye}

Hello=Bonjour

Goodbye=Au revoir


# Second Page:

=[NameYouGaveToFirstPage]

Content=<ol><li>Agenda Item 1:<br>{Item1}<li>Agenda Item 2:<br>{Item2}</ol>

