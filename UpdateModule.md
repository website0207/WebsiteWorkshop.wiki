# 下载更新模块使用说明
本模块用于游戏热更时资源的下载与更新，并对整个流程进行了拆解以便于根据需求进行拓展。
本模块利用全部资源的清单文件（_catalog.json_)对所有更新文件的本地/远程地址进行下载和写入操作。通过版本号与文件的MD5值来判断是否更新。
流程中已经留出event用于关键节点的回调，也可以根据需求自行添加。
考虑到目前安卓和ios均默认限制了明文通信，cdn地址目前均采用https协议。目前模块中采用直接验证通过的办法以便于内网劫持测试。
## 流程解释
* LocalProcedure 本地数据校验阶段。读取真机包中的_version.json_与_catalog.json_文件获取当前版本，并获取远程version文件、catalog文件、服务器列表、公告信息地址。
* RemoteProcedure 远程数据校验阶段。通过上一阶段中的url，下载version、服务器列表、公告
* ConfirmDownloadProcedure 版本校验阶段。对比版本号，如果本地版本号小于远程版本号，进行更新；否则直接完成整个更新模块。
* DownloadCatalogProcedure 下载catalog阶段。确定当前本地版本较低时，进行catalog下载，并将其缓存。（将catalog分离出去的原因在于catalog是对全体可以热更的文件的记录，大约有3~5MB。如果每次进入游戏都重新下载的话，代价较大。）
* AnalyzeCatalogProcedure 对比catalog阶段。分三种情况：
> 1. 更新资源：取新-旧catalog的并集并比对MD5值，不同则需要下载。
> 2. 新加资源：取新-旧catalog的差集，其结果需要下载。
> 3. 删除资源：取旧-新catalog的差集，其结果需要删除。
* DownloadAssetsProcedure 下载asset阶段。下载基于UnityWebRequest，采用多个协程进行下载。协程数根据经验限制在100以下。下载成功后将远程的version和catalog文件保存在本地。考虑因故未能一次下载完成的情况，该阶段会对先校验对应文件是否已经事先下载完成，以减少下载量。
* NoUpdateFinalProcedure 更新完成阶段。如果不需要更新或者文件已经事先下载完成但是未同步version和catalog文件的情况，校验之后直接进入该阶段。