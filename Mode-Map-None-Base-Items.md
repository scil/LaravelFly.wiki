# All of Safety Checklist

* Mode Map
  * [Stale Reference](https://github.com/scil/LaravelFly/wiki/Mode-Map-Stale-Reference)
  * [Base Items](https://github.com/scil/LaravelFly/wiki/Mode-Map-Base-Items)
  * [None-Base Items](https://github.com/scil/LaravelFly/wiki/Mode-Map-None-Base-Items)
  * [Memory Increase Under Control](https://github.com/scil/LaravelFly/wiki/Memory-Increase-Under-Control)
* Mode Backup [Safety Checklist](https://github.com/scil/LaravelFly/wiki/Mode-Backup-Safety-Checklist)

# Mode Map None Base Items

Objects here can boot on worker.If you boot some of them before any requests, this table is useful.

item   | Data Pollution  |  note | Memory Leak| note| config
------------ | ------------ | ------------- | ------------- | ------------- | ------------- 
auth  | 🖏| Dict, **customCreators** with same name should keep same | √ | | 
GateContract::class | √ | Dict| √ | afterCallbacks and beforeCallbacks can append |
cookie(CookieJar) | 🔧  |  Dict. | √ | |  LARAVELFLY_SERVICES['cookie']
Pagination | 🖏  |  **static props like currentPathResolver, ...** in Pagination\AbstractPaginator should keep same. | √ | | 
hash | 🔧 | clone | √ | |  
log | √  |  | √ | |  
view.finder | √  |  Dict   | √ | addNamespace offen called by loadViewsFrom of ServiceProviders such as PaginationServiceProvider.|  
translator | 🖏  |  Dict. <br>1. **fallback** should keep same. <br>2. [1] | √ | |  LARAVELFLY_SERVICES['translator']
translation.loader | 🖏  |  Dict. <br>1. **path** should keep same. <br>2. **jsonPaths**. [1].| √ | if (!\in_array($path, $this->jsonPaths, true)) |  LARAVELFLY_SERVICES['translator']

---
[1]：same key should always be found in the same file, this consistent requirement is like LARAVELFLY_SERVICES['view.finder']
