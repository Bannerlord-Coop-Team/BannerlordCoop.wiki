# Example
```CS
internal class HeroDataHandler : IHandler
{
    public HeroDataHandler(IAutoSync autoSync)
    {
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