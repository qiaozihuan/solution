首先固定根的情况下会发现，对于任意三点 $u,v,r$，设三点分叉点为 $x$，则固定根下三个 LCA 中最深的是 $x$，另两个相等且较浅（或三个全为 $x$）。此处可以自己画图尝试。

![](https://cdn.luogu.com.cn/upload/image_hosting/84x5vrqy.webp)

设 $\operatorname{lca}(u,v)=x$，则当把根换成 $r$ 时，$u,v$ 仍然需要经过 $x$，所以

$$
\operatorname{lca}_r(u,v)=x
$$

由于异或相互抵消，所以

$$
\operatorname{lca}_r(u,v)=x=x\oplus y\oplus y=\operatorname{lca}(u,v)\oplus\operatorname{lca}(v,r)\oplus\operatorname{lca}(u,r)
$$

代入 $r=u\oplus v$，得到

$$
\operatorname{lca}_{u\oplus v}(u,v)=\operatorname{lca}(u,v)\oplus\operatorname{lca}(u,u\oplus v)\oplus\operatorname{lca}(v,u\oplus v)
$$

设

$$
T_1=\bigoplus_{u\lt v}\operatorname{lca}(u,v),\quad
T_2=\bigoplus_{u\lt v}\operatorname{lca}(u,u\oplus v),\quad
T_3=\bigoplus_{u\lt v}\operatorname{lca}(v,u\oplus v)
$$

则原式

$$
=T_1\oplus T_2\oplus T_3
$$

现在这个式子看着还不是很肥美，我们把 $T_3$ 变一下：令 $a=v,b=u$，则 $u\lt v$ 变为 $a\gt b$，项变为 $\operatorname{lca}(a,a\oplus b)$，得到

$$
T_3=\bigoplus_{u\gt v}\operatorname{lca}(u,u\oplus v)
$$

两边除了指标方向不一样，项的形式完全一样，所以可以合并：

$$
T_2\oplus T_3=\bigoplus_{u\ne v}\operatorname{lca}(u,u\oplus v)
$$

补上 $u=v$ 的项 $\operatorname{lca}(u,u\oplus u)=\operatorname{lca}(u,0)=0$（根取 $0$），不影响异或和：

$$
T_2\oplus T_3=\bigoplus_{u,v}\operatorname{lca}(u,u\oplus v)
$$

把 $u\oplus v$ 换成 $v$，异或和不变（不知道为什么的看下面 WHY ）：

$$
T_2\oplus T_3=\bigoplus_{u,v}\operatorname{lca}(u,v)
$$

:::info[WHY]
固定 $u$。当 $v$ 遍历所有节点时，$u\oplus v$ 也恰好遍历所有节点，只是顺序变了。

例如节点编号是 $0,1,2,3$，固定 $u=1$：

- $v=0$ 时 $u\oplus v=1$；
- $v=1$ 时 $u\oplus v=0$；
- $v=2$ 时 $u\oplus v=3$；
- $v=3$ 时 $u\oplus v=2$。

得到的结果 $1,0,3,2$ 正好还是 $0,1,2,3$ 这四个数，只是换了顺序。所以把所有 $\operatorname{lca}(u,u\oplus v)$ 异或起来，和把所有 $\operatorname{lca}(u,v)$ 异或起来，结果完全一样。
:::

把所有有序对按 $u\lt v$、$u\gt v$、$u=v$ 拆开：

$$
T_2\oplus T_3=\bigoplus_{u\lt v}\operatorname{lca}(u,v)\oplus\bigoplus_{u\gt v}\operatorname{lca}(u,v)\oplus\bigoplus_{u}u
$$

中间两块因 $\operatorname{lca}(u,v)=\operatorname{lca}(v,u)$ 相等，异或抵消，所以

$$
\boxed{T_2\oplus T_3=\bigoplus_{u}u}
$$

也就是一条对角线。

于是：

$$
\text{ans}=T_1\oplus(T_2\oplus T_3)=\bigoplus_{u\lt v}\operatorname{lca}(u,v)\oplus\bigoplus_{u}u=\bigoplus_{v\le u}\operatorname{lca}(u,v)
$$

接下来求 $T_1$。因为异或相消，所以只需要统计每个节点作为 LCA 出现次数的奇偶性，决定是否加入答案。

预处理子树大小：对每个节点 $x$，用 $x$ 子树内选两个不同点的方案数，减去两个点在儿子同一个子树的方案数，得到 $x$ 作为 LCA 的次数；奇数次就把 $x$ 异或进 $T_1$。

人话：把子树中非祖孙关系的节点配对即可算出 $T_1$。

代码很短。

```c++
#include<iostream> 
#include<vector>
#include<cmath>
#include<algorithm>
#include<set>
#define int long long

using namespace std;

int n,sz[3000005],fa[3000005];
vector<int>g[3000005];
void dfs(int u,int fm){
    sz[u]=1;fa[u]=fm;
    for(int v:g[u]){
        if(v==fm)continue;
        dfs(v,u);
        sz[u]+=sz[v];
    }
}
signed main(){
	int T;
	cin>>T;
	while(T--){
	    cin>>n;
	    n=pow(2,n);
	    for(int i=0;i<=n;i++)g[i].clear(),sz[i]=0,fa[i]=0;
	    for(int i=1;i<n;i++){
	        int u,v;
	        cin>>u>>v;
	        g[u].push_back(v);
	        g[v].push_back(u);
	    }
	    dfs(0,-1);
	    int ans=0;
	    for(int u=0;u<n;u++){
	        int c=sz[u]*(sz[u]+1)/2;
	        for(int v:g[u]){
	            if(v==fa[u])continue;
	            c-=sz[v]*(sz[v]+1)/2;
	        }
	        if(c%2==1)ans^=u;
	    }
	    cout<<ans<<endl; 		
	}

	return 0;
}
```
