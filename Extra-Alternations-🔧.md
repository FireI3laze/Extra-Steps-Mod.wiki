## Datapack driven Recipes
I am happy to provide Modpack Developers access to all newly added procedures by this mod, including:

- Lye Water
- Scraping
- Washing
- Drying
- Brushing
- Compressing

If you don't know what the above mentioned procedures do, feel free to check out the other categories of this wiki

Note: The following guide assumes the installation and a basic understanding of [KubeJS](https://modrinth.com/mod/kubejs).

## Adding Recipes

In the following I will provide some example code that uses Dirt as Ingredient and Diamond as Result

### Lye Water
- This recipe allows you to add an ingredient that turns the Water in the cauldron to Lye Water
- Result is in fact irrelevant, but has to be set
- Requires no time but has to be set nevertheless. Value won't change anything

Note: A game restart is required

```
// Add Lye Water Ingredient
    event.custom({
        type: 'extra_steps:processing',
        mode: 'lye_water',
        ingredient: { item: 'minecraft:dirt' },
        result: 'minecraft:diamond',
        time: 0
    });
```

### Scraping
- This recipe allows you to add an ingredient and result
- Requires no time but has to be set nevertheless. Value won't change anything

```
// Add new Scraping Recipe (You can set Ingredient and Result)
    event.custom({
        type: 'extra_steps:processing',
        mode: 'scraping',
        ingredient: { item: 'minecraft:dirt' },
        result: 'minecraft:diamond',
        time: 0
    });
```

### Washing
- This recipe allows you to add an ingredient and result
- Requires no time but has to be set nevertheless. Value won't change anything
- While the custom procedures are working, there is no visual transition in the Drying Rack support yet. Stay tuned for updates

```
// Add new Washing Recipe (You can set Ingredient and Result)
    event.custom({
        type: 'extra_steps:processing',
        mode: 'washing',
        ingredient: { item: 'minecraft:dirt' },
        result: 'minecraft:diamond',
        time: 0
    });
```

### Drying
- This recipe allows you to add an ingredient, result and time

```
// Add new Drying Recipe (You can set Ingredient, Result and Time)
    event.custom({
        type: 'extra_steps:processing',
        mode: 'washing',
        ingredient: { item: 'minecraft:dirt' },
        result: 'minecraft:diamond',
        time: 200 // This is the drying time for every default recipe (v1.0.1)
    });
```

### Brushing
- This recipe allows you to add an ingredient, result and time

```
// Add new Brushing Recipe (You can set Ingredient, Result and Time)
    event.custom({
        type: 'extra_steps:processing',
        mode: 'brushing',
        ingredient: { item: 'minecraft:dirt' },
        result: 'minecraft:diamond',
        time: 40 // This is the brushing time for every default recipe (v1.0.1)
    });
```

### Compressing (NOT WORKING YET, STAY TUNED v1.0.1)
- This recipe allows you to add an ingredient and result
- Requires no time but has to be set nevertheless. Value won't change anything

```
// Add new Compressing Recipe (You can set Ingredient and Result)
    event.custom({
        type: 'extra_steps:processing',
        mode: 'brushing',
        ingredient: { item: 'minecraft:dirt' },
        result: 'minecraft:diamond',
        time: 0
    });
```

## Deleting Recipes
This is handled like you'd expect in KubeJS. I'll still provide an example since it may not be clear how to remove the default Lye Water Recipe:

```
// Delete Recipe
    event.remove({output: 'extra_steps:lye_water_bucket'});
```