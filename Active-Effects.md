> **Note:** This page assumes deep familiarity with FoundryVTT and the Zweihänder Grim & Perilous RPG system.

Active Effects (AEs) are a type of embedded `Document` that can modify an `Actor`'s data during their data preparation step, which takes place whenever an `Actor` is updated for any reason. Foundry provides basic functionality in this regard out-of-the-box, but the Zweihänder Grim & Perilous RPG system expands upon this functionality to provide a broader coverage of possible modifications.

### Basics

When you create a new Active Effect you will be presented with a new application, which has 3 tabs: Details, Duration, and Changes. 

#### Details

This tab contains information such as the Active Effect's description, whether it is currently suspended or not (i.e. disabled), and other minor configuration options.

#### Duration

This tab contains information about the Active Effect's duration and configuration options for its expiration.

#### Changes

This tab contains configuration options for the modifiers this Active Effect is responsible for. When you add a new change, you are presented with 3 new input options: Attribute Key, Type, and Value.

<img width="593" height="307" alt="image" src="https://github.com/user-attachments/assets/ccf054f0-a44a-4d9c-b1bb-dd4a5ecba924" />

* **Attribute Key** - this field points the Active Effect to the attribute that is to be modified. This is done through a *schema path*; for example, if we want to modify the Brawn Primary Attribute, we would need to point the Active Effect to `system.stats.primaryAttributes.brawn.value`. For ease of use, the Attribute Key field is, by default, a dropdown where you can select predefined user-friendly options that automatically point the Active Effect to the correct path internally; if you are an advanced user, you can disable this by toggling **Advanced Mode**, allowing you to manually type in Attribute Key paths.

* **Type** - this field instructs the Active Effect *how* to apply the change, e.g. add, subtract, override, etc... The **Custom** type is **not** used in the Zweihänder Grim & Perilous RPG system.

* **Value** - this field tells the Active Effect the value of the modifier to be applied. Typically these will have numeric values, e.g. `-10`, but there may be instances where this will be a string, e.g. a magical weapon allowing you to Parry with Incantation as long as you wield it.

The following table covers common Attribute Key paths:

<table>
  <th>Attribute Key</th>
  <th>Target</th>
  <tr>
    <td>system.stats.primaryAttributes.*.value</td>
    <td>Value of the * Primary Attribute, e.g. willpower</td>
  </tr>
  <tr>
    <td>system.stats.primaryAttributes.*.bonus</td>
    <td>Value of the * Primary Attribute Bonus, e.g. willpower</td>
  </tr>
  <tr>
    <td>system.stats.secondaryAttributes.*.value</td>
    <td>Value of the * Secondary Attribute, e.g. damageThreshold</td>
  </tr>
</table>

### Advanced Attribute Key Syntax

Zweihänder is a complex system and the default Foundry implementation is not enough to cover the breadth of conditions that apply to a Character. As such, special syntax was introduced for Attribute Keys that will allow you to create much more granular Active Effects, e.g. modify a specific Skill Test. **This functionality requires enabling Advanced Mode; disabling Advanced Mode may result in loss of Attribute Keys.**

For example, let's take a look at the Human Ancestral Trait, Manifest Destiny:

> When using a Skill you do not possess Skill Ranks in, add a +5 Base Chance.

This could be implemented as an Active Effect by navigating to the Effects tab on the Manifest Destiny `Item`, and creating a new Active Effect. Then, in the Active Effect application we navigate to the Changes tab, enable Advanced Mode, and create the following change:

<img width="591" height="302" alt="image" src="https://github.com/user-attachments/assets/db4dcc02-2253-4a7b-a350-5a141c5097bb" />

We're done! When performing a Skill Test we do not possess Skill Ranks in, we will be presented with the following dialog:

<img width="648" height="298" alt="image" src="https://github.com/user-attachments/assets/57641c05-9de4-4224-bdad-15e40ecd1a38" />

The tooltip is generated from the Active Effect's description. Simply select the relevant modifier to apply it, and press Roll.

The following table covers currently supported syntax:

<table>
  <th>Attribute Key</th>
  <th>Target</th>
  <th>Notes</th>
  <tr>
    <td>skill.*</td>
    <td>Base Chance for the * skill</td>
    <td>The Attribute Key must be devoid of whitespaces or special characters, e.g. skill.handleAnimal</td>
  </tr>
  <tr>
    <td>skill.all</td>
    <td>Base Chance for all skills</td>
    <td>-</td>
  </tr>
  <tr>
    <td>skill.ranked</td>
    <td>Base Chance for skills in which the Actor has at least 1 Skill Rank</td>
    <td>-</td>
  </tr>
  <tr>
    <td>skill.unranked</td>
    <td>Base Chance for skills in which the Actor has 0 Skill Ranks</td>
    <td>-</td>
  </tr>
  <tr>
    <td>weapon.*</td>
    <td>Base Chance for the * skill, weapon rolls only</td>
    <td>The Attribute Key must be devoid of whitespaces or special characters, e.g. weapon.martialMelee</td>
  </tr>
  <tr>
    <td>weapon.all</td>
    <td>Base Chance for all skills, weapon rolls only</td>
    <td>-</td>
  </tr>
  <tr>
    <td>dodge.*</td>
    <td>Base Chance for the * skill, dodge rolls only</td>
    <td>The Attribute Key must be devoid of whitespaces or special characters, e.g. dodge.guile</td>
  </tr>
  <tr>
    <td>dodge.all</td>
    <td>Base Chance for all skills, dodge rolls only</td>
    <td>-</td>
  </tr>
  <tr>
    <td>parry.*</td>
    <td>Base Chance for the * skill, parry rolls only</td>
    <td>The Attribute Key must be devoid of whitespaces or special characters, e.g. parry.martialmelee</td>
  </tr>
  <tr>
    <td>parry.all</td>
    <td>Base Chance for all skills, parry rolls only</td>
    <td>-</td>
  </tr>
  <tr>
    <td>madness.*</td>
    <td>Base Chance for the * skill, madness rolls only</td>
    <td>The Attribute Key must be devoid of whitespaces or special characters, e.g. madness.resolve</td>
  </tr>
  <tr>
    <td>madness.all</td>
    <td>Base Chance for all skills, madness rolls only</td>
    <td>-</td>
  </tr>
</table>