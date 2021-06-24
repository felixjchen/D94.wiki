## Roles:
- Coordinator: replicated, stateful
- Disk: in memory strip of the cache

## Get K
We only need a majority read . Bounded by n-kth last disk .
## Set K V
Do we only need majority write ? Then its "commited"
## Rebuild
Hopefully we can continue read / write while rebuilding 


