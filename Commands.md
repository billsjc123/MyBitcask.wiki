MyBitcask is compatible with **part of** Redis protocol and supports String, List, Set, Hash, and Sorted Set.

All supported commands are shown below:
## String
- Set
- Get
- MGet
- GetDel
- Delete
- SetEX
- SetNX
- MSet
- MSetNX
- Append
- Decr
- DecrBy
- Incr
- IncrBy
- StrLen

## List
- LPush
- LPushX
- RPush
- RPushX
- LPop
- RPop
- LMove
- LLen
- LIndex
- LSet
- LRange

## Set
- SAdd
- SPop
- SRem
- SIsMember
- SMembers
- SCard
- SDiff
- SUnion

## Hash
- HSet
- HSetNX
- HGet
- HMGet
- HDel
- HExists
- HLen
- HKeys
- HVals
- HGetAll
- HStrLen
- HScan
- HIncrBy

## Sorted Set
- ZAdd
- ZScore
- ZRem
- ZCard
- ZRange