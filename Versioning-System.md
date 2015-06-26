####How the repository work
The repository contain 5 project each having they own version management.

##### Projects :  
MultiverseKingCore_v.0.1.4.preAlpha  
MultiverseKingEditor_v.0.2.1.preAlpha  
MultiverseKingAssets v.1.0.0_pre-Alpha  
MultiverseKingEditorAssets_v.1.0.0.preAlpha  
MultiverseKingGame_undefined.  

######Explanation : 
- InpectedProject_version.x.y.z.versionType
- x => MAJOR version with incompatible API changes (aka : incremented if any backwards incompatible changes are introduced )
- y => MINOR version with added functionality having backwards-compatible manner (aka : incremented if new, backwards compatible functionality is introduced)
- z => PATCH version backwards-compatible bug fixes. (aka : ...)
- versionType => represent the development build currently used.

#####Additional info
Versionning system is based on [Semantic Versioning 2.0.0](http://semver.org/spec/v2.0.0.html)