## 题意简述

给定一个 $n$ 个点 $n$ 条边的连通无向图。每条边有正权。对于每个点，求它到所有其他点的最短距离中的最大值。

## 思路分析

该图可以看作一棵基环树，即一个环上挂着若干棵树。

要求一个点的最远点距离，分为两种情况：

1. 该点所属的子树内距离最远。
2. 不同子树之间距离最远。

因此可以分三步处理。

### 1. 找环

用拓扑排序剥掉所有度数为 $1$ 的点，剩下的度数 $>1$ 的点就是环上的点。

### 2. 环上处理

对每个环上的点，先向下 DFS 求出它挂着的树的 $\mathrm{down}_u$（从 $u$ 向子树走的最远距离）。

把环按顺序拉直成数组，复制一份，用前缀和记录环上距离。

对于环上每个点 $i$，它经过环到其他子树的最远距离为：

$$
\mathrm{best}_i = \max_{j \ne i,\ \mathrm{dist}(i,j) \le \frac{total}{2}} \left( \mathrm{down}_j + \mathrm{dist}(i,j) \right)
$$

其中 $\mathrm{dist}(i,j)$ 是环上两点间的最短距离。由于只考虑不超过半圈的点，可以用单调队列分别维护顺时针和逆时针两个方向，在 $O(L)$ 内求出每个点的 $\mathrm{best}_i$。

### 3. 换根 DP

从每个环上点出发，把它经过环得到的最远距离 $\mathrm{best}_i$ 作为“从父节点方向来的距离”传给它的树子节点，向下 DFS 计算出所有非环点的 $\mathrm{up}$ 和最终答案 $\mathrm{ans}$。

最终每个点的偏心距为：

$$
\mathrm{ans}_u = \max(\mathrm{down}_u, \mathrm{up}_u)
$$

## 算法步骤

### 1. 建图与找环

用链式前向星存边，统计每个点的度数。所有度数为 $1$ 的点入队，不断删除，最后度数 $>1$ 的点标记为环上点 $\mathrm{cr}_i=1$。

### 2. 提取环

从任意一个环上点出发，沿着环走一圈，记录节点顺序 $c$ 和相邻边权 $cw$，得到环长 $L$。

### 3. 计算树内最远距离 down

对每个环上点，调用 `dfs` 向下遍历，不经过环上其他点，计算 $\mathrm{down}_u$。

### 4. 断环成链

将环复制一份，得到长度 $2L$ 的数组 $a$ 和前缀和 $sum$，$total=sum_L$ 为环总长。

### 5. 单调队列求环上最远距离

对于每个环上点 $i$：

**顺时针：**

维护窗口内满足 $2 \times (sum_r - sum_i) \le total$ 的点，单调队列维护 $\mathrm{down}_{a_j} + sum_j$ 的最大值，得到：

$$
\mathrm{best}_i = \max(\mathrm{best}_i,\ \mathrm{down}_{a_j} + sum_j - sum_i)
$$

**逆时针：**

找到顺时针距离超过半圈的第一个位置 $l_2$，从 $l_2$ 开始维护 $\mathrm{down}_{a_j} - sum_j$ 的最大值，得到：

$$
\mathrm{best}_i = \max(\mathrm{best}_i,\ \mathrm{down}_{a_j} + total - (sum_j - sum_i))
$$

### 6. 换根 DP 向下传播

从每个环上点 $c_i$ 调用 $\mathrm{dfs\_up}(c_i, 0, \mathrm{best}_i)$，在 DFS 中：

- 记录 $\mathrm{up}_u=from$，$\mathrm{ans}_u=\max(\mathrm{down}_u, \mathrm{up}_u)$。
- 找出子节点中 $\mathrm{down}_v+w$ 的最大值 $mx1$ 和次大值 $mx2$，以及最大值对应的子节点 $son$。
- 对每个子节点 $v$，传递 $\mathrm{up}_v=w+\max(from, (v==son?mx2:mx1))$。

### 7. 输出答案

所有点的 $\mathrm{ans}$ 即为所求。

## 正确性证明

**引理 1**：基环树上任意两点间的最短路径，要么完全在某一棵挂着的子树内，要么经过环上的一段弧。

*证明*：基环树由环和挂在环上的树组成。若两点在同一棵子树内，最短路径在该子树内；若在不同子树，路径必须经过环，且环上走较短的弧。

**引理 2**：对于环上点 $i$，经过环到其他子树的最远距离为

$$
\mathrm{best}_i = \max_{j} \left( \mathrm{dist}(i,j) + \mathrm{down}_j \right)
$$

