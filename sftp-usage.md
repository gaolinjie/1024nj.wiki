MacBook-Pro:1024nj jingdong$ sftp root@120.26.59.141

root@120.26.59.141's password: 

Connected to 120.26.59.141.

sftp> ls

db.sql              db.table.sql        logs                supervisord.conf    supervisord.log     

supervisord.pid     supervisord.sock    www                 

sftp> get db.sql      

Fetching /root/db.sql to db.sql

/root/db.sql                                                      100%  130KB 129.8KB/s   00:00    

sftp> 