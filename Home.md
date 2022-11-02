Change list
1. line99 in gittle.py
040000 -> 4000
2. line3 in gittle/utils/urls.py
from urlparse import urlparse -> from six.moves.urllib.parse import urlparse
3. line4 in gittle/utils/git.py
from StirngIO -> from io
4. line5 in gittle/auth.py
from cStringIO -> io
5. line8 in gittle/auth.py
from StringIO -> io