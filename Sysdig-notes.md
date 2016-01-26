## Notes on sysdig 

### Outbound UDP traffic support
UDP can be sent either via `sendto` or via `send`

#### `connect`
The `nc` tool uses `connect`. The commands below validate that sysdig decodes UDP `connect()`s properly. Note that the 'enter' connect does not pass the filter (the state table is only updated on the syscall return?)


`echo -n “foo” | nc -4u -w1 10.0.2.15 1500`

```
$ sudo sysdig 'proc.name=nc and fd.l4proto=udp'                                                                                                                                          
1617 00:09:09.388994739 0 nc (12310) < connect res=0 tuple=10.0.2.15:52575->10.0.2.15:1500 
1618 00:09:09.388995574 0 nc (12310) > fcntl fd=3(<4u>10.0.2.15:52575->10.0.2.15:1500) cmd=5(F_SETFL) 
1619 00:09:09.388995725 0 nc (12310) < fcntl res=0(<p>) 
1624 00:09:09.389009055 0 nc (12310) > write fd=3(<4u>10.0.2.15:52575->10.0.2.15:1500) size=9 
1625 00:09:09.389026498 0 nc (12310) < write res=9 data=...foo... 
1628 00:09:09.389028747 0 nc (12310) > shutdown fd=3(<4u>10.0.2.15:52575->10.0.2.15:1500) how=1(SHUT_WR) 
1629 00:09:09.389029898 0 nc (12310) < shutdown res=0 
```



