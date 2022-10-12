```
>>> import libzim
>>> dir(libzim)
```
['Archive', 'BaseWritingItem', 'Compression', 'ContentProvider', 'Creator', 'Dict', 'Entry', 'FileProvider', 'Generator', 'Hint', 'Item', 'Iterator', 'List', 'ModuleFinder', 'ModuleLoader', 'ModuleType', 'Query', 'ReadingBlob', 'Search', 'SearchResultSet', 'Searcher', 'Set', 'StringProvider', 'SuggestionResultSet', 'SuggestionSearch', 'SuggestionSearcher', 'UUID', 'Union', 'WritingBlob', '_Creator', '__all__', '__builtins__', '__doc__', '__file__', '__loader__', '__name__', '__package__', '__path__', '__pyx_capi__', '__spec__', '__test__', 'create_module', 'datetime', 'enum', 'importlib', 'os', 'pascalize', 'pathlib', 'pybool', 'pyint', 'reader', 'reader_module_doc', 'reader_module_name', 'reader_public_objects', 'search', 'search_module_doc', 'search_module_name', 'search_public_objects', 'suggestion', 'suggestion_module_doc', 'suggestion_module_name', 'suggestion_public_objects', 'sys', 'traceback', 'writer', 'writer_module_doc', 'writer_module_name', 'writer_public_objects']
```
>>> dir(libzim.Archive)
```
['__class__', '__delattr__', '__dir__', '__doc__', '__eq__', '__format__', '__ge__', '__getattribute__', '__gt__', '__hash__', '__init__', '__init_subclass__', '__le__', '__lt__', '__module__', '__ne__', '__new__', '__reduce__', '__reduce_ex__', '__repr__', '__setattr__', '__setstate__', '__sizeof__', '__str__', '__subclasshook__', '_get_entry_by_id', 'all_entry_count', 'article_count', 'check', 'checksum', 'entry_count', 'filename', 'filesize', 'get_entry_by_path', 'get_entry_by_title', 'get_illustration_item', 'get_illustration_sizes', 'get_metadata', 'get_metadata_item', 'has_checksum', 'has_entry_by_path', 'has_entry_by_title', 'has_fulltext_index', 'has_illustration', 'has_main_entry', 'has_new_namespace_scheme', 'has_title_index', 'is_multipart', 'main_entry', 'metadata_keys', 'uuid'] 
```
>>> dir(libzim.Entry)
```
['__class__', '__delattr__', '__dir__', '__doc__', '__eq__', '__format__', '__ge__', '__getattribute__', '__gt__', '__hash__', '__init__', '__init_subclass__', '__le__', '__lt__', '__module__', '__ne__', '__new__', '__pyx_vtable__', '__reduce__', '__reduce_ex__', '__repr__', '__setattr__', '__setstate__', '__sizeof__', '__str__', '__subclasshook__', '_index', 'get_item', 'get_redirect_entry', 'is_redirect', 'path', 'title']

```
>>> dir(libzim.Item)
```
['__class__', '__delattr__', '__dir__', '__doc__', '__eq__', '__format__', '__ge__', '__getattribute__', '__gt__', '__hash__', '__init__', '__init_subclass__', '__le__', '__lt__', '__module__', '__ne__', '__new__', '__pyx_vtable__', '__reduce__', '__reduce_ex__', '__repr__', '__setattr__', '__setstate__', '__sizeof__', '__str__', '__subclasshook__', '_index', 'content', 'mimetype', 'path', 'size', 'title']
```
>>> dir(libzim.reader)
```
['Archive', 'Entry', 'Item', '__all__', '__doc__', '__loader__', '__name__', '__package__', '__spec__']
```
>>> dir(libzim.FileProvider)
```
['__class__', '__delattr__', '__dict__', '__dir__', '__doc__', '__eq__', '__format__', '__ge__', '__getattribute__', '__gt__', '__hash__', '__init__', '__init_subclass__', '__le__', '__lt__', '__module__', '__ne__', '__new__', '__reduce__', '__reduce_ex__', '__repr__', '__setattr__', '__sizeof__', '__str__', '__subclasshook__', '__weakref__', 'feed', 'gen_blob', 'get_size']
```
>>> dir(libzim.Generator)
```
['__args__', '__call__', '__class__', '__delattr__', '__dict__', '__dir__', '__doc__', '__eq__', '__format__', '__ge__', '__getattr__', '__getattribute__', '__getitem__', '__gt__', '__hash__', '__init__', '__init_subclass__', '__instancecheck__', '__le__', '__lt__', '__module__', '__mro_entries__', '__ne__', '__new__', '__origin__', '__parameters__', '__reduce__', '__reduce_ex__', '__repr__', '__setattr__', '__sizeof__', '__slots__', '__str__', '__subclasscheck__', '__subclasshook__', '__weakref__', '_inst', '_name', '_special', 'copy_with']
```
>>> dir(libzim.Iterator)
```
['__args__', '__call__', '__class__', '__delattr__', '__dict__', '__dir__', '__doc__', '__eq__', '__format__', '__ge__', '__getattr__', '__getattribute__', '__getitem__', '__gt__', '__hash__', '__init__', '__init_subclass__', '__instancecheck__', '__le__', '__lt__', '__module__', '__mro_entries__', '__ne__', '__new__', '__origin__', '__parameters__', '__reduce__', '__reduce_ex__', '__repr__', '__setattr__', '__sizeof__', '__slots__', '__str__', '__subclasscheck__', '__subclasshook__', '__weakref__', '_inst', '_name', '_special', 'copy_with']
```
>>> dir(libzim.List)
```
['__args__', '__call__', '__class__', '__delattr__', '__dict__', '__dir__', '__doc__', '__eq__', '__format__', '__ge__', '__getattr__', '__getattribute__', '__getitem__', '__gt__', '__hash__', '__init__', '__init_subclass__', '__instancecheck__', '__le__', '__lt__', '__module__', '__mro_entries__', '__ne__', '__new__', '__origin__', '__parameters__', '__reduce__', '__reduce_ex__', '__repr__', '__setattr__', '__sizeof__', '__slots__', '__str__', '__subclasscheck__', '__subclasshook__', '__weakref__', '_inst', '_name', '_special', 'copy_with']
```
>>> dir(libzim.writer)
```
['Blob', 'Compression', 'ContentProvider', 'Creator', 'FileProvider', 'Hint', 'Item', 'StringProvider', '__all__', '__doc__', '__loader__', '__name__', '__package__', '__spec__', 'pascalize']
```
>>> dir(libzim.writer_public_objects)
```
['__add__', '__class__', '__contains__', '__delattr__', '__delitem__', '__dir__', '__doc__', '__eq__', '__format__', '__ge__', '__getattribute__', '__getitem__', '__gt__', '__hash__', '__iadd__', '__imul__', '__init__', '__init_subclass__', '__iter__', '__le__', '__len__', '__lt__', '__mul__', '__ne__', '__new__', '__reduce__', '__reduce_ex__', '__repr__', '__reversed__', '__rmul__', '__setattr__', '__setitem__', '__sizeof__', '__str__', '__subclasshook__', 'append', 'clear', 'copy', 'count', 'extend', 'index', 'insert', 'pop', 'remove', 'reverse', 'sort']
>>> 
>>> 
```

