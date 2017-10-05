@Override
    @Transactional(value = "transactionManager", readOnly = true)
    public Set<Bid> getBidsForItem(Long itemId) {

        Item item = itemsRepository.findOne(itemId);

        if(item != null && item.getBids() != null){
            item.getBids().size();
            return item.getBids();
        }

        return null;
    }

To fetch the child entities following needs to be done:
1. at method level add @Transactional(readOnly = true)
2. call item.getBids().size(); so that child list is fetched
   alternates:
        1. use fetch strategy = FetchType.EAGER or


==================================================================================================
It does not fetch child list and throws exception if I only call item.getBids();
I think this call should lazily load the child list but that is not the case.
Reason below :

Once you leave this @Transactional method

The TransactionManager commits/rollsback the transaction and closes the session. As such, for any entities that were lazy loaded, the Session object that was attached is either null or is closed. Those entities cannot therefore be loaded and hibernate throws an Exception. You will need to either put a broader Session scope, possibly with an OpenSessionInViewFilter, eagerly load your entities, or force some of their initializations (the ones you need) inside the @Transactional method.

