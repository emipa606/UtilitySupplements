# GitHub Copilot Instructions for Utility Supplements (Continued) Mod

## Mod Overview and Purpose

**Utility Supplements (Continued)** is an update to the Utility Supplements mod, originally created by pelador. This mod introduces various utility items that can be practical for RimWorld players but are not considered medical or social supplements. The mod provides a wide range of items, including different delivery methods for toxins and various settings to tweak the mod's behavior.

## Key Features and Systems

### Utility Items
- **Sprayers**: Allow toxins to be applied as foam to small areas manually.
- **Mortar Shells**: Deliver foams and gases using mortars.
- **IEDs (Improvised Explosive Devices)**: Use shells for traps.
- **Foam Poppers**: Triggered by the presence of a hive or blight.
- **Grenades**: Weaponized versions of certain toxins.

### Mod Options
- **Base Research Costs**: Adjust research costs by a percentage.
- **Plant Gases**: Tweak which plant gases are used.
- **Maximum Radius**: Control the maximum radius of plant gases at full maturity.
- **Tangleroot Creep**: Toggle Tangleroot creep.
- **Toxicity Setting**: Adjust the effectiveness of toxins relative to default values.

### Compatibility
- **Apothecary**: Allows the creation of ammonia liquid fertiliser and plant sprayer applicator.
- **Remote Tech**: Enables some IDEs when loaded.
- **RimPlas**: Sprayers use RimPlas instead of Steel.
- **Seeds Please**: Adds seed generation for plants used in the mod.

## Coding Patterns and Conventions

### C# Code Structure
- **CompProperties_USToxUses.cs**: Defines properties for the toxins.
- **CompUSToxUses.cs**: Handles the logic for using toxins.
- **Controller.cs**: Manages settings and provides a settings window.
- **DamageWorker_USAmmoniaFert.cs**: Handles the effects of Ammonia Fertiliser.
- **DamageWorker_USAcidGas.cs**: Handles the effects of Acid Gas.

### XML Integration
- **Defs_USAcidGas.xml**: Contains definitions for Acid Gas, including DamageDef, HediffDef, postExplosionSpawnThingDef, RecipeDef, and ThingDef.
- **Defs_USBlightPopper.xml**: Contains definitions for Light Poppers.
- **Defs_USInsectPopper.xml**: Contains definitions for Insect Poppers.
- **Defs_Antifreeze.xml**: Contains definitions for Antifreeze.
- **Defs_Research_Toxins.xml**: Contains definitions for research projects related to toxins.

## Harmony Patching

### Custom Harmony C# Override Process
The mod includes a custom harmony patch to apply only its filth to fertile terrain in multiplayer mode. This ensures that the mod's effects are not disrupted by other mods.

## Suggestions for Copilot

### General Guidelines
- **Follow RimWorld Coding Standards**: Ensure that the code adheres to the conventions and standards used in RimWorld modding.
- **Use XML for Defs**: When defining new items or changes, use XML files to integrate with RimWorld's definition system.

### XML Best Practices
- **Consistent Naming**: Use clear and consistent names for definitions to avoid conflicts and improve readability.
- **Modular Defs**: Break down large XML files into smaller, modular files for easier maintenance and readability.

### Harmony Patching
- **Minimal Patches**: Apply only the necessary patches to avoid conflicts with other mods.
- **Version Compatibility**: Ensure that patches are compatible with different versions of RimWorld.

### Coding Tips
- **Separate Concerns**: Keep logic and definitions separate to maintain clean and modular code.
- **Error Handling**: Implement error handling to ensure the mod remains stable and user-friendly.

## Contact Information

- **Discord**: For best support, please use the Discord-channel for error-reporting.
- **GitHub Repository**: If you have the solution for a problem, please post it to the GitHub repository.

By following these guidelines, you can effectively contribute to and extend the functionality of the Utility Supplements (Continued) mod.


This detailed `.github/copilot-instructions.md` file provides a comprehensive guide for developers working on the Utility Supplements (Continued) mod, covering mod overview, key features, coding patterns, XML integration, harmony patching, and suggestions for Copilot.

## Project Solution Guidelines
- Relevant mod XML files are included as Solution Items under the solution folder named XML, these can be read and modified from within the solution.
- Use these in-solution XML files as the primary files for reference and modification.
- The `.github/copilot-instructions.md` file is included in the solution under the `.github` solution folder, so it should be read/modified from within the solution instead of using paths outside the solution. Update this file once only, as it and the parent-path solution reference point to the same file in this workspace.
- When making functional changes in this mod, ensure the documented features stay in sync with implementation; use the in-solution `.github` copy as the primary file.
- In the solution is also a project called Assembly-CSharp, containing a read-only version of the decompiled game source, for reference and debugging purposes.
- For any new documentation, update this copilot-instructions.md file rather than creating separate documentation files.


## Temporary files

- Do not create temporary files, build output, test artifacts, or Copilot session
  folders inside the mod root.
- Store temporary artifacts under `%USERPROFILE%\CopilotTemp\[modname]`.
- Direct build and test output there as well, without changing project settings.
- Clean up task-specific temporary artifacts when finished.

## Hard rules (must follow)
- Do NOT run commands that modify the repo (no git commit, git apply, dotnet format) unless explicitly asked.
- Prefer minimal reads: read only the smallest code region needed (around the suspicious lines).
- When mentioning SonarQube issues, automatically use the SonarQube MCP service to fetch and address issues instead of making inferred fixes without querying SonarQube first.
- When mentioning the rimworld log, automatically use the Rimworld MCP service to fetch the log.

