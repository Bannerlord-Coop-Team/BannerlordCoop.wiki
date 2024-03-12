The `IAutoSync` interface currently only provides functionality to automatically sync **property setters**.

`AutoSync` will create a handler, internal messages, a network message, and a patch for the provided property's setter.

For example the following

![image](https://github.com/Bannerlord-Coop-Team/BannerlordCoop/assets/15619189/48f5f821-8e8f-46cd-8d73-4c2547755aea)

# Example Usage
```CS
// TODO rename
public class HeroDataHandler : IHandler
{
    public HeroDataHandler(IAutoSync autoSync)
    {
        // Copy and paste the following line for each property you need to sync
        autoSync.SyncProperty<Hero>(AccessTools.Property(typeof(Hero), nameof(Hero.Build)), GetHeroId);
    }

    public static string GetHeroId(Hero hero)
    {
        return hero.StringId;
    }

    public void Dispose()
    {
    }
}
```