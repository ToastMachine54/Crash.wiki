---- Minecraft Crash Report ----

WARNING: coremods are present:
  Do not report to Forge! (If you haven't disabled the FoamFix coremod, try disabling it in the config! Note that this bit of text will still appear.) (foamfix-0.10.5-1.12.2.jar)
  AppleCore (AppleCore-mc1.12.2-3.2.0.jar)
  ForgelinPlugin (Forgelin-1.8.4.jar)
  Inventory Tweaks Coremod (InventoryTweaks-1.64+dev.146.jar)
  LoadingPlugin (ResourceLoader-MC1.12.1-1.5.3.jar)
  CTMCorePlugin (CTM-MC1.12.2-0.3.3.22.jar)
Contact their authors BEFORE contacting forge

// You should try our sister game, Minceraft!

Time: 06.10.2019 18:57
Description: Exception in server tick loop

net.minecraftforge.fml.common.LoaderExceptionModCrash: Caught exception from Calculator (calculator)
Caused by: java.lang.IllegalArgumentException: Block: class sonar.calculator.mod.common.block.machines.AdvancedPowerCube has property: north with invalidly named value: ınput
	at net.minecraft.block.state.BlockStateContainer.func_185919_a(BlockStateContainer.java:117)
	at net.minecraft.block.state.BlockStateContainer.<init>(BlockStateContainer.java:77)
	at net.minecraft.block.state.BlockStateContainer.<init>(BlockStateContainer.java:62)
	at sonar.core.common.block.SonarSidedBlock.func_180661_e(SonarSidedBlock.java:64)
	at net.minecraft.block.Block.<init>(Block.java:234)
	at sonar.core.common.block.SonarBlock.<init>(SonarBlock.java:45)
	at sonar.core.common.block.SonarBlockContainer.<init>(SonarBlockContainer.java:28)
	at sonar.core.common.block.SonarSidedBlock.<init>(SonarSidedBlock.java:35)
	at sonar.core.common.block.SonarSidedBlock.<init>(SonarSidedBlock.java:31)
	at sonar.calculator.mod.common.block.machines.AdvancedPowerCube.<init>(AdvancedPowerCube.java:25)
	at sonar.calculator.mod.CalculatorBlocks.registerBlocks(CalculatorBlocks.java:103)
	at sonar.calculator.mod.Calculator.preInit(Calculator.java:69)
	at sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
	at sun.reflect.NativeMethodAccessorImpl.invoke(Unknown Source)
	at sun.reflect.DelegatingMethodAccessorImpl.invoke(Unknown Source)
	at java.lang.reflect.Method.invoke(Unknown Source)
	at net.minecraftforge.fml.common.FMLModContainer.handleModStateEvent(FMLModContainer.java:637)
	at sun.reflect.GeneratedMethodAccessor9.invoke(Unknown Source)
	at sun.reflect.DelegatingMethodAccessorImpl.invoke(Unknown Source)
	at java.lang.reflect.Method.invoke(Unknown Source)
	at com.google.common.eventbus.Subscriber.invokeSubscriberMethod(Subscriber.java:91)
	at com.google.common.eventbus.Subscriber$SynchronizedSubscriber.invokeSubscriberMethod(Subscriber.java:150)
	at com.google.common.eventbus.Subscriber$1.run(Subscriber.java:76)
	at com.google.common.util.concurrent.MoreExecutors$DirectExecutor.execute(MoreExecutors.java:399)
	at com.google.common.eventbus.Subscriber.dispatchEvent(Subscriber.java:71)
	at com.google.common.eventbus.Dispatcher$PerThreadQueuedDispatcher.dispatch(Dispatcher.java:116)
	at com.google.common.eventbus.EventBus.post(EventBus.java:217)
	at net.minecraftforge.fml.common.LoadController.sendEventToModContainer(LoadController.java:219)
	at net.minecraftforge.fml.common.LoadController.propogateStateMessage(LoadController.java:197)
	at sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
	at sun.reflect.NativeMethodAccessorImpl.invoke(Unknown Source)
	at sun.reflect.DelegatingMethodAccessorImpl.invoke(Unknown Source)
	at java.lang.reflect.Method.invoke(Unknown Source)
	at com.google.common.eventbus.Subscriber.invokeSubscriberMethod(Subscriber.java:91)
	at com.google.common.eventbus.Subscriber$SynchronizedSubscriber.invokeSubscriberMethod(Subscriber.java:150)
	at com.google.common.eventbus.Subscriber$1.run(Subscriber.java:76)
	at com.google.common.util.concurrent.MoreExecutors$DirectExecutor.execute(MoreExecutors.java:399)
	at com.google.common.eventbus.Subscriber.dispatchEvent(Subscriber.java:71)
	at com.google.common.eventbus.Dispatcher$PerThreadQueuedDispatcher.dispatch(Dispatcher.java:116)
	at com.google.common.eventbus.EventBus.post(EventBus.java:217)
	at net.minecraftforge.fml.common.LoadController.distributeStateMessage(LoadController.java:136)
	at net.minecraftforge.fml.common.Loader.preinitializeMods(Loader.java:629)
	at net.minecraftforge.fml.server.FMLServerHandler.beginServerLoading(FMLServerHandler.java:99)
	at net.minecraftforge.fml.common.FMLCommonHandler.onServerStart(FMLCommonHandler.java:333)
	at net.minecraft.server.dedicated.DedicatedServer.func_71197_b(DedicatedServer.java:125)
	at net.minecraft.server.MinecraftServer.run(MinecraftServer.java:486)
	at java.lang.Thread.run(Unknown Source)


A detailed walkthrough of the error, its code path and all known details is as follows:
---------------------------------------------------------------------------------------

-- System Details --
Details:
	Minecraft Version: 1.12.2
	Operating System: Windows 10 (amd64) version 10.0
	Java Version: 1.8.0_201, Oracle Corporation
	Java VM Version: Java HotSpot(TM) 64-Bit Server VM (mixed mode), Oracle Corporation
	Memory: 1839946320 bytes (1754 MB) / 2138701824 bytes (2039 MB) up to 5234491392 bytes (4992 MB)
	JVM Flags: 15 total; -Xmx5G -Xms2G -XX:+AggressiveOpts -XX:ParallelGCThreads=3 -XX:+UseConcMarkSweepGC -XX:+UnlockExperimentalVMOptions -XX:+UseParNewGC -XX:+ExplicitGCInvokesConcurrent -XX:MaxGCPauseMillis=10 -XX:GCPauseIntervalMillis=50 -XX:+UseFastAccessorMethods -XX:+OptimizeStringConcat -XX:NewSize=84m -XX:+UseAdaptiveGCBoundary -XX:NewRatio=3
	IntCache: cache: 0, tcache: 0, allocated: 0, tallocated: 0
	FML: MCP 9.42 Powered by Forge 14.23.5.2847 116 mods loaded, 116 mods active
	States: 'U' = Unloaded 'L' = Loaded 'C' = Constructed 'H' = Pre-initialized 'I' = Initialized 'J' = Post-initialized 'A' = Available 'D' = Disabled 'E' = Errored

	| State | ID                        | Version              | Source                                            | Signature                                |
	|:----- |:------------------------- |:-------------------- |:------------------------------------------------- |:---------------------------------------- |
	| LCH   | minecraft                 | 1.12.2               | minecraft.jar                                     | None                                     |
	| LCH   | mcp                       | 9.42                 | minecraft.jar                                     | None                                     |
	| LCH   | FML                       | 8.0.99.99            | forge-1.12.2-14.23.5.2847-universal.jar           | None                                     |
	| LCH   | forge                     | 14.23.5.2847         | forge-1.12.2-14.23.5.2847-universal.jar           | None                                     |
	| LCH   | foamfixcore               | 7.7.4                | minecraft.jar                                     | None                                     |
	| LCH   | forgelin                  | 1.8.4                | Forgelin-1.8.4.jar                                | None                                     |
	| LCH   | alib                      | 1.0.12               | alib-1.0.12.jar                                   | None                                     |
	| LCH   | crafttweaker              | 4.1.19               | CraftTweaker2-1.12-4.1.19.jar                     | None                                     |
	| LCH   | alchemistry               | 1.0.34               | alchemistry-1.0.35.jar                            | None                                     |
	| LCH   | applecore                 | 3.2.0                | AppleCore-mc1.12.2-3.2.0.jar                      | None                                     |
	| LCH   | mtlib                     | 3.0.6                | MTLib-3.0.6.jar                                   | None                                     |
	| LCH   | modtweaker                | 4.0.17               | modtweaker-4.0.17.jar                             | None                                     |
	| LCH   | jei                       | 4.15.0.289           | jei_1.12.2-4.15.0.289.jar                         | None                                     |
	| LCH   | appleskin                 | 1.0.9                | AppleSkin-mc1.12-1.0.9.jar                        | None                                     |
	| LCH   | architecturecraft         | @VERSION@            | architecturecraft-1.12-3.98.jar                   | None                                     |
	| LCH   | athenaeum                 | 1.12.2-1.17.4        | athenaeum-1.12.2-1.17.4.jar                       | None                                     |
	| LCH   | baubles                   | 1.5.2                | Baubles-1.12-1.5.2.jar                            | None                                     |
	| LCH   | atum                      | 2.0.14               | Atum-1.12.2-2.0.14.jar                            | None                                     |
	| LCH   | badwithernocookiereloaded | 1.12.2-3.3.16        | badwithernocookiereloaded-1.12.2-3.3.16.jar       | None                                     |
	| LCH   | bdsandm                   | 0.0.24               | BarrelsDrumsStorageAndMore-0.0.24.jar             | None                                     |
	| LCH   | base                      | 3.13.0               | base-1.12.2-3.13.0.jar                            | None                                     |
	| LCH   | betterbuilderswands       | 0.13.2               | BetterBuildersWands-1.12.2-0.13.2.271+5997513.jar | None                                     |
	| LCH   | bnbgaminglib              | 2.17.6               | BNBGamingLib-1.12.2-2.17.6.jar                    | None                                     |
	| LCH   | bookshelf                 | 2.3.588              | Bookshelf-1.12.2-2.3.588.jar                      | d476d1b22b218a10d845928d1665d45fce301b27 |
	| LCH   | botania                   | r1.10-362            | Botania r1.10-362.jar                             | None                                     |
	| LCH   | bowinfinityfix            | rv5.1                | BowInfinityFix-1.12.2-rv5.1.jar                   | None                                     |
	| LCH   | buildinggadgets           | 2.7.2                | BuildingGadgets-2.7.2.jar                         | None                                     |
	| LCH   | sonarcore                 | 5.0.19               | sonarcore-1.12.2-5.0.19-20.jar                    | None                                     |
	| LCE   | calculator                | 5.0.11               | calculator-1.12.2-5.0.11-12.jar                   | None                                     |
	| LC    | cannibalism               | 5.6.1                | Cannibalism-5.6.1-1.12.2.jar                      | None                                     |
	| LC    | carryon                   | 1.12.2               | CarryOn MC1.12.2 v1.12.2.jar                      | 55e88f24d04398481ae6f1ce76f65fd776f14227 |
	| LC    | chameleon                 | 1.12-4.1.3           | Chameleon-1.12-4.1.3.jar                          | None                                     |
	| LC    | chiselsandbits            | 14.33                | chiselsandbits-14.33.jar                          | None                                     |
	| LC    | clumps                    | 3.1.2                | Clumps-3.1.2.jar                                  | None                                     |
	| LC    | combustfish               | 1.0.3.3              | combustfish-1.12.2-1.0.3.3.jar                    | 5d5b8aee896a4f5ea3f3114784742662a67ad32f |
	| LC    | cyclopscore               | 1.5.0                | CyclopsCore-1.12.2-1.5.0.jar                      | bd0353b3e8a2810d60dd584e256e364bc3bedd44 |
	| LC    | commoncapabilities        | 2.4.4                | CommonCapabilities-1.12.2-2.4.4.jar               | bd0353b3e8a2810d60dd584e256e364bc3bedd44 |
	| LC    | compactstorage            | 3.1                  | CompactStorage-3.1-12.jar                         | None                                     |
	| LC    | compatched                | 1.6.0                | ComPatchedStorage-1.12.2-1.6.0.jar                | None                                     |
	| LC    | contenttweaker            | 1.12.2-4.9.1         | ContentTweaker-1.12.2-4.9.1.jar                   | None                                     |
	| LC    | craftingstation           | @VERSION@            | craftingstation-0.1.5.jar                         | None                                     |
	| LC    | craftingtweaks            | 8.1.9                | CraftingTweaks_1.12.2-8.1.9.jar                   | None                                     |
	| LC    | crafttweakerjei           | 2.0.3                | CraftTweaker2-1.12-4.1.19.jar                     | None                                     |
	| LC    | cropdusting               | 0.7                  | CropDusting-0.7-[1.12.2].jar                      | None                                     |
	| LC    | darkutils                 | 1.8.228              | DarkUtils-1.12.2-1.8.228.jar                      | d476d1b22b218a10d845928d1665d45fce301b27 |
	| LC    | dropt                     | 1.12.2-1.16.1        | dropt-1.12.2-1.16.1.jar                           | None                                     |
	| LC    | emberroot                 | 1.3.9                | EmberRootZoo-1.12.2-1.3.10.jar                    | None                                     |
	| LC    | embers                    | 1.13-hotfix2         | EmbersRekindled-1.13-hotfix2.jar                  | None                                     |
	| LC    | embersified               | 1.0.3                | Embersified-1.12.2-1.0.3.jar                      | None                                     |
	| LC    | evilcraft                 | 0.10.77              | EvilCraft-1.12.2-0.10.77.jar                      | bd0353b3e8a2810d60dd584e256e364bc3bedd44 |
	| LC    | evilcraftcompat           | 1.0.0                | EvilCraft-1.12.2-0.10.77.jar                      | None                                     |
	| LC    | fastleafdecay             | v14                  | FastLeafDecay-v14.jar                             | None                                     |
	| LC    | fencejumper               | 1.0.5                | fencejumper-1.12-1.0.5.jar                        | None                                     |
	| LC    | flopper                   | 1.0.3                | Flopper-1.12.2-1.0.3.jar                          | bd0353b3e8a2810d60dd584e256e364bc3bedd44 |
	| LC    | foamfix                   | 0.10.5-1.12.2        | foamfix-0.10.5-1.12.2.jar                         | None                                     |
	| LC    | forbidden_arcanus         | 1.12.2-1.1.4         | forbidden_arcanus-1.12.2-1.1.4.jar                | None                                     |
	| LC    | ftblib                    | 5.4.3.138            | FTBLib-5.4.3.138.jar                              | None                                     |
	| LC    | ftbutilities              | 5.4.0.106            | FTBUtilities-5.4.0.106.jar                        | None                                     |
	| LC    | itemfilters               | 1.0.3.12             | ItemFilters-1.0.3.12.jar                          | None                                     |
	| LC    | ftbquests                 | 1.7.2.218            | FTBQuests-1.7.2.218.jar                           | None                                     |
	| LC    | ftbbackups                | 0.0.0.ftbbackups     | FTBUtilitiesBackups-1.0.0.5.jar                   | None                                     |
	| LC    | fxcontrol                 | 0.1.14               | fxcontrol-1.12-0.1.14.jar                         | None                                     |
	| LC    | globalgamerules           | 2.2                  | GlobalGameRules-1.12.2-2.2.7.jar                  | None                                     |
	| LC    | harvest                   | 1.12-1.2.7-20        | Harvest-1.12-1.2.7-20.jar                         | None                                     |
	| LC    | hwell                     | 0.4.2                | hwell-0.4.2.jar                                   | None                                     |
	| LC    | ichunutil                 | 7.2.1                | iChunUtil-1.12.2-7.2.1.jar                        | 4db5c2bd1b556f252a5b8b54b256d381b2a0a6b8 |
	| LC    | incontrol                 | 3.9.16               | incontrol-1.12-3.9.16.jar                         | None                                     |
	| LC    | initialinventory          | 2.0.2                | InitialInventory-3.0.0.jar                        | None                                     |
	| LC    | mantle                    | 1.12-1.3.3.55        | Mantle-1.12-1.3.3.55.jar                          | None                                     |
	| LC    | inspirations              | 1.12.2-0.2.8         | Inspirations-1.12.2-0.2.8.jar                     | None                                     |
	| LC    | integrateddynamics        | 1.1.0                | IntegratedDynamics-1.12.2-1.1.0.jar               | bd0353b3e8a2810d60dd584e256e364bc3bedd44 |
	| LC    | integrateddynamicscompat  | 1.0.0                | IntegratedDynamics-1.12.2-1.1.0.jar               | None                                     |
	| LC    | integratedterminals       | 1.0.11               | IntegratedTerminals-1.12.2-1.0.11.jar             | bd0353b3e8a2810d60dd584e256e364bc3bedd44 |
	| LC    | integratedterminalscompat | 1.0.0                | IntegratedTerminals-1.12.2-1.0.11.jar             | bd0353b3e8a2810d60dd584e256e364bc3bedd44 |
	| LC    | integratedtunnels         | 1.6.10               | IntegratedTunnels-1.12.2-1.6.10.jar               | bd0353b3e8a2810d60dd584e256e364bc3bedd44 |
	| LC    | integratedtunnelscompat   | 1.0.0                | IntegratedTunnels-1.12.2-1.6.10.jar               | None                                     |
	| LC    | inventorytweaks           | 1.64+dev.146.2180b27 | InventoryTweaks-1.64+dev.146.jar                  | 55d2cd4f5f0961410bf7b91ef6c6bf00a766dcbe |
	| LC    | inworldcrafting           | 1.12.2-1.2.0         | inworldcrafting-1.12.2-1.2.0-universal.jar        | None                                     |
	| LC    | journeymap                | 1.12.2-5.5.5         | journeymap-1.12.2-5.5.5.jar                       | None                                     |
	| LC    | laggoggles                | FAT-1.12.2-4.8       | LagGoggles-FAT-1.12.2-4.8.jar                     | None                                     |
	| LC    | loottweaker               | 0.0.10               | LootTweaker-1.12.2-0.0.10.jar                     | None                                     |
	| LC    | mobamputation             | 7.0.0                | MobAmputation-1.12.2-7.0.0.jar                    | None                                     |
	| LC    | morecharcoal              | 1.12.2-1.0.9         | morecharcoal-1.12.2-1.0.9.jar                     | None                                     |
	| LC    | netherchest               | 1.1.1                | netherchest-1.1.1.jar                             | None                                     |
	| LC    | oreexcavation             | 1.4.143              | OreExcavation-1.4.143.jar                         | None                                     |
	| LC    | patchouli                 | 1.0-20               | Patchouli-1.0-20.jar                              | None                                     |
	| LC    | placebo                   | 1.6.0                | Placebo-1.12.2-1.6.0.jar                          | None                                     |
	| LC    | prodigytech               | 1.3.4                | prodigytech-1.12.2-1.3.4.jar                      | None                                     |
	| LC    | reborncore                | 3.16.2.473           | RebornCore-1.12.2-3.16.2.473-universal.jar        | 8727a3141c8ec7f173b87aa78b9b9807867c4e6b |
	| LC    | rsgauges                  | 1.1.8                | rsgauges-1.12.2-1.1.8.jar                         | ed58ed655893ced6280650866985abcae2bf7559 |
	| LC    | seeddrop                  | 1.2.1-1.12           | SeedDrop-1.2.1-1.12.jar                           | None                                     |
	| LC    | simpleflax                | 1.2.1                | SimpleFlax-1.2.1.jar                              | None                                     |
	| LC    | simple_trophies           | 1.2.1                | simpletrophies-1.2.1.jar                          | None                                     |
	| LC    | soulus                    | 1.12.2-4.2.4-9558cf7 | Soulus-1.12.2-4.2.4-9558cf7.jar                   | None                                     |
	| LC    | speedyhoppers             | 1.1.19               | speedyhoppers-1.1.19.jar                          | None                                     |
	| LC    | speedyladders             | 1.1.3                | speedyladders-1.1.3.jar                           | None                                     |
	| LC    | stonechest                | 1.0.4                | StoneChest-1.0.4.jar                              | None                                     |
	| LC    | storagedrawers            | 1.12.2-5.4.0         | StorageDrawers-1.12.2-5.4.0.jar                   | None                                     |
	| LC    | strawgolem                | 1.3                  | strawgolem-1.4.1.jar                              | None                                     |
	| LC    | structuredcrafting        | 0.2.1                | StructuredCrafting-1.12.2-0.2.1.jar               | bd0353b3e8a2810d60dd584e256e364bc3bedd44 |
	| LC    | theoneprobe               | 1.4.28               | theoneprobe-1.12-1.4.28.jar                       | None                                     |
	| LC    | telepastries              | 0.3.4                | TelePastries-0.3.4.jar                            | None                                     |
	| LC    | tetra                     | 0.37.0               | tetra-1.12.2-0.37.0.jar                           | None                                     |
	| LC    | tombstone                 | 3.5.8                | tombstone-3.5.8-1.12.2.jar                        | None                                     |
	| LC    | topography                | 1.10.1               | Topography-1.12.2-1.10.1.jar                      | None                                     |
	| LC    | tramplestopper            | 1.2.0.4              | tramplestopper-1.12.2-1.2.0.5-universal.jar       | None                                     |
	| LC    | trashslot                 | 8.4.10               | TrashSlot_1.12.2-8.4.10.jar                       | None                                     |
	| LC    | uniquecrops               | 0.1.76               | uniquecrops-1.12-0.1.76.jar                       | None                                     |
	| LC    | usefulnullifiers          | 1.5.0                | usefulnullifiers-1.5.0.jar                        | None                                     |
	| LC    | vanillafoodpantry         | 4.3.1                | vanillafoodpantry-mc1.12.2-4.3.1.jar              | None                                     |
	| LC    | vaultopic                 | 2.1                  | vaultopic-2.1.jar                                 | None                                     |
	| LC    | vefluids                  | 0.11.0.17            | VE-FluidHandling-1.12.2-0.11.0b17.jar             | None                                     |
	| LC    | volcanoblocktweaks        | 1.0.0                | volcanoblocktweaks-1.0.0.jar                      | None                                     |
	| LC    | woodenbucket              | 0.3.0.22             | WoodenBuckets-1.12.2-0.3.0b22.jar                 | None                                     |
	| LC    | xencraft                  | 1.0.0.4              | XenCraft-1.0.0.4.jar                              | None                                     |
	| LC    | solcarrot                 | 1.8.3                | solcarrot-1.12.2-1.8.3.jar                        | None                                     |

	Loaded coremods (and transformers): 
Do not report to Forge! (If you haven't disabled the FoamFix coremod, try disabling it in the config! Note that this bit of text will still appear.) (foamfix-0.10.5-1.12.2.jar)
  pl.asie.foamfix.coremod.FoamFixTransformer
AppleCore (AppleCore-mc1.12.2-3.2.0.jar)
  squeek.applecore.asm.TransformerModuleHandler
ForgelinPlugin (Forgelin-1.8.4.jar)
  
Inventory Tweaks Coremod (InventoryTweaks-1.64+dev.146.jar)
  invtweaks.forge.asm.ContainerTransformer
LoadingPlugin (ResourceLoader-MC1.12.1-1.5.3.jar)
  lumien.resourceloader.asm.ClassTransformer
CTMCorePlugin (CTM-MC1.12.2-0.3.3.22.jar)
  team.chisel.ctm.client.asm.CTMTransformer
	Pulsar/inspirations loaded Pulses: 
		- InspirationsShared (Enabled/Forced)
		- InspirationsBuilding (Enabled/Not Forced)
		- InspirationsUtility (Enabled/Not Forced)
		- InspirationsTools (Enabled/Not Forced)
		- InspirationsRecipes (Enabled/Not Forced)
		- InspirationsTweaks (Enabled/Not Forced)
		- InspirationsShared (Enabled/Forced)
		- TheOneProbePlugin (Enabled/Not Forced)

	Profiler Position: N/A (disabled)
	Is Modded: Definitely; Server brand changed to 'fml,forge'
	Type: Dedicated Server (map_server.txt)