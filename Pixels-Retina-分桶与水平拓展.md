这一部分的实现在 [Issue #1182](https://github.com/pixelsdb/pixels/issues/1182) 中

## Retina分桶

[Commit d5591](https://github.com/pixelsdb/pixels/commit/d55915630a2e11f6d6a230a03ffdaaf19b310037#diff-baea031e8804783fe8776baa98aacc3e9e62dbec39b901fcb4d19e929995743c) 

在Retina Node启动时，向Coordinator发送心跳消息。Node Service启动后，将Retina节点加入一致性哈希环。通过rpc `GetRetinaByBucket`, 可以通过Bucket编号获取对应的Retina节点信息。

[分桶逻辑](https://github.com/AntiO2/pixels/blob/773070e5b345985af9c6053b368d7312caf5dd3a/pixels-common/src/main/java/io/pixelsdb/pixels/common/utils/RetinaUtils.java#L64-L79)


## Cli Load

[Commit 682f1](https://github.com/pixelsdb/pixels/commit/682f1a3287456249fdba9b6500ea5372f3d0755f)

在Pixels Cli进行Load时，也需要对每条数据进行计算Bucket、得到对应Retina的操作。这么做有两个目的

1. 根据对应Retina不同，将数据写到不同文件中，在最后添加retina visibility时，发送请求到对应节点
2. 根据对应Retina不同，将添加索引请求发送到不同的Retina节点（Index节点）上。
