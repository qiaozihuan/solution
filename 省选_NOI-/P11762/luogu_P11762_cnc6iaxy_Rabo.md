算是对第一个题解的补充QWQ。

# 形式化题面
给你一个 $n$ 点 $m$ 边的无向图，在图上找到一个从 $s$ 开始长度不超过 $k$ 的路径，并选中一些边删除，满足对于任意边在经过时未被删除，并给出构造。

$n\leq 10^3$，$m\leq \frac{n(n-1)}2$，$k\geq n+m$。

# Subtask 1/2/3/4
其实前四个部分分完全可以放一起，因为有一种极其简单的 $k=2\times m$ 的构造。

即抽出任意一棵生成树，接着把非树边断掉任意一个节点（可以想象成悬挂的果实），再按 DFS 遍历树边，在到达每个节点的时候，把每个非树边“摘”一遍就可以了。

“摘”的流程：先走过非树边一遍，再返回一遍，顺便删掉就可以了。

期望得分：60pts。

# Subtask 5
~~看完前半部分，相信你一定理解了为什么出题人给了这一档这么多分。~~

首先注意到 $k=n+m$，很容易想到让非树边只走一次，但这就意味着直接 DFS 的思路将彻底失效。

注意到题目给了起点，且为路径。考虑加强要求至回路。

于是，回路启发我们往欧拉回路处思考。

但是 $k$ 的范围过小，意味着非树边只能走一遍，并删除。

又注意到，题目为有向图，这意味着我们可以将一条边一分为二，即过来一条，回来一条。

于是存在方案：如果生成树中孩子度数为奇数，那么将它与父亲节点再连接一条边。

由于总度数为偶数，必定可以找到一条欧拉回路。

最后用 Hierholzer 算法配合当前弧优化即可通过此题。

~~我可以说我赛场上忘记了 Hierholzer 并且场推失败最后只写了前四个吗。~~
# 代码
有很多实现比我更加精美的代码，我的代码仅供参考。
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=1007;
int in[N],n,m,k,s,u,v,f[N],ru[N*N],rv[N*N];
int use[N*N],t2[N*N];
int find(int u){return f[u]==u?u:f[u]=find(f[u]);}
vector<int>vt[N];
vector<int>ans2;
int ans,c[N][N];
void dfs(int u,int f){
	for(int v=1;v<=n;v++)
		if(v!=f&&c[u][v])
			dfs(v,u);
    if(in[u]&1)
            use[c[u][f]]++,ans++,in[u]++,in[f]++;
}
int cnt=2,x[N];
void dfs2(int u){
    for(int &o=x[u];o<vt[u].size();o++){
        int i=vt[u][o];
        int v=(u==ru[i])?rv[i]:ru[i];
        if(use[i]){
            --use[i];
            dfs2(v);
            ans2.push_back(i);
        }
    }
}
int ans1;
signed main(){
	cin>>n>>m>>k>>s;
	for(int i=1;i<=n;i++)f[i]=i;
	for(int i=1;i<=m;i++){
		cin>>u>>v;
        ru[i]=u,rv[i]=v;
		if(find(u)!=find(v))
           f[find(u)]=find(v),c[u][v]=c[v][u]=i,t2[i]=1;
        in[u]++,in[v]++;use[i]=1;
        vt[u].push_back(i);
        vt[v].push_back(i);
	}
    ans=m;
	dfs(s,0);
    dfs2(s);
    cout<<ans<<"\n";
    for(int i:ans2)
            cout<<i<<" "<<t2[i]<<"\n";
} 
```
