## 前言

这是一篇引导性题解，可能比较啰嗦。

看提示，先想想这三个问题。
:::info
1. 题目问的是什么？
2. 把 $A$ 变成 $B$ 的实质是什么？
3. 一个区间能用几次？
:::
## 本质
我们先单独看 $A$，$B$ 的每一位。

把 $A$ 变成 $B$，**本质是每一位要不要被翻**。
:::info
想想，如果每一位相同要翻几次？不相同呢？
:::
---
:::success

相同的要翻**偶数次**。

不同的要翻**奇数次**。

很容易想到用异或操作来表示 $A$，$B$ 中每一位是否相同。

设 $D_i=A_i\oplus B_i$：

- $D_i=1$：第 $i$ 位必须被翻**奇数次**。
- $D_i=0$：第 $i$ 位必须被翻**偶数次**。

问题变成：选一些区间，让每一位被覆盖次数的奇偶性等于 $D_i$。

但区间一盖就是一整段，不好处理。
:::
## 关键性质
:::info
一次区间翻转会改一整段 $D_l\cdots D_r$，太散。

**想想**：有没有办法把“改一整段”变成“只改几个点”？  
提示：观察相邻两项的关系，构造一个新数组记录“相邻是否不同”，看看一次区间翻转在它上面改了几个位置。
:::
:::success
**没错就是差分数组。**

我们用 $C$ 来表示，即
$$
C_1=D_1,\quad C_i=D_i\oplus D_{i-1},\quad C_{n+1}=D_{n+1} \oplus D_n
$$
补 $D_0=D_{n+1}=0$ 是为了**让公式统一、边界不特判**：

- $C_1=D_1\oplus D_0=D_1$，$C_{n+1}=D_{n+1}\oplus D_n=D_n$，不用单独写特例；
- 翻转贴边的区间 $[1,r]$ 或 $[l,n]$ 时，也仍然只改 $C_l$ 和 $C_{r+1}$，不用讨论边界。

逻辑上，$D_0,D_{n+1}$ 本来就没有字符，需求自然是 $0$。

> 这样翻转 $[l,r]$，在 $C$ 上只有 $C_l$ 和 $C_{r+1}$ 会异或 $1$，其他全不变。

为什么？

逐项看 $C_i=D_i\oplus D_{i-1}$：

- $i=l$：$D_l$ 变了，$D_{l-1}$ 没变 $\Rightarrow$ $C_l$ 异或 $1$；
- $l<i\le r$：$D_i$ 和 $D_{i-1}$ 都变了，异或中两个 $1$ 抵消 $\Rightarrow$ $C_i$ 不变；
- $i=r+1$：$D_r$ 变了，$D_{r+1}$ 没变 $\Rightarrow$ $C_{r+1}$ 异或 $1$；
- 其余 $i$：$D_i,D_{i-1}$ 都没变 $\Rightarrow$ $C_i$ 不变。

所以只有两个边界 $C_l$ 和 $C_{r+1}$ 变化，中间全被抵消。
:::
---
到这里，你应该也能回答出一开始的第三个问题了：

很显然一个区间**最多选一次**，因为选两次就相当于白选。
## 关键转换
:::info
我们费劲心思用差分数组来将一个区间的修改，改成**两个点的修改**，有什么用呢？

- 如果有一个东西，天然表示“两个点连在一起、互相影响”，你会想到什么？
- 那**用一次区间**是不是就等价于**在两点之间连一下**？  
- 很多次操作叠加后，每个点被标记了几次，在图里对应的是什么量？
:::
:::success
没错，就是图。

于是这题被转化成了一个图论建模题。

$$
(l,\ r+1)
$$
选这条边就等价于用这个区间。

**选这条边等价于用这个区间，即在两端各打一个标记。**

问题变成：

> 在图上选若干条边，使每个点 $i$ 的**度数奇偶性**等于 $C_i$。

---
:::
## 考虑无解
:::info
注意到每选一条边，就相当于标记两个端点，那总标记的数量可能出现奇数次吗？
:::
:::success

一个连通块里，每选一条边，两个端点各被标记一次，所以总标记数永远是**偶数**。

那**要被标记奇数次**的点就只能有**偶数个**。设 $S$ 为任意连通块的点集，则必须满足

$$
\sum_{i\in S} C_i \equiv 0 \pmod 2
$$

若存在连通块 $S$ 使得 $\sum_{i\in S} C_i \not\equiv 0 \pmod 2$，就无解，全输出 $0$。

即：

**原图可行当且仅当对所有连通块 $S$，都有 $\displaystyle\sum_{i\in S} C_i \equiv 0 \pmod 2$。**

---
:::
## 删边

