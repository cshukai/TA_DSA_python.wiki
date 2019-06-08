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
