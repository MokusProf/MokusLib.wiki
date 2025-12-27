# Custom Models
This is mainly for adding an inventory variant for items, but you can implement different models for an item.

Import this:
```
import net.mokus.mokuslib.itemskin.CustomItemModel;
```
## Only Inventory model

The default item.json will be used as the hand model, you need to make an item_inv.json for the inventory model.

To register your inventory model, use this code in your client initializer.
```
MokusLibClientAPI.registerItemModel(Identifier.of(YOURMOD.MOD_ID, "item_inv"));
```

In the Item code, implement CustomItemModel

and you're going to get this
```
@Override
    public int getVariantCount() {
        return 0;
    }
```

By default, it's going to be zero, for only inventory variant that is fine. And you are done!

## More variants

Variants json's work like this:

```
item.json
item_inv.json
item_alt_1.json
item_alt_1_inv.json
item_alt_2.json
item_alt_2_inv.json
```

Registration is simple, just register it in your client initializer like this:

```
MokusLibClientAPI.registerItemModels(
                Identifier.of(YOURMOD.MOD_ID, "item_inv"),
                Identifier.of(YOURMOD.MOD_ID,"item_alt_1"),
                Identifier.of(YOURMOD.MOD_ID,"item_alt_1_inv")
                Identifier.of(YOURMOD.MOD_ID,"item_alt_2"),
                Identifier.of(YOURMOD.MOD_ID,"item_alt_2_inv")
        );
```

In the Item code, implement CustomItemModel, and you're going to get this
```
@Override
    public int getVariantCount() {
        return 2;
    }
```

In this example, there are 3 models (counting the default one).

You can have as many as you want, and you can change your Models by changing the ItemComponent: MokusLibItemComponents.MOKUS_SKIN_DATA;


## You can use multiple variables to say when to use certain models, like:

```
default boolean onlyOneInventoryModel() {
        return false;
    }
```  

By default, this is false, but by turning it to true, your item will only have one inventory model regardless of what the MokusLibItemComponents.MOKUS_SKIN_DATA has in.  


```
default boolean hasInventoryModel() {
        return true;
    }
```  

Here you can disable the inventory model, so the item uses the hand model. This is here so when using 16x16 textures you don't need to also make an inventory variant. By default this is set to true.


# Examples

## Inventory Only Item code

```
public class SkinTestItem extends SwordItem implements CustomItemModel {

    public SkinTestItem(ToolMaterial toolMaterial, Settings settings) {
        super(toolMaterial, settings);
    }


    @Override
    public int getVariantCount() {
        return 0;
    } 
}
```
## Variants Code with click on the item to switch models
```
public class SkinTestItem extends SwordItem implements CustomItemModel {

    public SkinTestItem(ToolMaterial toolMaterial, Settings settings) {
        super(toolMaterial, settings);
    }
    
    @Override
    public int getVariantCount() {
        return 2;
    }

    @Override
    public boolean onClicked(ItemStack stack, ItemStack otherStack, Slot slot, ClickType clickType, PlayerEntity player, StackReference cursorStackReference) {
        if (clickType != ClickType.RIGHT) {
            return false;
        }

        int skin_current = stack.getOrDefault(MokusLibItemComponents.MOKUS_SKIN_DATA,0);
        stack.set(MokusLibItemComponents.MOKUS_SKIN_DATA, (skin_current + 1) % 3);

        slot.markDirty();
        return true;
    }

    @Override
    public void appendTooltip(ItemStack stack, TooltipContext context, List<Text> tooltip, TooltipType type) {
        int variant = stack.getOrDefault(MokusLibItemComponents.MOKUS_SKIN_DATA,0);

        String variantName;
        int color = switch (variant) {
            case 1 -> {
                variantName = "Angel";
                yield 0xEFBF04;
            }
            case 2 -> {
                variantName = "ERROR";
                yield 0x702963;
            }
            default -> {
                variantName = "Vendetta";
                yield 0x800020;
            }
        };

        tooltip.add(Text.literal("Skin: ").formatted(Formatting.GRAY)
                .append(Text.literal(variantName).setStyle(Style.EMPTY.withColor(color))));
    }
}
```