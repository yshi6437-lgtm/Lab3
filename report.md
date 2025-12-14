# 设计实现简易分布式键值存储系统实验报告

## 1.实验目的

​	本次实验的目的是通过设计并实现一个简易的分布式键值存储系统，学习理解分布式存储系统，并掌握其基本设计和实现方法。分布式存储系统是将数据分布在多台物理服务器或节点上，提供一个统一的逻辑视图以供用户访问的存储系统。其核心目标是提高数据的可用性、可靠性、扩展性和性能，同时实现高效的数据管理与访问。

## 2.实验内容

### 技术原理

#### 分布式哈希表**(Distributed Hash Table, DHT)**

​	分布式哈希表是一个基本的结构，被广泛的应用在许多分布式系统中，用于组织动态改变的（分布式）节点集合和透明的资源定位服务，如，DHT 在许多 P2P 系统中作为一个基本结构提供高效透明的资源定位服务。所有节点都同等重要，这使得 DHT 更加的装载平横。而且，在 DHT 中具有一定规律的拓扑结构（环、树、超立方体、网格、蝴蝶形……），这使得查找更加的高效。虽然各种 DHT 实现的拓扑结构各不相同，但它们至少提供以下两个基本的功能：

- put(key, value): 插入一个键值对到 DHT 网络中，不需要知道具体的存储地点
- value = get(key)：根据 key 从 DHT 网络中检索相应的值，不需要知道具体的存储地点

#### Chord算法的基本原理

##### 地址管理

​	Chord 使用一个 m 位整数作为节点和资源的唯一标识，标识的取值范围为 0 至 $$2^m-1$$的整数。Chord 把所有的 ID 排列成一个环，从小到大顺时针排列，首尾相连。为了方便起见，我们称每个 ID 都先于它逆时针方向的 ID，后于它顺时针方向的 ID，每个节点都能在这个环中找到自己的位置。而对于 Key 值为 k 的资源来说，它总是会被第一个 ID 先于或等于 k 的节点负责。我们把负责 k 的节点称为 k 的后继，记作*successor(k)*。
例如，如下图所示，在一个 m = 4 的 Chord 环中，有 ID 分别为 0, 1, 4, 8, 11, 14 的六个节点。Key 为 1 的资源被 ID 为 1 的节点负责，Key 为 5 的资源被 ID 为 8 的节点负责，Key 为 15 的资源被 ID 为 0 的节点负责. 也就是有 *successor*(1)=1，*successor*(5)=8，*successor*(15)=0。

<img src="https://luyuhuang.tech/assets/images/dht-and-p2p_5.png" width="600" />



##### 路由算法

​	在 Chord 算法中, 每个节点都保存一个长度为 m 的路由表, 存储至多 m 个其他节点的信息, 这些信息能让我们联系到这些节点. 假设一个节点的 ID 为 n(以下简称节点 n), 那么它的路由表中第 i 个节点应为第一个 ID 先于或等于 $$n+2^{i-1} $$的节点, 即 $$successor(n+2^{i-1})$$, 这里 $$1⩽i⩽m$$。我们把 n 的路由表中的第 i 个节点记作 $$n.finger[i]$$。显然，路由表中的第一个节点为顺时针方向紧挨着 n 的节点, 我们通常称它为节点 n 的后继节点，记作 $$n.successor$$。

