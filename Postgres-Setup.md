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

## Solution:
### Testing:
(base) [shchang@lewis4-r630-login-node675 scratch]$ ping dbase.dsa.missouri.edu
PING rvip.rnet.missouri.edu (128.206.116.250) 56(84) bytes of data.
64 bytes from rvip.rnet.missouri.edu (128.206.116.250): icmp_seq=1 ttl=63 time=0.303 ms
64 bytes from rvip.rnet.missouri.edu (128.206.116.250): icmp_seq=2 ttl=63 time=0.231 ms
64 bytes from rvip.rnet.missouri.edu (128.206.116.250): icmp_seq=3 ttl=63 time=0.229 ms
64 bytes from rvip.rnet.missouri.edu (128.206.116.250): icmp_seq=4 ttl=63 time=0.231 ms
^C
--- rvip.rnet.missouri.edu ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3001ms
rtt min/avg/max/mdev = 0.229/0.248/0.303/0.035 ms

### Conclusion:
Obviously need admin's help, probably need both DSA's and RCSS's helps.


# D4 SQL_and_Pandas_solution
## Err Msg
/opt/conda/lib/python3.7/site-packages/sqlalchemy/pool/base.py in _checkout(cls, pool, threadconns, fairy)
    759         if not fairy:
--> 760             fairy = _ConnectionRecord.checkout(pool)
    761 

/opt/conda/lib/python3.7/site-packages/sqlalchemy/pool/base.py in checkout(cls, pool)
    491     def checkout(cls, pool):
--> 492         rec = pool._do_get()
    493         try:

/opt/conda/lib/python3.7/site-packages/sqlalchemy/pool/impl.py in _do_get(self)
    138                 with util.safe_reraise():
--> 139                     self._dec_overflow()
    140         else:

/opt/conda/lib/python3.7/site-packages/sqlalchemy/util/langhelpers.py in __exit__(self, type_, value, traceback)
     67             if not self.warn_only:
---> 68                 compat.reraise(exc_type, exc_value, exc_tb)
     69         else:

/opt/conda/lib/python3.7/site-packages/sqlalchemy/util/compat.py in reraise(tp, value, tb, cause)
    128             raise value.with_traceback(tb)
--> 129         raise value
    130 

/opt/conda/lib/python3.7/site-packages/sqlalchemy/pool/impl.py in _do_get(self)
    135             try:
--> 136                 return self._create_connection()
    137             except:

/opt/conda/lib/python3.7/site-packages/sqlalchemy/pool/base.py in _create_connection(self)
    307 
--> 308         return _ConnectionRecord(self)
    309 

/opt/conda/lib/python3.7/site-packages/sqlalchemy/pool/base.py in __init__(self, pool, connect)
    436         if connect:
--> 437             self.__connect(first_connect_check=True)
    438         self.finalize_callback = deque()

/opt/conda/lib/python3.7/site-packages/sqlalchemy/pool/base.py in __connect(self, first_connect_check)
    638             self.starttime = time.time()
--> 639             connection = pool._invoke_creator(self)
    640             pool.logger.debug("Created new connection %r", connection)

/opt/conda/lib/python3.7/site-packages/sqlalchemy/engine/strategies.py in connect(connection_record)
    113                             return connection
--> 114                 return dialect.connect(*cargs, **cparams)
    115 

/opt/conda/lib/python3.7/site-packages/sqlalchemy/engine/default.py in connect(self, *cargs, **cparams)
    452     def connect(self, *cargs, **cparams):
--> 453         return self.dbapi.connect(*cargs, **cparams)
    454 

/opt/conda/lib/python3.7/site-packages/psycopg2/__init__.py in connect(dsn, connection_factory, cursor_factory, **kwargs)
    125     dsn = _ext.make_dsn(dsn, **kwargs)
--> 126     conn = _connect(dsn, connection_factory=connection_factory, **kwasync)
    127     if cursor_factory is not None:

OperationalError: could not connect to server: Connection timed out
	Is the server running on host "dbase.dsa.missouri.edu" (128.206.116.250) and accepting
	TCP/IP connections on port 5432?


The above exception was the direct cause of the following exception:

OperationalError                          Traceback (most recent call last)
<ipython-input-1-2685b23b5ec7> in <module>
      6 engine = sqlalchemy.create_engine('postgresql://dsa_ro_user:readonly@dbase.dsa.missouri.edu/dsa_ro')
      7 
----> 8 connection = engine.connect()
      9 
     10 

/opt/conda/lib/python3.7/site-packages/sqlalchemy/engine/base.py in connect(self, **kwargs)
   2191         """
   2192 
-> 2193         return self._connection_cls(self, **kwargs)
   2194 
   2195     @util.deprecated(

/opt/conda/lib/python3.7/site-packages/sqlalchemy/engine/base.py in __init__(self, engine, connection, close_with_result, _branch_from, _execution_options, _dispatch, _has_events)
    101                 connection
    102                 if connection is not None
--> 103                 else engine.raw_connection()
    104             )
    105             self.__transaction = None

/opt/conda/lib/python3.7/site-packages/sqlalchemy/engine/base.py in raw_connection(self, _connection)
   2291         """
   2292         return self._wrap_pool_connect(
-> 2293             self.pool.unique_connection, _connection
   2294         )
   2295 

/opt/conda/lib/python3.7/site-packages/sqlalchemy/engine/base.py in _wrap_pool_connect(self, fn, connection)
   2264             if connection is None:
   2265                 Connection._handle_dbapi_exception_noconnection(
-> 2266                     e, dialect, self
   2267                 )
   2268             else:

