Use only when you don't have any Qt bindings dependency.

``` python
from pywpsrpc.common import QtApp
import sys

app = QtApp(sys.argv)
```

It will construct the QCoreApplication internal.