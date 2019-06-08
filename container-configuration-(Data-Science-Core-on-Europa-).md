
# D3L9-cell 1 
## error msg:
---------------------------------------------------------------------------
FeatureNotFound                           Traceback (most recent call last)
<ipython-input-2-eb78b0b96341> in <module>
     10 
     11 # Parse the file into Soup
---> 12 soup = BeautifulSoup(html, "lxml")
     13 # If you uncomment the below line, you will see that
     14 # Beautiful Soup will automatically try to fix

/opt/conda/lib/python3.7/site-packages/bs4/__init__.py in __init__(self, markup, features, builder, parse_only, from_encoding, exclude_encodings, **kwargs)
    194                     "Couldn't find a tree builder with the features you "
    195                     "requested: %s. Do you need to install a parser library?"
--> 196                     % ",".join(features))
    197             builder = builder_class()
    198             if not (original_features == builder.NAME or

FeatureNotFound: Couldn't find a tree builder with the features you requested: lxml. Do you need to install a parser library?
## solution:
### lewis
this issue can be resolved by installation of [lxml](https://github.com/cshukai/TA_DSA_python/blob/86af5988d6887cd16247d0cb8e44f44da6e40677/env_lewis.sh#L3) tested on  [virtual env](https://docs.python.org/3/library/venv.html) 

(dsa) [shchang@lewis4-r630-login-node675 vm]$ more d3l9.py  
```
from bs4 import BeautifulSoup
html = """
<ul style="list-style-type:circle">
  <li>Coffee</li>
  <li>Tea</li>
  <li>Milk</li>
</ul>"""
soup = BeautifulSoup(html, "lxml")
```
(dsa) [shchang@lewis4-r630-login-node675 vm]$ python3 d3l9.py

(dsa) [shchang@lewis4-r630-login-node675 vm]$ 

### conda
tried the same package installation as described above but didn't work on conda, may need admin's help


# D3L9-cell 5
## error msg:
---------------------------------------------------------------------------
FeatureNotFound                           Traceback (most recent call last)
<ipython-input-1-c05c55db0b52> in <module>
      8 # Parse the file object into a XML Structured Document, AKA : KML Document Object Model (DOM)
      9 with open('/dsa/data/all_datasets/geonode-Syria_IDPSites_2015LateJun_HIU_DoS.kml', encoding='Latin-1') as kml_file_object:
---> 10     dom = BeautifulSoup(kml_file_object,'xml')
     11 
     12 for pm in dom.findAll('Placemark'):

/opt/conda/lib/python3.7/site-packages/bs4/__init__.py in __init__(self, markup, features, builder, parse_only, from_encoding, exclude_encodings, **kwargs)
    194                     "Couldn't find a tree builder with the features you "
    195                     "requested: %s. Do you need to install a parser library?"
--> 196                     % ",".join(features))
    197             builder = builder_class()
    198             if not (original_features == builder.NAME or

FeatureNotFound: Couldn't find a tree builder with the features you requested: xml. Do you need to install a parser library?
## solution:
need installation of xml parser 