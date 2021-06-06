![](https://github.com/SvenMarcus/deepcore-standalone/blob/master/DeepCore.png)

# Welcome to the DeepCore wiki!

## Introduction

When adding more and more Lua based features to an Empire at War mod the number of modules that need to be updated every frame grows. Moreover managing dependencies and wiring the whole system together becomes increasingly complex.
To combat this complexity we have introduced a framework that comes with a plugin system that loads modules from a plugin folder, resolves their specified dependencies automatically and updates them at a set time during the update cycle. Additionally it also includes a class system as well as crossplot, a powerful library to communicate across different story plots in EaW. The following sections explain its functionality in detail. If you just want to have quick look jump to the [Quick Reference](https://github.com/SvenMarcus/deepcore-standalone/wiki/Quick-Reference)