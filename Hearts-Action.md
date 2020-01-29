The action is comprised of the following components.

# Card Selection

Based on the information in the [Hearts State design document](https://github.com/c-to-the-fazzy/cardiathena/wiki/Hearts-State) the deck is encoded with player indices `0-3` at the locations of the cards in the player's hand.

In passing turns, the agent selects several cards from their hand to pass to the recipient.  In trick turns, the agent selects a single card from their hand to pass.  

In either case, the action is specified as a list of `int`(s) indicating the card(s) selected.  