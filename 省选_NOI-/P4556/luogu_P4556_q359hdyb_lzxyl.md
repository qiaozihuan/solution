[P4556 【模板】线段树合并 / [Vani 有约会] 雨天的尾巴](https://www.luogu.com.cn/problem/P4556)

做法：线段树合并。

### 题目大意

给定一颗 $n$ 个节点的树，有 $m$ 次操作，每次选择两个节点 $(x,y)$，然后把从 $x$ 到 $y$ 的路径上（含 $x$ 和 $y$）的每个点的颜色 $z$ 的数量加一。求每个点拥有的颜色数量最多的颜色是什么。

注意：如果有多种颜色数量都是最多的，输出**编号最小的**一种。

### 算法介绍

本题的核心解法是**线段树合并**。

-   **线段树**：这里使用的是**动态开点的权值线段树**。对于树上的每个节点，我们都维护一棵线段树，用来记录以该节点为根的子树内，所有“救济粮”颜色（即类型 `z`）的出现次数。
-   **线段树合并**：是一种将两棵线段树对应节点的信息合并起来的算法。在树上，我们从叶子节点开始，通过 `merge` 操作，将子节点的线段树信息不断合并到父节点上，从而计算出父节点子树内的全局信息。

本题需要对树上的每条路径 $(x, y)$ 进行区间修改（颜色 $z$ 的计数 +1）。如果对每个节点都维护一个完整的计数数组，空间和时间都无法接受。而线段树合并配合树上差分，可以将路径修改转化为**四个单点修改**，并且合并的总复杂度为 $O(m \log V)$（$V$ 为颜色值域），是处理此类问题的经典高效做法。

### 正确性证明

**线段树合并的正确性：**

合并操作 `merge(x, y, l, r)` 遵循递归定义：

- 如果 $x$ 或 $y$ 为空，直接返回非空的那个。
- 如果到了叶子节点（$l==r$），将 $y$ 的计数值累加到 $x$ 上。
- 否则，递归合并左右儿子，然后用子节点信息更新当前节点 $x$。
  
这个过程会完整地将线段树 `y` 的所有有效信息归并到 `x` 中。从树的底部向上执行 `merge`，就能确保父节点的线段树包含了所有子节点的信息，从而得到该节点子树内的完整计数。

**时间复杂度证明：**

每次 `modify` 操作（即一个差分标记）会创建 $O(\log V)$ 个新节点。总共有 $4m$ 次 `modify`（每条路径产生 $4$ 个差分标记），所以总节点数约为 $4m \log V$。线段树合并的总时间复杂度和总节点数同阶，即为 $O(m \log V)$。在 $n,m\leq 10^5,V\leq 10^5$ 的数据范围下，该复杂度完全可以接受。

### 思路

倍增求 lca，然后做树上差分进行颜色数量的快速修改。

具体就是在点 $x,y$ 上增加一次颜色为 $z$ 的数量，设 $t=lca(x,y)$，然后在点 $t,f_{t,0}$ 上减去一次颜色为 $z$ 的数量（注意判断 $f_{t,0}$ 是否存在），最后通过线段树合并从叶子节点递归到根节点，计算出所有点的答案。

代码如下：
```cpp line-numbers
#include<bits/stdc++.h>
using namespace std;
const int N=1e5+10,M=5e6+10,maxn=1e5;
vector<int> q[N];
int f[N][20],dep[N];
void dfs(int x,int fa){
    f[x][0]=fa,dep[x]=dep[fa]+1;
    for(int i=1;i<20;i++) f[x][i]=f[f[x][i-1]][i-1];
    for(int i=0;i<q[x].size();i++){
        int y=q[x][i];
        if(y==fa) continue;
        dfs(y,x);
    } 
}
int lca(int x,int y){
	if(dep[x]<dep[y]) swap(x,y);
	int d=dep[x]-dep[y];
	for(int i=0;i<20;i++) if(d&(1<<i)) x=f[x][i];
	if(x==y) return x;
	for(int i=19;i>=0;i--) if(f[x][i]!=f[y][i]) x=f[x][i],y=f[y][i];
	return f[x][0];
}
int tr[M],col[M],ans[N];
int rt[M],ls[M],rs[M],idx;
inline void update(int x){
    int l=ls[x],r=rs[x];
    if(tr[l]>=tr[r]){
        tr[x]=tr[l];
        col[x]=col[l];
    }
    else{
        tr[x]=tr[r];
        col[x]=col[r];
    }
}
inline void modify(int &x,int l,int r,int p,int w){
	if(!x) x=++idx;
	if(l==r){
		tr[x]+=w;
		col[x]=p;
		return;
	}
	int mid=l+r>>1;
	if(p<=mid) modify(ls[x],l,mid,p,w);
	else modify(rs[x],mid+1,r,p,w);
	update(x);
}
inline void merge(int &x,int y,int l,int r){
	if(!x||!y){
		x+=y;
		return;
	}
	if(l==r){
		tr[x]+=tr[y];
		return;
	}
	int mid=l+r>>1;
	merge(ls[x],ls[y],l,mid),merge(rs[x],rs[y],mid+1,r);
	update(x);
}
void solve(int x,int fa){
    for(int i=0;i<q[x].size();i++){
    	int y=q[x][i];
    	if(y==fa) continue;
    	solve(y,x);
    	merge(rt[x],rt[y],1,maxn);
	}
	ans[x]=col[rt[x]];
	if(!tr[rt[x]]) ans[x]=0;
}
int main(){
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);
    int n,m;
    int x,y,z,t;
    cin>>n>>m;
    for(int i=1;i<n;i++){
        cin>>x>>y;
        q[x].push_back(y);
        q[y].push_back(x);
    }
    dfs(1,0);
    while(m--){
        cin>>x>>y>>z;
        modify(rt[x],1,maxn,z,1);
        modify(rt[y],1,maxn,z,1);
        t=lca(x,y);
        modify(rt[t],1,maxn,z,-1);
        if(f[t][0]) modify(rt[f[t][0]],1,maxn,z,-1);
    }
    solve(1,0);
    for(int i=1;i<=n;i++) cout<<ans[i]<<'\n'; 
    return 0;
}
```
