# Rank setup

**On this page, you can see/learn how to add a rank to theRankShop.**

### Add a rank
1. Go to the plugin_data folder of theRankShop. (`plugin_data/theRankShop`)
2. Open `ranks.yml` in a file editor.
3. Look at the example, then add a rank like that:
```yaml
Master:
  uiTitle: "{rank} Rank{line}Price: {price}"
  desc: "A very cool and fresh rank."
  price: 300
```
In this example the rank-name is `Master`, the uiTitle (aka FormTitle) is `{rank} Rank{line}Price: {price}` (output: `Master Rank\nPrice: 300`, don't write that in your setup file), the description is `A very cool and fresh rank.` and the price is `300`.

I hope that this page can help you :)

Enjoy theRankShop!