其中 $\mathrm{dist}(i,j) \le \frac{total}{2}$。

*证明*：从 $i$ 出发，经过环到达某个点 $j$ 后，可以继续深入 $j$ 挂着的子树，最远可达 $\mathrm{down}_j$。因此经过 $j$ 的最远距离为 $\mathrm{dist}(i,j)+\mathrm{down}_j$。对所有可能的 $j$ 取最大值即可。由于只考虑最短路径，$\mathrm{dist}(i,j)$ 取环上的最短距离，即不超过半圈。

**引理 3**：单调队列正确维护了窗口内的最大值。

*证明*：队列中元素按值递减排列，每次入队时弹出所有比当前值小的元素，保证队首始终为最大值；同时弹出左端点过期的元素。每个元素最多入队、出队一次，正确性由单调队列的标准性质保证。

**定理**：算法正确求出每个点的偏心距。

*证明*：对于环上点 $i$，其最远点要么在自身子树内（贡献 $\mathrm{down}_i$），要么经过环到达其他子树（贡献 $\mathrm{best}_i$），故 $\mathrm{ans}_i=\max(\mathrm{down}_i, \mathrm{best}_i)$。

对于非环点 $u$，其最远点要么在自身子树内 $\mathrm{down}_u$，要么经过父节点方向 $\mathrm{up}_u$，故 $\mathrm{ans}_u=\max(\mathrm{down}_u, \mathrm{up}_u)$。换根 DP 正确传播了父节点方向的贡献。因此每个点的 $\mathrm{ans}$ 都是正确的偏心距。

## 复杂度分析

- 时间：$O(n)$，每个点、每条边只被常数次遍历。
- 空间：$O(n)$。

## 注意事项

- 递归深度可能达到 $n=3 \times 10^5$，需要加栈扩展（代码中已加 `#pragma comment`，Linux 下可用 `ulimit -s unlimited` 或编译选项）。
- 环上最远距离必须同时考虑顺时针和逆时针两个方向，代码中用两个单调队列分别处理。
- 边权较大，使用 `long long`。

  
## 代码实现

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N=300005;               // 最大节点数
int n;
struct p{
    int to,nxt;
    ll w;
}e[N*2];                          // 边表，无向图要2倍节点数
int head[N],tot=0;                // 链式前向星头指针和边计数
void add(int en,int f,ll v){      // 加边
    e[++tot]={en,head[f],v};
    head[f]=tot;
}
int deg[N];                       // 度数，用于拓扑排序找环
bool cr[N];                       // 标记是否在环上
queue<int>q;

// 拓扑排序剥叶子，剩下的度数>1的点就是环上的点
void tp(){
    for(int i=1;i<=n;i++) if(deg[i]==1) q.push(i);
    while(!q.empty()){
        int u=q.front(); q.pop();
        for(int i=head[u];i;i=e[i].nxt){
            int v=e[i].to;
            if(--deg[v]==1) q.push(v);
        }
    }
    for(int i=1;i<=n;i++) if(deg[i]>1) cr[i]=1;
}

ll down[N],up[N],ans[N];          // down:子树内最远距离；up:父方向最远距离；ans:偏心距

// 第一遍DFS：从环上点向下，计算每棵树的down
void dfs(int u,int f){
    down[u]=0;
    for(int i=head[u];i;i=e[i].nxt){
        int v=e[i].to;
        ll w=e[i].w;
        if(v==f||cr[v]) continue; // 不进入环上其他点
        dfs(v,u);
        if(down[v]+w>down[u]) down[u]=down[v]+w;
    }
}

// 第二遍DFS：换根DP，计算up和ans
// from 表示从父节点方向过来的最远距离
void dfs_up(int u,int f,ll from){
    up[u]=from;
    ans[u]=max(down[u],up[u]);    // 当前点的偏心距
    ll mx1=-1,mx2=-1;             // 子节点中down+w的最大值和次大值
    int son=-1;                   // 最大值对应的子节点
    for(int i=head[u];i;i=e[i].nxt){
        int v=e[i].to;
        if(v==f||cr[v]) continue;
        ll t=down[v]+e[i].w;
        if(t>mx1){
            mx2=mx1;
            mx1=t;
            son=v;
        }else if(t>mx2){
            mx2=t;
        }
    }
    for(int i=head[u];i;i=e[i].nxt){
        int v=e[i].to;
        if(v==f||cr[v]) continue;
        // 从u出发不经过v的最远向下距离
        ll best=(v==son)?mx2:mx1;
        if(best<0) best=0;
        // 传递给子节点v
        dfs_up(v,u,e[i].w+max(from,best));
    }
}

