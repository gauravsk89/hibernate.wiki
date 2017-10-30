**Scenario:**

OneToMany Bidirectional (with Join Table)

In Online bidding system an item can have 0...n bids associated to it. And we want to be able to navigate from either ends of association.


	ITEM
		ID			(PK)
		NAME			NOT NULL
		INITIAL_AMOUNT		NOT NULL
		SELLER_ID		NOT NULL

	BID
		ID			(PK)
		AMOUNT			NOT NULL
		
	ITEM_BID_REL
		ITEM_ID			(PK) [FK TO ITEM Table]
		BID_ID			(PK) [FK TO BID Table]

		
**Entities:**

Item entity has a collection reference to Bids 

    @OneToMany(cascade = CascadeType.ALL, fetch = FetchType.EAGER)
    @JoinTable(name = "ITEM_BID_REL", joinColumns = @JoinColumn(name = "ITEM_ID"),
                inverseJoinColumns = @JoinColumn(name = "BID_ID"))
    private Set<Bid> bids;


Bid entity has a reference back to Item entity.

    @OneToOne(cascade = CascadeType.ALL, fetch = FetchType.EAGER)
    @JoinTable(name = "ITEM_BID_REL", joinColumns = @JoinColumn(name = "BID_ID"),
            inverseJoinColumns = @JoinColumn(name = "ITEM_ID"))
    private Item item;

**since an Item can have 0...n bids for it, but a particular bid can be applied on a single item.**
**Hence using @OneToMany in Item class and @OneToOne in Bid class.**
	
A convenience method has been added in Item entity to update the association between the two entities.

    public void addOrUpdateBids(Bid bid){
        if(this.bids == null){
            this.bids = new HashSet<>();
        }
        this.getBids().add(bid);
    } 

	
**Persistence Logic:**

CRUD logic same as OneToMany Bidirectional with FK (without Join Table)

    @Override
    @Transactional
    public Item addBidToItem(BidDTO bidDTO) {

        Item item = itemsRepository.findOne(bidDTO.getItemId());

        Bid bid = Bid.builder()
                    .bidAmount(bidDTO.getAmount())
                    .build();

        item.addOrUpdateBids(bid);
        itemsRepository.save(item);

        return item;
    }