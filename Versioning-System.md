####How the repository work
The repository contain 3 project each having they own versionning management.

#####Starting from :  
HexGrid_API : v.0.0.2.004_Alpha  
HexGrid_Editor : v.0.0.2.001_Pre_Alpha  
MultiverKing : undefined.  

######Explanation :
- InpectedProject_version.x.y.z.w_versionType
- x => Major version, incremented on milestone completed (aka : BattleSystem imp, Networking imp, etc...)
- y => Minor version, incremented on sub-milestone completed (aka : BattleMap imp, AssetLoading imp, etc...)
- z => Patch version, increment on issue closed (aka : major bug correction, unstable imp, huge API change)
- w => Minor-Patch version, increment on change not related to other. (aka : minor bug fix, minor unstable imp)
- versionType => represent the development build currently used.

#####New System :  
HexGridAPI_v.0.1.4.preAlpha  
HexGridEditor_v.0.2.1.preAlpha  
MultiverKing_undefined.  

######Explanation : 
- InpectedProject_version.x.y.z.versionType
- x => MAJOR version when incompatible API changes (aka : incremented if any backwards incompatible changes are introduced ) (represent the 'y' explanation on the old system)
- y => MINOR version with added functionality having backwards-compatible manner (aka : incremented if new, backwards compatible functionality is introduced) (represent the 'z' explanation on the old system)
- z => PATCH version backwards-compatible bug fixes. (aka : ...) (represent the 'w' explanation on the old system)
- versionType => represent the development build currently used. (represent the 'x' explanation on the old system)

#####Additional info
The new versionning system is based on [Semantic Versioning 2.0.0](http://semver.org/spec/v2.0.0.html)