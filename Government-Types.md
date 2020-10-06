Note: Gov types are configurable. While some things can't be changed about a government type, perks and transitions are completely configurable. The following assumes you're using the default configs (which most people use anyway)

Government types mainly change the mechanics of town ownership, but can also change the economics of the town. Your town's gov type is visible from the town menu. Only the sole owner of a town can change the gov type by clicking on its icon from the town menu. Gov types can only be changed once per day. Also, you can set a minimum population before gov types can transition

### Custom Gov Types
You can now make your own gov types! Add a new file to the gov-type folder. Name it whatever you want, but use "_" instead of " ". Follow the same format as the other gov types, but include the following:
`inherit: DICTATORSHIP`
This means that your gov type will have the built-in mechanics of whatever gov type you inherit. You can't inherit other custom gov types.

There are ways of forcing a town to change it's gov type too:
* inactive: If no town owner sets foot in the town an amount of time
* money-gap: If a single member or owner of the town has a large % of the total town member's money
* power: If the town is below an amount of power
* revolt: If a % of players click the revolt torch in the town menu (which costs 64 gunpowder per player by default)

![Anarchy Symbol](https://files.gamebanana.com/img/ico/sprays/anarchy_6.png)
## Anarchy (Netherrack)
### Core
* All members can promote, demote, or remove members in the town
* All members can invite other players to the town
* The destroy town button is disabled in the town menu
* Town owners can override region ownership (which can be pretty chaotic)
* No taxes/No bank
### Transitions
* None. You'll have to promote yourself to owner, demote the other owners, and change the gov type manually.
### Perks
* 35% cost reduction on all utilities, defenses, housing, and offense buildings
* 25% payout increase for all shops
* 15% cooldown reduction for all utilities, defenses, and inns.

![Enjoy Capitalism](http://static1.squarespace.com/static/56eddde762cd9413e151ac92/570cb87b5bd33022b93a0272/5c3c54d188251b8b3c768c83/1547553691215/coke+capitalism.jpg?format=1500w)
## Capitalism (Lime Stained Glass)
### Core
* Once a week, the member with the highest votes (collected throughout the week) becomes the sole owner
* Members can pay $200 to buy more votes (the first vote is free)
* Town owners can override region ownership
* Town owners set taxes and can withdraw from the bank
### Transitions
* money-gap 70% => Oligarchy
* revolt 58% + money-gap 40% => Communism
* revolt 51% + power 30% => Kraterocracy
* revolt 61% => Libertarian
### Perks
* 10% payout increase for shops and housing
* 10% max power increase

![British East India Company](https://tgkg.files.wordpress.com/2007/01/eic.JPG)
## Colonialism (Gray Glazed Terracotta)
### Core
* When chosen, it demotes all town owners and you choose another town to rule over this one.
* Owners from the ruling town can override region ownership, set taxes, or withdraw from the bank
* The destroy town button is disabled in the town menu
### Transitions
* revolt 66% => Libertarian
### Perks
* 25% max power increase
* 10% cost reduction for all housing

![Hammer and Sickle](https://images-wixmp-ed30a86b8c4ca887773594c2.wixmp.com/i/473c5afc-a6fb-49d8-a4d5-35ae89d82e9c/d11e88q-5a40d2f9-5636-4f92-95fa-952af22f337e.png)
## Communism (Red Glazed Terracotta)
### Core
* All members get promoted to town owners and can override region ownership (seize the means of production!)
* Destroy town option disabled in the town menu
* No taxes/bank
* All region payout is distributed evenly among all town members
### Transitions
* money-gap 40% + revolt 51% => Libertarian Socialism
* revolt 51% => Democratic Socialism
### Perks
* 10% cooldown reduction on factories, mines, and quarries
* 20% cost reduction for player housing

![Mondragon Humanity At Work](http://www.cikautxo.es/assets/img/logo/mondragon.jpg)
## Cooperative (Red Stained Glass)
### Core
* Once a week, the member with the highest votes (collected throughout the week) becomes the sole owner
* Region payouts are redistributed. 15% goes to the town bank, the rest is given to each town member based on how many regions that town member has in operation (supposed to be a merit based distribution).
* Any member who builds a town upgrade or utility will automatically be reimbursed by the bank.
* No taxes, but the town owner can withdraw from the bank
### Transitions
* money-gap 70% => Oligarchy
* revolt 51% + money-gap 40% => Communism
* revolt 51% + power 30% => Kraterocracy
* revolt 51% => Libertarian Socialism
### Perks
* 15% payout increase for shops and housing
* 10% max power increase

![Vote](https://cdn.pixabay.com/photo/2016/04/10/07/24/vote-1319435__340.png)
## Democracy (White Stained Glass)
### Core
* Once a week, the member with the highest votes (collected throughout the week) becomes the sole owner
* Owners can override region ownership, set taxes, or withdraw from the bank
### Transitions
* revolt 51% + money-gap 40% => Communism
* money-gap 60% => Capitalism
* power 33% + revolt 51% => Kraterocracy
* revolt 51% => Democratic Socialism
### Perks
* 25% max power increase

![Democratic Socialists of America](https://upload.wikimedia.org/wikipedia/en/thumb/a/a5/Democratic_Socialists_of_America_hand_logo.svg/170px-Democratic_Socialists_of_America_hand_logo.svg.png)
## Democratic Socialism (Cyan Stained Glass)
### Core
* Once a week, the member with the highest votes (collected throughout the week) becomes the sole owner
* Owners can override region ownership, set taxes, or withdraw from the bank
* All farms, mines, factories, and quarries are public
### Transitions
* revolt 51% + money-gap 40% => Communism
* revolt 51% + power 33% => Kraterocracy
* revolt 75% => Libertarian Socialism
### Perks
* 15% max power increase
* 10% cooldown reduction for factories, mines, and quarries

![Fascism](https://upload.wikimedia.org/wikipedia/commons/thumb/d/dd/Fascist_Eagle.svg/200px-Fascist_Eagle.svg.png)
## Dictatorship (Glowstone)
### Core
* Owners can override region ownership, set taxes, or withdraw from the bank
### Transitions
* money-gap 66% => Oligarchy
* revolt 66% + power 40% => Kraterocracy
* revolt 75% => Libertarian
* inactive 3 weeks => Anarchy
* power 20% => Tribalism
### Perks
* 10% daily power increase
* 15% cooldown reduction for utilities, defenses, and inns

![Fleur de Lis](https://www.emoji.co.uk/files/apple-emojis/symbols-ios/844-fleur-de-lis.png)
## Feudalism (Cobblestone)
### Core
* Owners can override region ownership, set taxes, or withdraw from the bank
* Only town owners can build regions
### Transitions
* money-gap 66% => Oligarchy
* revolt 66% + power 30% => Kraterocracy
* revolt 75% => Libertarian
* inactive 3 weeks => Anarchy
* power 20% => Tribalism
### Perks
* 10% daily power increase
* 20% cost reduction for housing, utilities, mines, quarries, and factories

![Orc Skull](https://i.pinimg.com/originals/fb/54/50/fb5450d514f3b564526123d63950bae2.jpg)
## Kraterocracy (Black Glazed Terracotta)
### Core
* If a member kills an owner, then they swap ranks.
* Owners can override region ownership, set taxes, or withdraw from the bank
### Transitions
* inactive 2 weeks => Anarchy
### Perks
* 10% max power increase
* 25% daily power increase
* 20% cooldown reduction for utilities, defenses, and inns

![Don't Tread on Me](https://pbs.twimg.com/profile_images/2857299312/af2aac518e453a808b2146a23892b062.png)
## Libertarian (Yellow Glazed Terracotta)
### Core
* No Town Owners
* No Taxes, No Bank
* Any town member can invite other players to join the town
### Transitions
* money-gap 70% => Oligarchy
* power 30% + revolt 51% => Anarchy
* revolt 51% + money-gap 60% => Capitalism
* revolt 51% + money-gap 30% => Democracy
* revolt 51% => Meritocracy
### Perks
* 15% payout increase for housing
* 25% cost reduction for housing

![Confederacion Nacional del Trabajo](https://upload.wikimedia.org/wikipedia/commons/thumb/d/d7/Logo_CNT.svg/175px-Logo_CNT.svg.png)
## Libertarian Socialism (Orange Glazed Terracotta)
### Core
* No Town Owners
* No Taxes, No Bank
* Any town member can invite other players to join the town
* All farms, mines, factories, and quarries are public
### Transitions
* money-gap 70% => Oligarchy
* power 30% + revolt 51% => Anarchy
* revolt 51% + money-gap 60% => Capitalism
* revolt 51% + money-gap 30% => Democratic Socialism
* revolt 51% => Meritocracy
### Perks
* 10% cooldown reduction for all factories, mines, and quarries
* 10% payout increase for housing
* 10% cost reduction for all housing

![Medal](https://img.icons8.com/dusk/2x/medal2.png)
## Meritocracy (Purple Glazed Terracotta)
### Core
* Whoever has the most kill points and highest cost buildings in town becomes the town owner at the end of the day
* Owners can override region ownership, set taxes, or withdraw from the bank
### Transitions
* inactive 4 weeks => Anarchy
* money-gap 70% => Oligarchy
* revolt 51% + money-gap 40% => Communism
* revolt 51% => Kraterocracy
* power 20% => Tribalism
### Perks
* 15% max power increase
* 5% daily power increase
* 15% cooldown reduction on farms, mines, quarries, factories, utilities, defenses, and inns

![Dollar Symbol](https://7icons.files.wordpress.com/2010/08/usdollarsign256.png?w=256&h=256)
## Oligarchy (Lime Glazed Terracotta)
### Core
* Members can buy a promotion for themselves which costs twice the cost of the town's upgrade level ($2000 for settlement, $6000 for hamlet, etc) The money from this purchase is distributed among the current town owners.
* Similarly, town members can pay that price to demote or remove any member or owner
* Owners can override region ownership, set taxes, or withdraw from the bank
### Transitions
* revolt 66% + power 30% => Kraterocracy
* revolt 75% => Communism
* inactive 4 weeks => Anarchy
* power 20% => Tribalism
### Perks
* 25% payout increase for shops and housing
* 15% daily power increase

![Partido Socialista Logo](https://seeklogo.com/images/P/Partido_Socialista-logo-0C6F7FC8CD-seeklogo.com.png)
## Socialism (Cyan Glazed Terracotta)
### Core
* Owners can override region ownership, set taxes, or withdraw from the bank
* All farms, mines, factories, and quarries are public
### Transitions
* inactive 3 weeks => Anarchy
* money-gap 70% => Oligarchy
* revolt 75% + money-gap 40% => Communism
* revolt 66% + power 30% => Kraterocracy
* revolt 75% => Libertarian Socialism
* power 20% => Tribalism
### Perks
* 10% max power increase
* 30% cooldown reduction on factories, farms, mines, and quarries

![Adinkra Tribe Symbol](https://i.pinimg.com/originals/1e/50/03/1e50036bfb361041dbc2c054c4b5f177.gif)
## Tribalism (Grass Block)
### Core
* Can't invite players who are members of non-allied towns
* Owners can override region ownership, set taxes, or withdraw from the bank
### Transitions
* money-gap 66% => Oligarchy
* revolt 66% + power 30% => Kraterocracy
* revolt 75% => Libertarian
* inactive 3 weeks => Anarchy
### Perks
* 10% max power increase
* 10% daily power increase
* 10% cooldown reduction for all utilities, defenses, and inns

![Ripped US Flag](https://lh3.googleusercontent.com/proxy/37hLpC_o85Z21h1AvzBDtfxu5TSwpCkSphBqoQd8cCJlaLpnpsDELjYD-UUVVB16YfJYg0EKPEepdUpuacbJW-TvzPmV2q-vtA)
## Idiocracy
### Core
* Whoever launches the most fireworks and owns the most signs in town with their name on them becomes the town owner for the day
* Owners can override region ownership, set taxes, or withdraw from the bank
### Transitions
* revolt 51% + power 30% => Kraterocracy
* revolt 51% => Libertarian
### Perks
* 25% cost reduction for all housing, utilities, mines, quarries, factories, and farms