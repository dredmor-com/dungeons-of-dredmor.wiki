This reference is a guideline to how the system developed around items works like. It will help you understand how tags and items interact like.
1. [Legend](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Item-System-Reference#legend)
2. [Item Tag](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Item-System-Reference#item-tag)
3. [Power Tag](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Item-System-Reference#power-tag)
4. [See Also](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Item-System-Reference#see-also)

## Legend
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/food.png|alt=food]] = Food or Booze

[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/weapons.png|alt=weapons]] = Weapons

[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/armor.png|alt=armor]] = Armour

[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/ranged.png|alt=ranged]] = Bolts or Thrown Weapons

[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/potions.png|alt=potions]] = Potions

[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/traps.png|alt=traps]] = Traps

[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/reagent.png|alt=reagent]] = Craft Materials

## Item Tag
<table>
 <tr>
  <th align="center" colspan="5">&lt;item&gt;</th>
 </tr>
 <tr>
  <td>Used With</td>
  <td>Name</td>
  <td>Input</td>
  <td>Description</td>
  <td>Example</td>
 </tr>
 <tr>
  <td align="center">
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/food.png|alt=food]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/weapons.png|alt=weapons]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/armor.png|alt=armor]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/ranged.png|alt=ranged]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/potions.png|alt=potions]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/traps.png|alt=traps]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/reagent.png|alt=reagent]]
  </td>
  <td>name</td>
  <td>string</td>
  <td>Shows up in-game as the item's name.</td>
  <td>name="Cheese Round"</td>
 </tr>
 <tr>
  <td align="center">
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/food.png|alt=food]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/weapons.png|alt=weapons]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/armor.png|alt=armor]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/ranged.png|alt=ranged]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/potions.png|alt=potions]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/traps.png|alt=traps]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/reagent.png|alt=reagent]]
  </td>
  <td>iconFile</td>
  <td>path</td>
  <td>Path the the item's image, what it appears as in-game.</td>
  <td>iconFile="items/food_cheese_round.png"</td>
 </tr>
 <tr>
  <td align="center">
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/food.png|alt=food]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/weapons.png|alt=weapons]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/armor.png|alt=armor]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/ranged.png|alt=ranged]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/potions.png|alt=potions]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/traps.png|alt=traps]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/reagent.png|alt=reagent]]
  </td>
  <td>special</td>
  <td>boolean</td>
  <td>Indicates if the item can be found on the floor or not.</td>
  <td>special="1"</td>
 </tr>
 <tr>
  <td align="center">
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/food.png|alt=food]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/weapons.png|alt=weapons]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/armor.png|alt=armor]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/ranged.png|alt=ranged]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/potions.png|alt=potions]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/traps.png|alt=traps]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/reagent.png|alt=reagent]]
  </td>
  <td>level</td>
  <td>ROTDG enabled: 0 - 15<br/>No ROTDG: 0 - 10</td>
  <td>Level it appears most often in.</td>
  <td>level="4"</td>
 </tr>
 <tr>
  <td align="center">
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/food.png|alt=food]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/weapons.png|alt=weapons]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/armor.png|alt=armor]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/ranged.png|alt=ranged]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/potions.png|alt=potions]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/traps.png|alt=traps]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/reagent.png|alt=reagent]]
  </td>
  <td><a href="https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Item-Types">type</a></td>
  <td>0 - 8</td>
  <td>Weapon Type.</td>
  <td>type="0"</td>
 </tr>
 <tr>
  <td align="center">
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/food.png|alt=food]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/weapons.png|alt=weapons]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/armor.png|alt=armor]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/ranged.png|alt=ranged]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/potions.png|alt=potions]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/traps.png|alt=traps]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/reagent.png|alt=reagent]]
  </td>
  <td>artifact</td>
  <td>boolean</td>
  <td>Indicates if this item is an artifact, this can not be renamed (Archaeology, Krong).</td>
  <td>artifact="1"</td>
 </tr>
 <tr>
  <td align="center">
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/food.png|alt=food]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/weapons.png|alt=weapons]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/armor.png|alt=armor]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/ranged.png|alt=ranged]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/potions.png|alt=potions]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/traps.png|alt=traps]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/reagent.png|alt=reagent]]
  </td>
  <td>maxstack</td>
  <td>value</td>
  <td>Amount of these approximately found on one stack.</td>
  <td>maxstack="6"</td>
 </tr>
 <tr>
  <td align="center">
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/food.png|alt=food]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/weapons.png|alt=weapons]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/armor.png|alt=armor]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/ranged.png|alt=ranged]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/potions.png|alt=potions]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/traps.png|alt=traps]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/reagent.png|alt=reagent]]
  </td>
  <td>alchemical</td>
  <td>boolean</td>
  <td>Indicates if it shows up in craft dispensers.</td>
  <td>alchemical="1"</td>
 </tr>
 <tr>
  <td align="center">
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/food.png|alt=food]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/weapons.png|alt=weapons]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/armor.png|alt=armor]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/ranged.png|alt=ranged]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/potions.png|alt=potions]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/traps.png|alt=traps]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/reagent.png|alt=reagent]]
  </td>
  <td>carftoutput</td>
  <td>boolean</td>
  <td>Indicates that this should show up nowhere.</td>
  <td>craftoutput="1"</td>
 </tr>
 <tr>
  <td align="center">
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/food.png|alt=food]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/weapons.png|alt=weapons]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/armor.png|alt=armor]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/ranged.png|alt=ranged]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/potions.png|alt=potions]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/traps.png|alt=traps]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/reagent.png|alt=reagent]]
  </td>
  <td>overrideClassName</td>
  <td>string</td>
  <td>Changes classname corresponding to the item type to a custom one.</td>
  <td>overrideClassName="Attachment"</td>
 </tr>
 <tr>
  <th align="center" colspan="5">&lt;price&gt;</th>
 </tr>
 <tr>
  <td align="center">
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/food.png|alt=food]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/weapons.png|alt=weapons]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/armor.png|alt=armor]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/ranged.png|alt=ranged]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/potions.png|alt=potions]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/traps.png|alt=traps]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/reagent.png|alt=reagent]]
  </td>
  <td>amount</td>
  <td>value</td>
  <td>Price cost approx. in stores (actual prices will be higher!).</td>
  <td>amount="500"</td>
 </tr>
 <tr>
  <th align="center" colspan="5">&lt;food&gt;</th>
 </tr>
 <tr>
  <td align="center">
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/food.png|alt=food]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/weapons.png|alt=weapons]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/armor.png|alt=armor]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/ranged.png|alt=ranged]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/potions.png|alt=potions]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/traps.png|alt=traps]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/reagent.png|alt=reagent]]
  </td>
  <td>hp</td>
  <td>value</td>
  <td>Amount of HP healed with the food (makes item a food item!).</td>
  <td>hp="5"</td>
 </tr>
 <tr>
  <td align="center">
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/food.png|alt=food]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/weapons.png|alt=weapons]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/armor.png|alt=armor]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/ranged.png|alt=ranged]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/potions.png|alt=potions]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/traps.png|alt=traps]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/reagent.png|alt=reagent]]
  </td>
  <td>mp</td>
  <td>value</td>
  <td>Amount of Mana healed with alcohol (makes item an alcoholic item!).</td>
  <td>mp="12"</td>
 </tr>
 <tr>
  <td align="center">
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/food.png|alt=food]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/weapons.png|alt=weapons]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/armor.png|alt=armor]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/ranged.png|alt=ranged]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/potions.png|alt=potions]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/traps.png|alt=traps]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/reagent.png|alt=reagent]]
  </td>
  <td>meat</td>
  <td>boolean</td>
  <td>Indicates if this item can be used by vegans (1 = CANNOT be used by vegans).</td>
  <td>meat="1"</td>
 </tr>
 <tr>
  <td align="center">
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/food.png|alt=food]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/weapons.png|alt=weapons]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/armor.png|alt=armor]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/ranged.png|alt=ranged]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/potions.png|alt=potions]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/traps.png|alt=traps]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/reagent.png|alt=reagent]]
  </td>
  <td>effect</td>
  <td>string</td>
  <td>What spell to cast on the player when he eats this item.</td>
  <td>effect="Lingering Weakness"</td>
 </tr>
 <tr>
  <th align="center" colspan="5">&lt;description&gt;</th>
 </tr>
 <tr>
  <td align="center">
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/food.png|alt=food]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/weapons.png|alt=weapons]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/armor.png|alt=armor]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/ranged.png|alt=ranged]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/potions.png|alt=potions]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/traps.png|alt=traps]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/reagent.png|alt=reagent]]
  </td>
  <td>text</td>
  <td>string</td>
  <td>The funny but needed description when hovering over an item.</td>
  <td>text="This is what happens when someone leaves the milk out.</td>
 </tr>
 <tr>
  <th align="center" colspan="5">&lt;weapon&gt;</th>
 </tr>
 <tr>
  <td align="center">
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/food.png|alt=food]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/weapons.png|alt=weapons]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/armor.png|alt=armor]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/ranged.png|alt=ranged]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/potions.png|alt=potions]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/traps.png|alt=traps]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/reagent.png|alt=reagent]]
  </td>
  <td><a href="https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Damage-Types">*damagetype*</a></td>
  <td>string</td>
  <td>Insert a *damagetype* for the weapon to deal. Multiple damagetypes can be used.</td>
  <td>voltaic="5" blasting="3"</td>
 </tr>
 <tr>
  <td align="center">
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/food.png|alt=food]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/weapons.png|alt=weapons]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/armor.png|alt=armor]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/ranged.png|alt=ranged]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/potions.png|alt=potions]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/traps.png|alt=traps]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/reagent.png|alt=reagent]]
  </td>
  <td>hit</td>
  <td>string</td>
  <td>Spell casted upon hit with a bolt or thrown weapon.</td>
  <td>hit="Clockwork Drill Hit</td>
 </tr>
 <tr>
  <td align="center">
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/food.png|alt=food]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/weapons.png|alt=weapons]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/armor.png|alt=armor]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/ranged.png|alt=ranged]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/potions.png|alt=potions]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/traps.png|alt=traps]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/reagent.png|alt=reagent]]
  </td>
  <td>thrown</td>
  <td>string</td>
  <td>Graphic to show up following the thrown weapon when it's airborne.</td>
  <td>thrown="items/thrown_grenade.png"</td>
 </tr>
 <tr>
  <td align="center">
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/food.png|alt=food]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/weapons.png|alt=weapons]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/armor.png|alt=armor]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/ranged.png|alt=ranged]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/potions.png|alt=potions]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/traps.png|alt=traps]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/reagent.png|alt=reagent]]
  </td>
  <td>canTargetFloor</td>
  <td>boolean</td>
  <td>Whether the thrown weapon or bolt can target the floor.</td>
  <td>canTargetFloor="1"</td>
 </tr>
 <tr>
  <th align="center" colspan="5">&lt;artifact&gt;</th>
 </tr>
 <tr>
  <td align="center">
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/food.png|alt=food]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/weapons.png|alt=weapons]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/armor.png|alt=armor]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/ranged.png|alt=ranged]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/potions.png|alt=potions]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/traps.png|alt=traps]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/reagent.png|alt=reagent]]
  </td>
  <td>quality</td>
  <td>value</td>
  <td>How many random bonuses generate on a weapon.</td>
  <td>quality="2"</td>
 </tr>
 <tr>
  <th align="center" colspan="5">&lt;armour&gt;</th>
 </tr>
 <tr>
  <td align="center">
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/food.png|alt=food]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/weapons.png|alt=weapons]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/armor.png|alt=armor]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/ranged.png|alt=ranged]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/potions.png|alt=potions]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/traps.png|alt=traps]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/reagent.png|alt=reagent]]
  </td>
  <td>level</td>
  <td>ROTDG enabled: 0 - 15<br/>No ROTDG: 0 - 10</td>
  <td>What floor the armour appears on.</td>
  <td>level="4"</td>
 </tr>
 <tr>
  <td align="center">
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/food.png|alt=food]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/weapons.png|alt=weapons]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/armor.png|alt=armor]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/ranged.png|alt=ranged]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/potions.png|alt=potions]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/traps.png|alt=traps]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/reagent.png|alt=reagent]]
  </td>
  <td><a href="https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Item-Types">type</a></td>
  <td>string</td>
  <td>What bodypart the armour fits on.</td>
  <td>type="neck"</td>
 </tr>
 <tr>
  <td align="center">
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/food.png|alt=food]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/weapons.png|alt=weapons]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/armor.png|alt=armor]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/ranged.png|alt=ranged]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/potions.png|alt=potions]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/traps.png|alt=traps]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/reagent.png|alt=reagent]]
  </td>
  <td>randoms</td>
  <td>boolean</td>
  <td>Function unclear...</td>
  <td>randoms="1"</td>
 </tr>
 <tr>
  <th align="center" colspan="5"><a href="https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Buffs#primary-buff">&lt;primarybuff&gt;</a></th>
 </tr>
 <tr>
  <td align="center">
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/food.png|alt=food]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/weapons.png|alt=weapons]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/armor.png|alt=armor]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/ranged.png|alt=ranged]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/potions.png|alt=potions]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/traps.png|alt=traps]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/reagent.png|alt=reagent]]
  </td>
  <td><a href="https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Player-Statistics#primary-statistics">id</a></td>
  <td>0 - 5</td>
  <td>Specific primary buff change on the item</td>
  <td>id="0"</td>
 </tr>
 <tr>
  <td align="center">
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/food.png|alt=food]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/weapons.png|alt=weapons]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/armor.png|alt=armor]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/ranged.png|alt=ranged]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/potions.png|alt=potions]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/traps.png|alt=traps]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/reagent.png|alt=reagent]]
  </td>
  <td>amount</td>
  <td>value</td>
  <td>Amount of that buff to add or remove.</td>
  <td>amount="-3"</td>
 </tr>
 <tr>
  <th align="center" colspan="5"><a href="https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Buffs#secondary-buff">&lt;secondarybuff&gt;</a></th>
 </tr>
 <tr>
  <td align="center">
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/food.png|alt=food]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/weapons.png|alt=weapons]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/armor.png|alt=armor]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/ranged.png|alt=ranged]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/potions.png|alt=potions]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/traps.png|alt=traps]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/reagent.png|alt=reagent]]
  </td>
  <td><a href="https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Player-Statistics#secondary-stats">id</a></td>
  <td>0 - 23</td>
  <td>Specific secondary buff change on the item.</td>
  <td>id="12"</td>
 </tr>
 <tr>
  <td align="center">
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/food.png|alt=food]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/weapons.png|alt=weapons]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/armor.png|alt=armor]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/ranged.png|alt=ranged]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/potions.png|alt=potions]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/traps.png|alt=traps]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/reagent.png|alt=reagent]]
  </td>
  <td>amount</td>
  <td>-inf - inf</td>
  <td>Amount of that buff to add or remove</td>
  <td>amount="4"</td>
 </tr>
 <tr>
  <th align="center" colspan="5"><a href="https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Buffs#resist-buff">&lt;resistbuff&gt;</a></th>
 </tr>
 <tr>
  <td align="center">
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/food.png|alt=food]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/weapons.png|alt=weapons]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/armor.png|alt=armor]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/ranged.png|alt=ranged]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/potions.png|alt=potions]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/traps.png|alt=traps]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/reagent.png|alt=reagent]]
  </td>
  <td><a href="https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Damage-Types">*damagetype*</a></td>
  <td>value</td>
  <td>What damagetype the armour or weapon does or doesn't resist. Can have multiple in one tag.</td>
  <td>blasting="-4"</td>
 </tr>
 <tr>
  <th align="center" colspan="5"><a href="https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Buffs#damage-buff">&lt;damagebuff&gt;</a></th>
 </tr>
 <tr>
  <td align="center">
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/food.png|alt=food]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/weapons.png|alt=weapons]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/armor.png|alt=armor]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/ranged.png|alt=ranged]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/potions.png|alt=potions]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/traps.png|alt=traps]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/reagent.png|alt=reagent]]
  </td>
  <td><a href="https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Damage-Types">*damagetype*</a></td>
  <td>value</td>
  <td>What damagetype the armour does or doesn't boost. Can have multiple in one tag.</td>
  <td>conflagratory="7"</td>
 </tr>
 <tr>
  <th align="center" colspan="5"><a href="https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Buffs#hit-buffs">&lt;targetHitEffectBuff&gt;</a></th>
 </tr>
 <tr>
  <td align="center">
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/food.png|alt=food]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/weapons.png|alt=weapons]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/armor.png|alt=armor]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/ranged.png|alt=ranged]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/potions.png|alt=potions]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/traps.png|alt=traps]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/reagent.png|alt=reagent]]
  </td>
  <td>percentage</td>
  <td>0 - 100</td>
  <td>Percentage the item will actually cast a spell</td>
  <td>percentage="50"</td>
 </tr>
 <tr>
  <td align="center">
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/food.png|alt=food]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/weapons.png|alt=weapons]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/armor.png|alt=armor]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/ranged.png|alt=ranged]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/potions.png|alt=potions]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/traps.png|alt=traps]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/reagent.png|alt=reagent]]
  </td>
  <td>name</td>
  <td>string</td>
  <td>The spell cast upon hitting an enemy.</td>
  <td>name="Rockburst"</td>
 </tr>
 <tr>
  <th align="center" colspan="5"><a href="https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Buffs#hit-buffs">&lt;playerHitEffectBuff&gt;</a></th>
 </tr>
 <tr>
  <td align="center">
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/food.png|alt=food]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/weapons.png|alt=weapons]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/armor.png|alt=armor]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/ranged.png|alt=ranged]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/potions.png|alt=potions]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/traps.png|alt=traps]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/reagent.png|alt=reagent]]
  </td>
  <td>percentage</td>
  <td>0 - 100</td>
  <td>Percentage the item will actually cast a spell.</td>
  <td>percentage="35"</td>
 </tr>
 <tr>
  <td align="center">
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/food.png|alt=food]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/weapons.png|alt=weapons]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/armor.png|alt=armor]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/ranged.png|alt=ranged]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/potions.png|alt=potions]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/traps.png|alt=traps]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/reagent.png|alt=reagent]]
  </td>
  <td>name</td>
  <td>string</td>
  <td>The spell to cast upon getting hit.</td>
  <td>name="Defend"</td>
 </tr>
 <tr>
  <th align="center" colspan="5">&lt;potion&gt;</th>
 </tr>
 <tr>
  <td align="center">
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/food.png|alt=food]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/weapons.png|alt=weapons]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/armor.png|alt=armor]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/ranged.png|alt=ranged]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/potions.png|alt=potions]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/traps.png|alt=traps]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/reagent.png|alt=reagent]]
  </td>
  <td>spell</td>
  <td>string</td>
  <td>What spell to cast upon drinking the potion.</td>
  <td>spell="Medium Regen"</td>
 </tr>
 <tr>
  <th align="center" colspan="5">&lt;wand&gt;</th>
 </tr>
 <tr>
  <td align="center">
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/food.png|alt=food]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/weapons.png|alt=weapons]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/armor.png|alt=armor]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/ranged.png|alt=ranged]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/potions.png|alt=potions]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/traps.png|alt=traps]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/reagent.png|alt=reagent]]
  </td>
  <td>spell</td>
  <td>string</td>
  <td>What spell to cast upon using the wand.</td>
  <td>spell="Voltaic Empowerment"</td>
 </tr>
 <tr>
  <td align="center">
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/food.png|alt=food]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/weapons.png|alt=weapons]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/armor.png|alt=armor]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/ranged.png|alt=ranged]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/potions.png|alt=potions]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/traps.png|alt=traps]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/reagent.png|alt=reagent]]
  </td>
  <td>mincharge</td>
  <td>value</td>
  <td>The smallest charge a wand can have.</td>
  <td>mincharge="5"</td>
 </tr>
 <tr>
  <td align="center">
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/food.png|alt=food]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/weapons.png|alt=weapons]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/armor.png|alt=armor]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/ranged.png|alt=ranged]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/potions.png|alt=potions]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/traps.png|alt=traps]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/reagent.png|alt=reagent]]
  </td>
  <td>maxcharge</td>
  <td>value</td>
  <td>The biggest charge a wand can have.</td>
  <td>maxcharge="6"</td>
 </tr>
 <tr>
  <th align="center" colspan="5">&lt;trap&gt;</th>
 </tr>
 <tr>
  <td align="center">
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/food.png|alt=food]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/weapons.png|alt=weapons]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/armor.png|alt=armor]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/ranged.png|alt=ranged]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/potions.png|alt=potions]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/traps.png|alt=traps]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/reagent.png|alt=reagent]]
  </td>
  <td>trigger</td>
  <td>"once"/"always"</td>
  <td>How many times the trap can trigger</td>
  <td>trigger="Once"</td>
 </tr>
 <tr>
  <td align="center">
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/food.png|alt=food]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/weapons.png|alt=weapons]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/armor.png|alt=armor]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/ranged.png|alt=ranged]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/potions.png|alt=potions]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/traps.png|alt=traps]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/reagent.png|alt=reagent]]
  </td>
  <td>casts</td>
  <td>string</td>
  <td>What spell to cast upon walking over the trap.</td>
  <td>casts="Makeshift Bomb Center"</td>
 </tr>
 <tr>
  <td align="center">
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/food.png|alt=food]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/weapons.png|alt=weapons]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/armor.png|alt=armor]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/ranged.png|alt=ranged]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/potions.png|alt=potions]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/traps.png|alt=traps]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/reagent.png|alt=reagent]]
  </td>
  <td>level</td>
  <td>ROTDG enabled: 0 - 15<br/>No ROTDG: 0 - 10</td>
  <td>What level it appears on mainly, and how hard it is to disarm.</td>
  <td>level="7"</td>
 </tr>
 <tr>
  <td align="center">
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/food.png|alt=food]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/weapons.png|alt=weapons]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/armor.png|alt=armor]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/ranged.png|alt=ranged]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/potions.png|alt=potions]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/traps.png|alt=traps]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/reagent.png|alt=reagent]]
  </td>
  <td>origin</td>
  <td>path</td>
  <td>Path to the trap image (for gargoyles etc.)</td>
  <td>origin="dungeon/trap_wall_gargoyle0.png"</td>
 </tr>
 <tr>
  <td align="center">
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/food.png|alt=food]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/weapons.png|alt=weapons]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/armor.png|alt=armor]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/ranged.png|alt=ranged]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/potions.png|alt=potions]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/traps.png|alt=traps]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/reagent.png|alt=reagent]]
  </td>
  <td>originFacing</td>
  <td>"South"<br/>"East"<br/>"West"</td>
  <td>Must be South if originMount is Wall and East/West when Floor.</td>
  <td>originFacing="South"</td>
 </tr>
 <tr>
  <td align="center">
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/food.png|alt=food]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/weapons.png|alt=weapons]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/armor.png|alt=armor]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/ranged.png|alt=ranged]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/potions.png|alt=potions]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/traps.png|alt=traps]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/reagent.png|alt=reagent]]
  </td>
  <td>originMount</td>
  <td>"Wall"<br/>"Floor"</td>
  <td>Must be Wall if originFacing is South or Floor if East or West.</td>
  <td>originMount="Wall"</td>
 </tr>
 <tr>
  <td align="center">
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/food.png|alt=food]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/weapons.png|alt=weapons]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/armor.png|alt=armor]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/ranged.png|alt=ranged]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/potions.png|alt=potions]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/traps.png|alt=traps]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/reagent.png|alt=reagent]]
  </td>
  <td>targetIsCaster</td>
  <td>boolean</td>
  <td>Function unclear...</td>
  <td>targetIsCaster="1"</td>
 </tr>
 <tr>
  <th align="center" colspan="5">&lt;gem&gt;</th>
 </tr>
 <tr>
  <th align="center" colspan="5">This tag is needed to indicate gems for the core "Transmute Gem" spell.</th>
 </tr>
 <tr>
  <td align="center">
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/food.png|alt=food]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/weapons.png|alt=weapons]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/armor.png|alt=armor]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/ranged.png|alt=ranged]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/potions.png|alt=potions]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/traps.png|alt=traps]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/reagent.png|alt=reagent]]
  </td>
  <td>value</td>
  <td>value</td>
  <td>Function unclear...</td>
  <td>value="1000"</td>
 </tr>
 <tr>
  <td align="center">
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/food.png|alt=food]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/weapons.png|alt=weapons]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/armor.png|alt=armor]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/ranged.png|alt=ranged]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/potions.png|alt=potions]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/traps.png|alt=traps]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/reagent.png|alt=reagent]]
  </td>
  <td>worthless</td>
  <td>string</td>
  <td>Function unclear...</td>
  <td>worthless="worthless plastic triangle"</td>
 </tr>
 <tr>
  <th align="center" colspan="5">&lt;mushroom&gt;</th>
 </tr>
 <tr>
  <th align="center" colspan="5">This tag is needed to indicate mushrooms, so it can grow when planted on a "Patch of Dirt"</th>
 </tr>
 <tr>
  <td align="center">
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/food.png|alt=food]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/weapons.png|alt=weapons]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/armor.png|alt=armor]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/ranged.png|alt=ranged]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/potions.png|alt=potions]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/traps.png|alt=traps]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/reagent.png|alt=reagent]]
  </td>
  <td>value</td>
  <td>value</td>
  <td>Function unclear...</td>
  <td>value="1000"</td>
 </tr>
 <tr>
  <td align="center">
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/food.png|alt=food]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/weapons.png|alt=weapons]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/armor.png|alt=armor]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/ranged.png|alt=ranged]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/potions.png|alt=potions]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/traps.png|alt=traps]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/reagent.png|alt=reagent]]
  </td>
  <td>worthless</td>
  <td>string</td>
  <td>Function unclear...</td>
  <td>worhthless="an intriguing and potentially dangerous mushroom"</td>
 </tr>
 <tr>
  <th align="center" colspan="5">&lt;casts&gt;</th>
 </tr>
 <tr>
  <td align="center">
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/food.png|alt=food]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/weapons.png|alt=weapons]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/armor.png|alt=armor]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/ranged.png|alt=ranged]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/potions.png|alt=potions]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/bnw/traps.png|alt=traps]]<br/>
[[https://github.com/dredmor-com/dungeons-of-dredmor/blob/main/Icons/Item%20Types/color/reagent.png|alt=reagent]]
  </td>
  <td>spell</td>
  <td>string</td>
  <td>What spell to cast upon eating this mushroom.</td>
  <td>casts="Regal Vim"</td>
 </tr>
</table>

## Power Tag
<table>
 <tr>
  <th align="center" colspan="4">&lt;power&gt;</th>
 </tr>
 <tr>
  <th align="center">Name</th>
  <th align="center">Input</th>
  <th align="center">Description</th>
  <th align="center">Example</th>
 </tr>
 <tr>
  <td>name</td>
  <td>string</td>
  <td>The <a href="https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Encrust-System-Reference">power name</a> (encrustDB-xml =&gt; &lt;power name='name'&gt;) of this power</td>
  <td>name="Rockburst"</td>
 </tr>
 <tr>
  <td>description</td>
  <td>string</td>
  <td>What description will be ADDED to your item, when it has this power.</td>
  <td>description="pounds your enemies with rocks."</td>
 </tr>
 <tr>
  <td>spell</td>
  <td>string</td>
  <td>What spell will be cast upon attacking or getting attacked while this weapon or armour is equipped.</td>
  <td>spell="Rockburst"</td>
 </tr>
</table>

## See Also:
[Item Tutorial](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Item-Creation-Tutorial)

[Item Types](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Item-Types)

[Damage](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Damage-Types)