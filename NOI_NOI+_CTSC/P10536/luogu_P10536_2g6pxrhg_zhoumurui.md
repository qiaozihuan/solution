### 题面展示

题面十分抽象，上原文吧。

> 给你一棵有 $n$ 个结点的以 $1$ 为根的树 $T$，第 $i$ 个结点有一个颜色 $c_i$，${\tt a} \le c_i \le {\tt z}$，和一个值 $P_i$。
> 
> 对于每一个点 $x$，**从它到它子树中每一个点**（注意顺序是从它本身到子树中的点）都有一条路径，一共有子树的大小条路径。
> 
> 现在忽略掉这些路径中的第 $2$ 到第 $P_x$ 个的点，特别地，若 $P_x = 1$ 则不忽略任何点。将忽略后的路径当作一个序列，序列中每个点的权值为路径上点的 $c_i$，求**每一个点的所有序列最长不下降子序列长度的最大值**。
> 
> 注： 若有路径 $j$ 上的节点数 $len_j < P_x$，则相当于忽略这条路径上除第一个点外的所有点。

### 解题思路

给楼上的题解们一个更详细的解释。

设 $f_{u,i}$ 为满足下面条件的序列数量：

- 是 $u$ 的一条路径的子序列。（路径即题目描述中的定义）
- 单调不降。
- 首项为 $i$。

状态转移方程容易得出，这个 DP 的时间复杂度是 $O(nV)$，$V$ 为值域即 26。

对于每个 $u$，在它的路径里忽略第 $2$ 到第 $P_u$ 个点，就是只保留它的 **$P_u$ 级子孙**的路径，**并在它们前面都插上一个 $u$。**

那么答案就是下面两个数中取较大值：
- 对于 $i < c_u$，所有 $u$ 的 $P_u$ 级子孙 $v$ 的 $f_{v,i}$ 的最大值；
- 对于 $i \ge c_u$，所有 $u$ 的 $P_u$ 级子孙 $v$ 的 $f_{v,i}$ 的最大值加一。

**结论** 一个点 $u$ 的子树中所有点在 dfs 序中连续出现。

考虑对于每个颜色 $i$ 分别开一个数据结构。数据结构需要维护的信息有：

- 添加一个键值对。
- 告诉 $k$，在满足键不小于 $k$ 的键值对中求最大的值。

我们先考虑它怎么用，再来想它怎么实现的问题。在一个点 $u$ 的子树遍历完了之后，它的 $f_{u,i}$ 自然也求完了，我们将 $(dfn_u,f_{u,i})$ 插入第 $i$ 个数据结构中。这时，**已经遍历完毕的点中 $dfn_v \ge dfn_u$ 的恰好是 $u$ 子树中的所有点**。用 $dfn_u$ 给每个数据结构都查询一遍就得出 $u$ 的答案。

接下来考虑数据结构如何实现。~~主席树当然没有问题~~，可是常数和代码量都过大。我在题解区看到一个精妙的发明：

**单调栈+二分**。开两个 `vector` 把键值对存下来。加入一个键值对的时候，如果栈顶的值不大于新加入的值，那么就将栈顶弹出。

**结论** 存储的键始终递增。

**证明** 由单调栈的性质，存储的植始终递减。由于按后序遍历的顺序加入键值对，假如有相邻两位满足底下的键大于上面的键，那么上面一定是底下的祖先，上面的值就一定不小于底下的值，矛盾。

既然存储的键始终递增，值始终递减，那么查询自然是一个二分就可以了。

### 代码展示

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int n,p[100005];
char c[100005];
int h[100005],e[200005],ne[200005],idx;
void add(int u,int v){
    e[++idx]=v;
    ne[idx]=h[u];
    h[u]=idx;
}
int ans[100005];
int dfn[100005],dep[100005],tim;
int f[100005][26];
struct ds{
vector<int> v,num;
void Insert(int x,int y){
    while (!num.empty()&&num.back()<=y){
        v.pop_back();
        num.pop_back();
    }
    v.push_back(x),num.push_back(y);
}
int Query(int x){
    if (v.empty()||x>v.back())return 0;
    int k=lower_bound(v.begin(),v.end(),x)-v.begin();
    return num[k];
}
}t[200005][26];
void dfs(int u,int fa){
    dfn[u]=++tim;
    dep[u]=dep[fa]+1;
    int now=0,D=dep[u]+p[u];
    for (int i=h[u];i;i=ne[i]){
        int v=e[i];
        if (v==fa)continue;
        dfs(v,u);
        for (int i=0;i<26;i++){
            f[u][i]=max(f[u][i],f[v][i]);
        }
    }
    for (int i=c[u]-'a';i<26;i++)now=max(now,f[u][i]);
    f[u][c[u]-'a']=now+1;
    for (int i=0;i<26;i++){
        t[dep[u]][i].Insert(dfn[u],f[u][i]);
    }
    for (int i=0;i<26;i++){
        ans[u]=max(ans[u],t[D][i].Query(dfn[u])+(i>=c[u]-'a'));
    }
}
signed main(){
    cin>>n;
    for (int i=1;i<=n;i++)cin>>p[i];
    for (int i=1;i<=n;i++)cin>>c[i];
    for (int i=1;i<n;i++){
        int x,y;
        cin>>x>>y;
        add(x,y);
        add(y,x);
    }
    dfs(1,0);
    for (int i=1;i<=n;i++){
        cout<<ans[i]<<"\n";
    }
    return 0;
}
```