/opt/conda/lib/python3.7/site-packages/sqlalchemy/engine/base.py in _handle_dbapi_exception_noconnection(cls, e, dialect, engine)
   1534             util.raise_from_cause(newraise, exc_info)
   1535         elif should_wrap:
-> 1536             util.raise_from_cause(sqlalchemy_exception, exc_info)
   1537         else:
   1538             util.reraise(*exc_info)

/opt/conda/lib/python3.7/site-packages/sqlalchemy/util/compat.py in raise_from_cause(exception, exc_info)
    381     exc_type, exc_value, exc_tb = exc_info
    382     cause = exc_value if exc_value is not exception else None
--> 383     reraise(type(exception), exception, tb=exc_tb, cause=cause)
    384 
    385 

/opt/conda/lib/python3.7/site-packages/sqlalchemy/util/compat.py in reraise(tp, value, tb, cause)
    126             value.__cause__ = cause
    127         if value.__traceback__ is not tb:
--> 128             raise value.with_traceback(tb)
    129         raise value
    130 

/opt/conda/lib/python3.7/site-packages/sqlalchemy/engine/base.py in _wrap_pool_connect(self, fn, connection)
   2260         dialect = self.dialect
   2261         try:
-> 2262             return fn()
   2263         except dialect.dbapi.Error as e:
   2264             if connection is None:

/opt/conda/lib/python3.7/site-packages/sqlalchemy/pool/base.py in unique_connection(self)
    301 
    302         """
--> 303         return _ConnectionFairy._checkout(self)
    304 
    305     def _create_connection(self):

/opt/conda/lib/python3.7/site-packages/sqlalchemy/pool/base.py in _checkout(cls, pool, threadconns, fairy)
    758     def _checkout(cls, pool, threadconns=None, fairy=None):
    759         if not fairy:
--> 760             fairy = _ConnectionRecord.checkout(pool)
    761 
    762             fairy._pool = pool

/opt/conda/lib/python3.7/site-packages/sqlalchemy/pool/base.py in checkout(cls, pool)
    490     @classmethod
    491     def checkout(cls, pool):
--> 492         rec = pool._do_get()
    493         try:
    494             dbapi_connection = rec.get_connection()

/opt/conda/lib/python3.7/site-packages/sqlalchemy/pool/impl.py in _do_get(self)
    137             except:
    138                 with util.safe_reraise():
--> 139                     self._dec_overflow()
    140         else:
    141             return self._do_get()

/opt/conda/lib/python3.7/site-packages/sqlalchemy/util/langhelpers.py in __exit__(self, type_, value, traceback)
     66             self._exc_info = None  # remove potential circular references
     67             if not self.warn_only:
---> 68                 compat.reraise(exc_type, exc_value, exc_tb)
     69         else:
     70             if not compat.py3k and self._exc_info and self._exc_info[1]:

/opt/conda/lib/python3.7/site-packages/sqlalchemy/util/compat.py in reraise(tp, value, tb, cause)
    127         if value.__traceback__ is not tb:
    128             raise value.with_traceback(tb)
--> 129         raise value
    130 
    131     def u(s):

/opt/conda/lib/python3.7/site-packages/sqlalchemy/pool/impl.py in _do_get(self)
    134         if self._inc_overflow():
    135             try:
--> 136                 return self._create_connection()
    137             except:
    138                 with util.safe_reraise():

/opt/conda/lib/python3.7/site-packages/sqlalchemy/pool/base.py in _create_connection(self)
    306         """Called by subclasses to create a new ConnectionRecord."""
    307 
--> 308         return _ConnectionRecord(self)
    309 
    310     def _invalidate(self, connection, exception=None, _checkin=True):

/opt/conda/lib/python3.7/site-packages/sqlalchemy/pool/base.py in __init__(self, pool, connect)
    435         self.__pool = pool
    436         if connect:
--> 437             self.__connect(first_connect_check=True)
    438         self.finalize_callback = deque()
    439 

/opt/conda/lib/python3.7/site-packages/sqlalchemy/pool/base.py in __connect(self, first_connect_check)
    637         try:
    638             self.starttime = time.time()
--> 639             connection = pool._invoke_creator(self)
    640             pool.logger.debug("Created new connection %r", connection)
    641             self.connection = connection

/opt/conda/lib/python3.7/site-packages/sqlalchemy/engine/strategies.py in connect(connection_record)
    112                         if connection is not None:
    113                             return connection
--> 114                 return dialect.connect(*cargs, **cparams)
    115 
    116             creator = pop_kwarg("creator", connect)

/opt/conda/lib/python3.7/site-packages/sqlalchemy/engine/default.py in connect(self, *cargs, **cparams)
    451 
    452     def connect(self, *cargs, **cparams):
--> 453         return self.dbapi.connect(*cargs, **cparams)
    454 
    455     def create_connect_args(self, url):

/opt/conda/lib/python3.7/site-packages/psycopg2/__init__.py in connect(dsn, connection_factory, cursor_factory, **kwargs)
    124 
    125     dsn = _ext.make_dsn(dsn, **kwargs)
--> 126     conn = _connect(dsn, connection_factory=connection_factory, **kwasync)
    127     if cursor_factory is not None:
    128         conn.cursor_factory = cursor_factory

OperationalError: (psycopg2.OperationalError) could not connect to server: Connection timed out
	Is the server running on host "dbase.dsa.missouri.edu" (128.206.116.250) and accepting
	TCP/IP connections on port 5432?

(Background on this error at: http://sqlalche.me/e/e3q8)

## Solutions: 
Root cause of this issue should be the same as previous issue. So the same solution