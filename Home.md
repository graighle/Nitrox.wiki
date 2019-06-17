Subnautica-Server起動時の呼出し

### サーバ起動時の設定の読み込み？

```
// NitroxServer_Subnautica.Program.Main()
NitroxServiceLocator.InitializeDependencyContainer(new SubnauticaServerAutoFacRegistrar());

// NitroxModel.Core.NitroxServerLocator.InitializeDependencyContainer(IAutoFacRegistrar dependencyRegistrar)
dependencyRegistrar.RegisterDependencies(builder);

// NitroxServer_Subnautica.SubnauticaServerAutoFacRegistrar.RegisterDependencies(ContainerBuilder containerBuilder)
 base.RegisterDependencies(containerBuilder);

// NitroxServer.ServerAutoFacRegistrar.RegisterDependencies(ContainerBuilder containerBuilder)
RegisterWorld(containerBuilder);

// NitroxServer.Serialization.World.WorldPersistence.Load()

```

```
server = NitroxServerLocator.LocateService<Server>();
```

### 参考

https://blog.okazuki.jp/entry/2014/02/26/232829

