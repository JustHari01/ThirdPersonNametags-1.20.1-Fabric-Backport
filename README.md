# Third Person Nametags (UNOFFICIAL)

Fabric 1.20.1 client backport of [Mubioh's mod](https://modrinth.com/mod/third-person-nametags). Press F5 to see your own name. F1 hides the label with the HUD.

The [upstream source](https://github.com/Mubioh/ThirdPersonNametags/tree/137542e42d9f39b9a5c2cdc394a726ca253c5ba6) was adapted to the single-argument LivingEntityRenderer.hasLabel method. The local-player identity check and HUD rule match release 1.0.0+mc1.21.1. Empty initialization hooks were removed. MIT license and original in-game icon retained. Independent of the original developer.

## Build

Use JDK 21 and Gradle 8.14.3. Run `gradle build` and use the remapped JAR in build/libs. Target bytecode is Java 17. Install with Fabric Loader 0.16.14 or later.

AI tools assisted with porting, tests and documentation.
