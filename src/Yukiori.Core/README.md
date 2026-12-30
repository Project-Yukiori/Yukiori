# MMD核心：共享合同与基础数学

[项目](Yukiori.Core.csproj) 不引用GUI或GPU库。入口是 [SceneSnapshot](SceneSnapshot.cs)、[OriginalFrameScene](OriginalFrameScene.cs)／[OriginalFrameOptions](OriginalFrameOptions.cs)；包含材质、toon、相机、阴影／可见性与RayGi场景／BVH中立数据。旧 [Model.cs](Model.cs) 的PMD读取／蒙皮与PmdSceneAdapter保留。

新增SceneLightingSnapshot／ViewportOverlaySnapshot／EngineShowcaseScene属于原生光源／Demo阶段，不能继承旧基线的完整验收。验证在 `tests/Mda.Integration.Tests` 的Core／Scene／Original／RayGi／Lighting／EngineShowcase相关测试；源码归属与边界见 [SOURCE_INDEX.metadata.json](https://github.com/Project-Yukiori/miku-dance-advance/blob/1324b7dc4681254561bd4cbe632b87ea0936ad49/src/SOURCE_INDEX.metadata.json) 与 [运行时与包边界](https://github.com/Project-Yukiori/miku-dance-advance/blob/1324b7dc4681254561bd4cbe632b87ea0936ad49/docs/development/yukiori-runtime-boundaries.md)。PMD尾部、一般相机／原版整帧金标及完整格式范围仍有缺口。

测试入口：[CoreTests](https://github.com/Project-Yukiori/miku-dance-advance/blob/1324b7dc4681254561bd4cbe632b87ea0936ad49/tests/Mda.Integration.Tests/Core/CoreTests.cs)、[SceneSnapshotTests](https://github.com/Project-Yukiori/miku-dance-advance/blob/1324b7dc4681254561bd4cbe632b87ea0936ad49/tests/Mda.Integration.Tests/Core/SceneSnapshotTests.cs)、[EngineShowcaseTests](https://github.com/Project-Yukiori/miku-dance-advance/blob/1324b7dc4681254561bd4cbe632b87ea0936ad49/tests/Mda.Integration.Tests/Demo/EngineShowcaseTests.cs)。