:::info
题目问“禁用一条边还能不能把 $A$ 变成 $B$”，而前面已经知道可行性取决于各连通块 $C$ 的异或和。于是问题自然转化为：删掉这条边后，剩下的每个连通块中 $C$ 的异或和是否都为 $0$。

那删一条边会影响什么？关键看这条边删掉后，连通块会不会被切开。可以用什么算法？
:::

:::success
对！用 Tarjan 判桥。

- 如果这条边**不是桥**：删掉后图仍然连通，连通块没变，异或和还是 $0$，输出 $1$。
- 如果这条边**是桥**：删掉后分裂成两个连通块，设两块的异或和分别为 $X,Y$。由于原来整体异或和为 $0$，即

$$
X\oplus Y=0 \quad\Longrightarrow\quad X=Y
$$

所以两块要么都为 $0$，要么都不为 $0$。于是只需判断其中一块的异或和是否为 $0$：

$$
X=0 \iff Y=0
$$

是 $0$ 输出 $1$，否则输出 $0$。
:::
## 代码细节与复杂度
可以在判桥时用 $sub$ 顺便把子树异或和算好，最后统一判。用边编号 $id$ 跳父边，防止重边误判。多测记得清空。

注意：点数是 $n+1$；区间读入后 `r++`；差分补 $D_0=D_{n+1}=0$ 方便处理边界。

每组 $O(n+m)$，总数据 $\sum n,\sum m\le 2\times 10^5$，总 $O(\sum n+\sum m)$。空间 $O(n+m)$。
:::success[参考代码]

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long 
const int N=2e5+5;
int n,m;
string A,B;
int D[N],C[N];
struct edg{
    int to,id,nxt;   // id 是原始区间编号，用来跳父边、标记桥
}e[N*2];
int head[N];
int cnt;
int dfn[N],low[N],pos;
int sub[N];          // 子树 C 的异或和
int isbridge[N],bridgeson[N],ans[N];  // bridgeson[id] 记桥的儿子端
void add(int u,int v,int id){
    e[++cnt]={v,id,head[u]};
    head[u]=cnt;
}
void Tarjan(int u,int pe){        // pe = 父边编号，不是父顶点
    dfn[u]=low[u]=++pos;
    sub[u]=C[u];                  // 先只算自己
    for(int i=head[u];i;i=e[i].nxt){
        int v=e[i].to;
        int id=e[i].id;
        if(id==pe) continue;      // 用边编号跳父边，重边不会被误跳
        if(!dfn[v]){
            Tarjan(v,id);
            sub[u]^=sub[v];       // 后序合并儿子子树异或和
            low[u]=min(low[u],low[v]);
            if(low[v]>dfn[u]){    // 桥
                isbridge[id]=1;
                bridgeson[id]=v;  // 记录桥的儿子端，后面用来找 sub
            }
        }
        else{
            low[u]=min(low[u],dfn[v]);
        }
    }
}
void solve(){
    cin>>n>>m;
    cin>>A>>B;
    for(int i=1;i<=n+1;i++){      // 注意点数是 n+1
        head[i]=0;                // 多测必须清空
        dfn[i]=low[i]=sub[i]=0;
    }
    cnt=pos=0;
    for(int i=1;i<=m;i++){
        isbridge[i]=0;
        bridgeson[i]=0;
    }
    for(int i=1;i<=n;i++)
        D[i]=(A[i-1]-'0')^(B[i-1]-'0');   // 第 i 位要不要翻奇数次
    C[1]=D[1];
    for(int i=2;i<=n;i++) C[i]=D[i]^D[i-1];   // 差分
    C[n+1]=D[n];                               // 补 D[n+1]=0
    for(int i=1;i<=m;i++){
        int u,v;
        cin>>u>>v;
        v++;                       // 区间 [l,r] -> 边 (l, r+1)
        add(u,v,i);
        add(v,u,i);
    }
    bool bad=0;
    for(int i=1;i<=n+1;i++){
        if(!dfn[i]){
            Tarjan(i,0);
            if(sub[i]) bad=1;      // 连通分量异或和不为 0，全死
        }
    }
    if(bad){
        for(int i=1;i<=m;i++) cout<<'0';
        cout<<"\n";
        return;
    }
    for(int i=1;i<=m;i++){
        if(!isbridge[i]) ans[i]=1;                 // 非桥，删了不影响连通性
        else ans[i]=(sub[bridgeson[i]]==0);        // 桥，看儿子侧子树异或和
    }
    for(int i=1;i<=m;i++) cout<<ans[i];
    cout<<"\n";
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    int T;
    cin>>T;
    while(T--) solve();
    return 0;
}
