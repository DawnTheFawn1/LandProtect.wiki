## Configs
config.conf
<br>
worlds.conf

# World Config
Each world that gets loaded in your server there will be a new config section added for that world where you can customize various things. The UUID of the world will be the base node for editing for that world, there is a comment for telling you the name of that world. The value <code>ClaimingEnabled</code> is for whether claiming is allowed in this world, if set to false only admin claims will be allowed in that world. Next is the property <code>Riding</code>, you can set riding allowed separately for each admin claims and player claims with the values <code>EnabledInAdminClaims</code> and <code>EnabledInPlayerClaims</code>. The last value <code>UnallowedEntities</code> is a list of the entities that are not allowed to be ridden in the type of claims that you set to false.

Example 

```
Worlds {
    # Name of this world is: world
    "7412c286-3b1c-11e6-ac61-9e71128cae77" {
        ClaimingEnabled=true
        Riding {
            EnabledInAdminClaims=false
            EnabledInPlayerClaims=true
            UnallowedEntities=[
                "minecraft:boat"
            ]
        }
    }
}
```