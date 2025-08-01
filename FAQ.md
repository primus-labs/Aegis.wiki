This page is for some common and frequently asked questions about Aegis.

## Running Errors
### Can not find libOPENFHEbinfhe.so.1

If you encounter error as below
  ```log
Traceback (most recent call last):
  File "/home/xjq/.local/lib/python3.10/site-packages/primus/aegis/utils.py", line 24, in load_dependencis
    ctypes.CDLL(lib_path_str)
  File "/usr/lib/python3.10/ctypes/__init__.py", line 374, in __init__
    self._handle = _dlopen(self._name, mode)
OSError: libOPENFHEbinfhe.so.1: cannot open shared object file: No such file or directory

During handling of the above exception, another exception occurred:

Traceback (most recent call last):
  File "/home/xjq/Aegis/test.py", line 2, in <module>
    from primus.aegis.fheruntime import LocalFHEInferenceSession as LocalInferenceSession
  File "/home/xjq/.local/lib/python3.10/site-packages/primus/aegis/__init__.py", line 4, in <module>
    load_dependencis()
  File "/home/xjq/.local/lib/python3.10/site-packages/primus/aegis/utils.py", line 28, in load_dependencis
    raise RuntimeError(f"Failed to load dependencis library: {e}")
RuntimeError: Failed to load dependencis library: libOPENFHEbinfhe.so.1: cannot open shared object file: No such file or directory
  ```

  You can solve the problem by exporting `LD_LIBRARY_PATH` which contains the path where openfhe is installed.


  ```bash
  $ export LD_LIBRARY_PATH=/usr/local/lib:$LD_LIBRARY_PATH
  ```
  