vector<int>c;                     // 环上节点按顺序
vector<ll>cw;                     // 环上相邻边权
int L;                            // 环上节点个数

// 提取环：从任意环上点出发，沿环走一圈
void fc(){
    int s=-1;
    for(int i=1;i<=n;i++){
        if(cr[i]){ s=i; break; }
    }
    int u=s,pre=0;
    c.push_back(u);
    int nxt=0;
    while(nxt!=s){
        nxt=-1;
        for(int i=head[u];i;i=e[i].nxt){
            int v=e[i].to;
            if(cr[v]&&v!=pre){    // 找下一个环上点，避免回头
                nxt=v;
                cw.push_back(e[i].w);
                break;
            }
        }
        if(nxt==s) break;         // 回到起点，结束
        c.push_back(nxt);
        pre=u;
        u=nxt;
    }
    L=c.size();
}

vector<int>a;                     // 断环成链后的节点数组，长度2L
vector<ll>sum;                    // 前缀和，sum[i]表示a[0]到a[i]的环上距离
ll total;                         // 环总长

// 断环成链，并计算每棵树的down
void makeline(){
    for(int i=0;i<L;i++) dfs(c[i],0);   // 对每个环上点求down
    a.resize(2*L);
    sum.resize(2*L+1,0);
    for(int i=0;i<2*L;i++){
        a[i]=c[i%L];
        if(i>0) sum[i]=sum[i-1]+cw[(i-1)%L];
    }
    sum[2*L]=sum[2*L-1]+cw[(2*L-1)%L];
    total=sum[L];
}

// 单调队列求环上最远距离best[i]，并计算环上点答案，再向下换根
void solve(){
    vector<ll>best(L,0);          // best[i]:环上点i经过环到其他子树的最远距离
    deque<int>dq1,dq2;            // 两个单调队列，分别处理顺时针和逆时针
    int r1=0,l2=0,r2=0;
    for(int i=0;i<L;i++){
        // 顺时针方向：距离 <= total/2
        if(r1<i+1) r1=i+1;
        while(r1<i+L && 2*(sum[r1]-sum[i])<=total){
            ll val=down[a[r1]]+sum[r1];
            while(!dq1.empty() && down[a[dq1.back()]]+sum[dq1.back()]<=val){
                dq1.pop_back();
            }
            dq1.push_back(r1);
            r1++;
        }
        while(!dq1.empty() && dq1.front()<i+1) dq1.pop_front();
        if(!dq1.empty()){
            int j=dq1.front();
            best[i]=max(best[i], down[a[j]]+sum[j]-sum[i]);
        }
        // 逆时针方向：距离 <= total/2（即顺时针距离 >= total/2）
        if(l2<i+1) l2=i+1;
        while(l2<i+L && 2*(sum[l2]-sum[i])<total) l2++;
        if(r2<l2) r2=l2;
        while(r2<i+L){
            ll val=down[a[r2]]-sum[r2];
            while(!dq2.empty() && down[a[dq2.back()]]-sum[dq2.back()]<=val){
                dq2.pop_back();
            }
            dq2.push_back(r2);
            r2++;
        }
        while(!dq2.empty() && dq2.front()<l2) dq2.pop_front();
        if(!dq2.empty()){
            int j=dq2.front();
            best[i]=max(best[i], down[a[j]]+total-(sum[j]-sum[i]));
        }
    }
    // 环上点的答案先设为 max(down, best)
    for(int i=0;i<L;i++) ans[c[i]]=max(down[c[i]],best[i]);
    // 从每个环上点向下换根，传播best[i]
    for(int i=0;i<L;i++) dfs_up(c[i],0,best[i]);
}

int main(){
    #pragma comment(linker, "/STACK:1024000000,1024000000") // 扩展栈空间，防止递归爆栈
    ios::sync_with_stdio(false);
    cin.tie(0);
    cin>>n;
    for(int i=1;i<=n;i++){
        int u,v;
        ll w;
        cin>>u>>v>>w;
        deg[u]++; deg[v]++;       // 统计度数
        add(u,v,w); add(v,u,w);
    }
    tp();                         // 找环
    fc();                         // 提取环
    makeline();                   // 断环成链，求down
    solve();                      // 环上处理 + 换根
    for(int i=1;i<=n;i++) cout<<ans[i]<<" ";
    cout<<"\n";
    return 0;
}
```

本文在写作完成后使用 DeepSeek 进行了润色（数学公式的排版及定理证明的语言简洁化）。

完成后经人工修正。
