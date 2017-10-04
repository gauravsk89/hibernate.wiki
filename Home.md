Uni-directional OneToMany


Parent Class : Item.class

`@Entity`
`@Table(name = "ITEMS")`
`@Data`
`@NoArgsConstructor`
`@AllArgsConstructor`
`@Builder`
`@EqualsAndHashCode(of = {"itemId", "name"}, callSuper = false)`
`@ToString`
`public class Item {`

    `@Id`
    `@GeneratedValue(strategy = GenerationType.SEQUENCE, generator = "ITEM_ID_SEQ")`
    `@SequenceGenerator(name= "ITEM_ID_SEQ",`
            `sequenceName="ITEM_ID_SEQ",`
            `allocationSize = 1)`
    `@Column(name = "ITEM_ID")`
    `@JsonIgnore`
    `private Long itemId;`

    `@Column(name = "NAME")`
    `private String name;`

    `@Column(name = "INITIAL_AMOUNT")`
    `private BigDecimal initialAmount;`

    `@OneToMany(cascade = CascadeType.ALL, fetch = FetchType.EAGER)`
    `@JoinColumn(name = "ITEM_ID")`
    `private Set<Bid> bids;`

    `public void addOrUpdateRelation(Bid bid){`
        `if(this.bids == null){`
            `this.bids = new HashSet<>();`
        `}`
        `this.bids.add(bid);`
    `}`
`}`

Child class : Bid.class

`@Entity`
`@Table(name = "ITEM_BIDS")`
`@IdClass(Bid.BidPK.class)`
`@Data`
`@NoArgsConstructor`
`@AllArgsConstructor`
`@Builder`
`@EqualsAndHashCode(callSuper = false, of = {"bidId", "itemId"})`
`public class Bid {`

    `@Id`
    `@Column(name = "BID_ID")`
    `private Long bidId;`

    `@Id`
    `@Column(name = "ITEM_ID")`
    `private Long itemId;`

    `@Column(name = "AMOUNT")`
    `private BigDecimal bidAmount;`

    `@Data`
    `@NoArgsConstructor`
    `public static class BidPK implements Serializable{`
        `private Long bidId;`
        `private Long itemId;`
    `}`

`}`

    `@Override`
    `@Transactional`
    `public Item addBid(BidDTO bidDTO) {`

        `Item item = itemsRepository.findOne(bidDTO.getItemId());`

        `Bid bid = Bid.builder()`
                    `.bidId(1l)`
                    `.itemId(item.getItemId())`
                    `.bidAmount(bidDTO.getBidAmount())`
                    `.build();`

        `item.addOrUpdateRelation(bid);`
        `itemsRepository.save(item);`

        `return item;`
    `}`


