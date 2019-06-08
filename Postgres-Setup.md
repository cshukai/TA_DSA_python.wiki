# D4L12C2
## Err Msg:
---------------------------------------------------------------------------
OperationalError                          Traceback (most recent call last)
<ipython-input-5-8fe636c2f18c> in <module>
      2                               database = 'dsa_ro',
      3                               user = 'dsa_ro_user',
----> 4                               password = 'readonly')

/opt/conda/lib/python3.7/site-packages/psycopg2/__init__.py in connect(dsn, connection_factory, cursor_factory, **kwargs)
    124 
    125     dsn = _ext.make_dsn(dsn, **kwargs)
--> 126     conn = _connect(dsn, connection_factory=connection_factory, **kwasync)
    127     if cursor_factory is not None:
    128         conn.cursor_factory = cursor_factory

OperationalError: could not connect to server: Connection timed out
	Is the server running on host "dbase.dsa.missouri.edu" (128.206.116.250) and accepting
	TCP/IP connections on port 5432?