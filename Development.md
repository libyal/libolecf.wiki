# Python development

## Get version
```
import pyolecf

pyolecf.get_version()
```

## Open file
```
import pyolecf

olecf_file = pyolecf.file()

olecf_file.open("Test.doc")

olecf_file.close()
```

**Note that the explicit call to close is not required.**

## Open file using a file-like object
```
import pyolecf

file_object = open("Test.doc", "rb")

olecf_file = pyolecf.file()

olecf_file.open_file_object(file_object)

olecf_file.close()
```

**Note that the explicit call to close is not required.**

## Also see
```
import pyolecf

help(pyolecf)
help(pyolecf.file)
```