![dht-and-p2p_6](https://luyuhuang.tech/assets/images/dht-and-p2p_6.png)

​	通过路由表，可以进行快速寻址。假设一个节点 n 需要寻找 Key 值为 k 的资源所在的节点，即寻找 $$successor(k)$$，它首先判断 k 是否落在区间 $$(n,n.successor)$$ 由它的后继负责。否则 n 从后向前遍历自己的路由表，直到找到一个 ID 后于 k 的节点，然后把 k 传递给这个节点由它执行上述查找工作，直到找到为止。

![dht-and-p2p_7](https://luyuhuang.tech/assets/images/dht-and-p2p_7.png)

​        上图展示了从节点 4 寻找节点 1 的过程。节点 4 的路由表中的节点分别为 8, 11, 14。它首先会从后向前找到路由表中第一个后于 1 的节点为 14，然后就请求 14 帮忙寻找 1。节点 14 的路由表分别为 0, 4, 8；同样地，14 就会请求节点 0 帮忙寻找 1。最终节点 0 找到它的后继即为节点 1。

​        可以看到，整个查找过程是逐步逼近目标目标节点的。离目标节点越远，跳跃的距离就越长；离目标节点越近，跳跃的距离就越短，越精确。若整个系统有 N 个节点，查找进行的跳跃次数就为 $$O(log⁡N)$$。

##### 自我组织

###### 节点加入

​        Chord 系统中的任意一个节点都能对任意 Key k 找到它的后继 $$successor(k)$$。首先，新节点 $$n$$ 使用一些算法生成自己的 ID，然后它需要联系系统中的任意一个节点 $$n'$$，让他帮忙寻找 $$successor(n)$$。显然，$$successor(n)$$即是 $$n$$ 的后继节点，同时也是它路由表中的第一个节点。接下来它再请求 $$n'$$帮忙分别寻找  $$successor(n+2^1)$$， $$successor(n+2^2)$$，等等， 直到构建完自己的路由表。

​        构建完自己的路由表后，n 基本上加入 Chord 了。但这时其他的节点还不知晓它的存在。n 加入后, 有些节点的路由表中本该指向 n 的指针却仍指向 n 的后继。这个时候就需要提醒这些节点更新路由表。哪些节点需要更新路由表呢？我们只需把操作反过来：对所有的 $$1⩽i⩽m$$，找到第一个后于 $$n-2^{i-1}$$的节点，与寻找后继相同。

​	最后，新节点 n 还需要取回它负责的所有资源。n 只需联系它的后继取回它后继所拥有的所有 Key 后于或等于 n 的资源即可。

###### 处理并发问题

​	考虑多个节点同时加入 Chord. 如果使用上述方法, 就有可能导致路由表不准确. 为此, 我们不能在新节点加入的时候一次性更新所有节点的路由表. Chord 算法非常重要的一点就是保证每个节点的后继节点都是准确的. 为了保证这一点, 我们希望每个节点都能和它的后继节点双向通信, 彼此检查. 因此我们给每个节点添加一个属性 $$n.predecessor$$指向它的前序节点。然后，我们让每个节点定期执行一个操作，称之为 $$stabilize$$。 在 $$stabilize$$ 操作中, 每个节点 $$n$$ 都会向自己的后继节点 $$s$$ 请求获取 $$s$$ 的前序节点 $$x$$. 然后 $$n$$ 会检查 $$x$$是否更适合当它的后继, 如果是, $$n$$ 就它自己的后继更新为 $$x$$. 同时 $$n$$ 告诉自己的后继$$s$$自己的存在, $$s$$ 又会检查 $$n$$ 是否更适合当它的前序, 如果是, $$s$$就把自己的前序更新为 $$n$$. 这个操作足够简单, 又能够保证 Chord 环的准确性.

​	当新节点 $$n$$ 加入 Chord 时, 首先联系已有节点 $$n'$$ 获取到 $$n.successor$$. $$n$$除了设置好自己的后继之外, 什么都不会做; 此时 $$n$$ 还没有加入 Chord 环. 这要等到 $$stabilize$$ 执行之后: 当 $$n$$ 执行 $$stabilize$$ 时, 会通知它的后继更新前序为 $$n$$; 当 $$n$$ 真正的前序 $$p$$ 执行 $$stabilize$$ 时会把自己的后继修正为 $$n$$, 并通知 $$n$$ 设置前序为 $$p$$. 这样 $$n$$ 就加入到 Chord 环中了. 这样的操作在多个节点同时加入时也是正确有效的.

​	此外每个节点 $$n$$ 还会定期修复自己的路由表, 以确保能指向正确的节点. 具体的做法是随机选取路由表中的第 $$i$$个节点, 查找并更新 $$n.finger[i]$$ 为$$successor(n+2^{i-1})$$. 由于 $$n$$ 的后继节点始终是正确的, 所以这个查找操作始终是有效的.

######  节点失效与离开

​	一旦有节点失效, 势必会造成某个节点的后继节点失效. 而后继节点的准确性对 Chord 来说至关重要, 它的失效意味着 Chord 环断裂, 可能导致查找失效,  $$stabilize$$操作无法进行. 为了解决这个问题, 一个节点通常会维护多个后继节点, 形成一个后继列表, 它的长度通常是 m. 这样的话, 当一个节点的后继节点失效后, 它会在后继列表中寻找下一个替代的节点. 此外一个节点的失效意味着这个节点上资源的丢失, 因此一个资源除了存储在负责它的节点 n 上之外, 还会被重复地存储在 n 的若干个后继节点上.

​	节点离开的处理与节点失效相似, 不同的是节点离开时可以做一些额外的操作, 例如通知它周围的节点立即执行 $$stabilize$$ 操作, 把资源转移到它的后继, 等等。

## 3.实验总体思路

### 计算哈希

​	在 Chord 中，哈希操作将数据或节点映射到一个范围为 $$ 0≤h(k)<2^m $$ 的哈希空间。这个哈希值决定了数据的位置和节点的环上位置。具体来说，`SHA-1` 哈希算法将输入的节点 ID 或键转换为一个固定长度的哈希值，然后根据哈希值将节点或数据映射到一个大小为$$2^m$$ 的哈希空间中。

```
static HashFunction getHashFunction() {
    if (hashFunction == null) {
        try {
            hashFunction = new HashFunction(MessageDigest.getInstance("SHA-1"));
        } catch (NoSuchAlgorithmException e) {
            throw new RuntimeException("No hash function available!", e);
        }
    }
    return hashFunction;
}
```

###  **查找操作**

​	在 Chord 网络中，每个节点都有一个后继节点，后继节点负责管理一部分键值范围。`findSuccessor` 方法的作用就是根据给定的键值，找到该键对应的后继节点。这对于 Chord 的路由操作非常重要。使用 RMI 进行远程调用是 Chord 网络中节点间通信的常见方式。通过 `RMIProxy`，本地节点能够像操作本地对象一样访问远程节点，实现分布式操作。

```
@Override
public Node findSuccessor(ID key) throws CommunicationException {
    this.testConnection();
    try {
       RemoteNodeInfo info = this.remoteNode.findSuccessor(key);
       return new RMIProxy(info, this.localURL);
    } catch (RemoteException e) {
       throw new CommunicationException("Could not connect to "
             + this.nodeURL + "!", e);
    }
}
```

### 找到最近的前驱节点

​	查找最近前驱节点的操作实际上就是 `closestPrecedingNode` 方法。`getClosestPrecedingNode(ID key)` 方法用于查找给定 ID（`key`）的最近前驱节点。Chord 协议中的前驱节点是一个指向当前节点前一个节点的引用，该节点对于路由的效率非常重要。

```
final synchronized Node getClosestPrecedingNode(ID key) {

    if (key == null) {
       NullPointerException e = new NullPointerException(
             "ID may not be null!");
       this.logger.error("Null pointer", e);
       throw e;
    }

    Map<ID, Node> foundNodes = new HashMap<ID, Node>();
    // determine closest preceding reference of finger table
    Node closestNodeFT = this.fingerTable.getClosestPrecedingNode(key);
    if (closestNodeFT != null) {
       foundNodes.put(closestNodeFT.getNodeID(), closestNodeFT);
    }

    // determine closest preceding reference of successor list
    Node closestNodeSL = this.successorList.getClosestPrecedingNode(key);
    if (closestNodeSL != null) {
       foundNodes.put(closestNodeSL.getNodeID(), closestNodeSL);
    }

    // predecessor is appropriate only if it precedes the given id
    Node predecessorIfAppropriate = null;
    if (this.predecessor != null
          && key.isInInterval(this.predecessor.getNodeID(), this.localID)) {
       predecessorIfAppropriate = this.predecessor;
       foundNodes.put(this.predecessor.getNodeID(), predecessor);
    }
    Node closestNode = null;
    List<ID> orderedIDList = new ArrayList<ID>(foundNodes.keySet());
    orderedIDList.add(key);
    int sizeOfList = orderedIDList.size();
    
    
    Collections.sort(orderedIDList);
    
    int keyIndex = orderedIDList.indexOf(key);
    
    int index = (sizeOfList + (keyIndex - 1)) % sizeOfList;
    
    ID idOfclosestNode = orderedIDList.get(index);
    closestNode = foundNodes.get(idOfclosestNode);
    if (closestNode == null) {
       throw new NullPointerException("closestNode must not be null!");
    }

    if (this.logger.isEnabledFor(DEBUG)) {
       this.logger.debug("Closest preceding node of ID "
             + key
             + " at node "
             + this.localID.toString()
             + " is "
             + closestNode.getNodeID()
             + " with closestNodeFT="
             + (closestNodeFT == null ? "null" : ""
                   + closestNodeFT.getNodeID())
             + " and closestNodeSL="
             + (closestNodeSL == null ? "null" : ""
                   + closestNodeSL.getNodeID())
             + " and predecessor (only if it precedes given ID)="
             + (predecessorIfAppropriate == null ? "null" : ""
                   + predecessorIfAppropriate.getNodeID()));
    }
    return closestNode;
}
```

该方法通过以下步骤来查找 `key` 的最近前驱节点：	

- 查找 `fingerTable` 中的最接近前驱节点。
- 查找 `successorList` 中的最接近前驱节点。
- 如果合适，检查前驱节点。
- 将找到的所有节点按照 ID 排序，并选择距离 `key` 最近的前驱节点。

## 4.实验过程

### 4.1 基础功能运行与验证
![alt text](<屏幕截图 2025-12-14 180328.png>)
![alt text](<屏幕截图 2025-12-14 175718.png>)
## 5. 选做部分：源码修改与优化

### 5.1 修改配置参数
为了增强系统的调试便利性和容错能力，我对 `config/chord.properties` 文件进行了**两处**关键修改：

**修改点 1：扩展 ID 显示长度 (Visual Optimization)**
*   **修改参数**：`de.uniba.wiai.lspi.chord.data.ID.number.of.displayed.bytes`
*   **修改值**：由默认的 `4` 修改为 **`8`**。
*   **目的**：默认的 4 字节（8位十六进制）在节点较多时容易产生视觉上的哈希冲突错觉。增加到 8 字节可以更精确地在日志中区分不同节点和 Key 的哈希位置。

**修改点 2：增加后继列表容量 (Fault Tolerance)**
*   **修改参数**：`de.uniba.wiai.lspi.chord.service.impl.ChordImpl.successors`
*   **修改值**：由默认的 `2` 修改为 **`4`**。
*   **目的**：Successor List 用于在直接后继节点失效时提供备用路由。将其容量翻倍，意味着系统能容忍连续 3 个节点同时宕机而不导致环断裂（Ring Partitioning），显著提升了系统的可用性（Availability）。

> **【截图位置 2】**
> **插入说明**：请插入一张运行 `show` 命令的截图，展示现在的 Node ID 变得很长（8字节），证明配置文件修改生效。


### 5.2 增加详细路由日志 (Trace Logging)
**1. 修改背景**
原系统的控制台输出较为匮乏，仅能看到最终结果，无法洞察分布式系统内部的交互流程。为了透视 Chord 协议的运行机制，我设计并实现了一套**分层日志监控系统**，覆盖了“用户入口”、“路由跳转”和“底层存储”三个关键环节。

**2. 核心代码修改**
我对 `ChordImpl.java` 进行了多层次的埋点修改：

*   **层级一：用户操作入口 (User Operation)**
    在 `insert` 和 `retrieve` 方法的 API 入口处添加日志，用于标识一次分布式事务的开始。
    ```java
    // 代码片段
    System.err.println(">>> [User Op] Action: INSERT | Key: " + key);
    ```

*   **层级二：路由跳转追踪 (Routing Trace)**
    在 `findSuccessor` 方法中，当需要跨节点转发请求时，打印源节点、目标 Key 及下一跳节点，可视化 $O(\log N)$ 的寻址过程。
    ```java
    // 代码片段
    System.err.println("======== Routing Trace ========");
    System.err.println("Next Hop Node: " + closestPrecedingNode.getNodeID());
    ```

*   **层级三：底层存储与命中 (Storage & Lookup)**
    这是本次实验的**深度改进**。我在数据真正落地的 `insertEntry` 方法和读取数据的 `retrieveEntry` 方法中增加了确认日志，以验证数据是否到达了正确的节点。
    ```java
    // 在 insertEntry 中添加：
    System.err.println("[Storage] I am storing this Data locally. | Node: " + this.getID());

    // 在 retrieveEntry 中添加：
    System.err.println("[Lookup] Data found locally! | Node: " + this.getID());
    ```

**3. 验证与分析**
![alt text](<屏幕截图 2025-12-14 220214-1.png>)

**截图分析：**
如上图所示，当执行 `insert` 操作时，控制台展示了完整的调用链：
1.  **发起**：`[User Op]` 显示用户在 `node1` 发起插入请求。
2.  **路由**：`Routing Trace` 显示请求经过路由计算，被转发到 ID 为 `BE 66...` 的节点。
3.  **落地**：`[Storage]` 日志显示，数据最终由 `51 0C...` 节点（即 node1 本身或其后继）在本地完成了持久化存储。

同理，查询时的 `[Lookup] Data found locally` 证明了请求精准地被路由到了持有数据的节点，验证了系统逻辑的闭环。

### 5.3 选做任务三：方法实现修改（节点发现与安全检测）

**1. 修改背景**
原始的 `join` 方法缺乏健壮性：它盲目地信任传入的引导节点（Bootstrap URL），且在网络拓扑变更时缺乏明显的生命周期提示。为了模拟真实分布式环境下的安全需求，我对节点加入逻辑进行了重构。

**2. 核心代码修改**
我对 `ChordImpl.java` 中**所有重载的 `join` 方法**进行了拦截修改，增加了“生命周期监控”和“安全握手检查”两个模块。

**模块 A：生命周期监控 (Lifecycle Monitoring)**
在 `create()` 和 `join()` 的入口处分别添加特定标识的日志，使管理员能清晰区分“创建新环”与“加入旧环”两种完全不同的行为。
*   创建时输出：`[Lifecycle] Creating a NEW Chord network...`
*   加入时输出：`[Lifecycle] Joining an existing network...`

**模块 B：安全握手检查 (Security Handshake)**
在建立连接前，增加对引导节点 URL 的合法性校验，并模拟了黑名单拦截机制。

**代码实现片段：**
```java
public final void join(URL bootstrapURL) throws ServiceException {
    // 1. 生命周期日志
    System.err.println("[Lifecycle] Node is joining... | Bootstrap: " + bootstrapURL);

    // 2. 安全握手协议模拟
    System.err.println(">>> [Security] Initiating handshake with bootstrap node...");
    
    // 检查 1: 空值校验
    if (bootstrapURL == null) throw new ServiceException("Bootstrap URL cannot be null!");
    
    // 检查 2: 黑名单拦截 (模拟拦截 0.0.0.0 非法IP)
    if (bootstrapURL.getHost().equals("0.0.0.0")) {
        System.err.println("!!! [Security] ERROR: Access Denied - Unsafe Node");
        throw new ServiceException("Access Denied.");
    }

    // 3. 握手通过
    System.err.println("[Security] Handshake successful. Proceeding to join...");
    
    // ... 原有连接逻辑 ...
}
```

**3. 验证方法**
通过 `create -names node1 -bootstraps node0` 命令触发加入流程。系统首先打印生命周期日志，随后执行安全检查，最后输出 `Handshake successful`，验证了修改逻辑的正确性。
![alt text](image-1.png)


---

## 6. 选做部分：架构改进方案

**方案名称：基于虚拟节点 (Virtual Nodes) 的负载均衡方案**

**1. 问题分析**
在当前的 Chord 实现中，每个物理节点只对应环上的一个 ID。由于哈希算法的随机性，可能导致某些节点负责的 Hash 范围远大于其他节点（数据倾斜）。此外，异构网络中，高性能服务器和低性能设备承担的任务量相同，造成资源浪费。

**2. 改进方案**
*   **虚拟化层**：不再将一个物理机器映射为一个 Chord 节点。
*   **多重映射**：每个物理机器（Physical Node）负责托管多个虚拟节点（Virtual Nodes）。例如，一台高性能服务器可以运行 100 个虚拟节点，而普通 PC 只运行 10 个。
*   **均匀分布**：这 100 个虚拟节点的 ID 通过 Hash 函数均匀分散在整个环上。

**3. 预期效果**
*   **解决数据倾斜**：通过大量的虚拟节点，数据分布的方差会显著降低，实现负载均衡。
*   **快速故障恢复**：当一台物理机器宕机时，它托管的 100 个虚拟节点的数据会分散迁移到环上不同的邻居节点，而不是全部压在某一个后继节点上，避免了网络风暴。

---

## 7. 实验结果与分析

1.  **功能验证**：系统成功实现了节点的动态加入、数据的分布式存储与检索。通过 `insert` 和 `retrieve` 操作验证了数据的一致性。
2.  **Finger Table 有效性**：通过 `refs` 命令观察到，随着节点增多，Finger Table 表项逐渐丰富，指向了环上不同距离的节点，验证了对数级路由结构的正确性。
3.  **源码修改效果**：通过修改日志输出，清晰地还原了 Chord 算法“在环上顺时针查找最近节点”的逻辑，使抽象的算法流程可视化，有助于排查路由错误。

## 8. 体会和建议

通过本次实验，我从理论到实践全面掌握了分布式存储系统的核心技术。
*   **体会**：
    *   Chord 算法设计的精妙之处在于仅利用局部信息（Finger Table）就能实现全局高效查找。
    *   分布式系统的调试比单机系统复杂得多，日志（Logging）是理解系统行为最重要的工具。
    *   在源码阅读过程中，学会了如何从入口函数（如 `create`, `insert`）顺藤摸瓜找到核心逻辑（`findSuccessor`）。
*   **建议**：
    *   在实验指导中可以增加关于数据多副本（Replication）实现的引导，这将有助于进一步理解高可用性设计。
---
