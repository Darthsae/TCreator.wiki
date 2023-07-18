# TCreator wiki
## Items
### USESTYLE
The useStyle is a variable that is obtained from the `ACTIVE` state. Here's the corresponding code snippet:

```python
replaces['<USESTYLE>'] = "useStyle.get(ACTIVE)"
```

### USETIME
The useTime is a variable converted to a string obtained from some source (not specified in the code snippet). Here's the corresponding code snippet:

```python
replaces['<USETIME>'] = "str(useTime.get())"
```

### USEANIMATION
The useAnimation is a variable converted to a string obtained from some source (not specified in the code snippet). Here's the corresponding code snippet:

```python
replaces['<USEANIMATION>'] = "str(useAnimation.get())"
```

### AUTOREUSE
The autoReuse is a variable converted to a lowercase string obtained from some source (not specified in the code snippet). Here's the corresponding code snippet:

```python
replaces['<AUTOREUSE>'] = "str(autoReuse.get()).lower()"
```

### DAMAGETYPE
The damageType is a variable obtained from the `ACTIVE` state. Here's the corresponding code snippet:

```python
replaces['<DAMAGETYPE>'] = "damageType.get(ACTIVE)"
```

### DAMAGE
The damage is a variable converted to a string obtained from some source (not specified in the code snippet). Here's the corresponding code snippet:

```python
replaces['<DAMAGE>'] = "str(damage.get())"
```

### KNOCKBACK
The knockback is a variable converted to a string obtained from some source (not specified in the code snippet). Here's the corresponding code snippet:

```python
replaces['<KNOCKBACK>'] = "str(knockback.get())"
```

### CRIT
The crit is a variable converted to a string obtained from some source (not specified in the code snippet). Here's the corresponding code snippet:

```python
replaces['<CRIT>'] = "str(crit.get())"
```

### GOLDCOST
The goldcost is a variable converted to a string obtained from some source (not specified in the code snippet). Here's the corresponding code snippet:

```python
replaces['<GOLDCOST>'] = "str(goldcost.get())"
```

### RARITY
The rarity is a variable obtained from the `ACTIVE` state. Here's the corresponding code snippet:

```python
replaces['<RARITY>'] = "rarity.get(ACTIVE)"
```

### SOUND
The sound is a variable obtained from the `ACTIVE` state. Here's the corresponding code snippet:

```python
replaces['<SOUND>'] = "sound.get(ACTIVE)"
```

### AXE
The axe is a variable converted to a string obtained from some source (not specified in the code snippet). Here's the corresponding code snippet:

```python
replaces['<AXE>'] = "str(axe.get())"
```

### HAMMER
The hammer is a variable converted to a string obtained from some source (not specified in the code snippet). Here's the corresponding code snippet:

```python
replaces['<HAMMER>'] = "str(hammer.get())"
```

### PICK
The pick is a variable converted to a string obtained from some source (not specified in the code snippet). Here's the corresponding code snippet:

```python
replaces['<PICK>'] = "str(pick.get())"
```

### TILEBOOST
The tileBoost is a variable converted to a string obtained from some source (not specified in the code snippet). Here's the corresponding code snippet:

```python
replaces['<TILEBOOST>'] = "str(tileBoost.get())"
```

### CHANNEL
The channel is a variable converted to a lowercase string obtained from some source (not specified in the code snippet). Here's the corresponding code snippet:

```python
replaces['<CHANNEL>'] = "str(channel.get()).lower()"
```

### NOMELEE
The noMelee is a variable converted to a lowercase string obtained from some source (not specified in the code snippet). Here's the corresponding code snippet:

```python
replaces['<NOMELEE>'] = "str(noMelee.get()).lower()"
```

### NOUSEGRAPHIC
The noUseGraphic is a variable converted to a lowercase string obtained from some source (not specified in the code snippet). Here's the corresponding code snippet:

```python
replaces['<NOUSEGRAPHIC>'] = "str(noUseGraphic.get()).lower()"
```

### tile
The tile is a variable obtained from the `doTile.get()` method. Here's the corresponding code snippet:

```python
replaces['tile'] = "doTile.get()"
```