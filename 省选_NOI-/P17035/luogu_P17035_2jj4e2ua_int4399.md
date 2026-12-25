模拟赛神秘 T1，狙掉所有大手子。

我们考虑先建出来 dfs 树，这样只有返祖边了。要求分成两个大小相等的点集 $A,B$ 并且 $A,B$ 之间没有边，发现应该是图的边数越多我们构造越困难，我们不妨令每个点 $u$ 和它的每个祖先都有连边，看看怎么办。如果我们会做这个，那么限制更弱显然也能做。

一个性质就是此时一个 $A$ 类点的祖先要么在链上，要么也是 $A$ 类点。也就是我们枚举链时，链一定要经过根，否则根填某个颜色的话就不满足上述限制。

接下来怎么做？这个链还是很难去拆开。再加强限制，我们令这条链一定是根链，再去看能不能构造（赛时通过观察大样例，发现所有链的开头都是 $1$，于是想到令链是根链应该是有解的）。你会发现根链这个限制是比较厉害的，类似于链剖分的结构，每个在链上的点要么钦定一个儿子继续向下，要么钦定子树内全部是一个颜色。

我们考虑这样一个过程，初始我们钦定所有点均属于 $B$，然后进行 dfs，若当前在 $u$，对于每个儿子 $v$：

- $|A|+siz_v<|B|-siz_v$，我们直接把子树 $v$ 划到集合 $A$。
-  $|A|+siz_v=|B|-siz_v$ 得到一组解，返回。
-  $|A|+siz_v>|B|-siz_v$，即 $|B|-|A|<2siz_v$，我们把根链往下延一下。

发现我们这样一定能得到一组合法解，因为最后不可能是第三种情况，因为走到叶子满足两边的差是 $1$，我们令叶子接到链上即可；也不可能是第一种情况，因为不可能把所有儿子的 $siz$ 都划过去还是小，因为任意时刻都满足 $|B|-|A|<2siz_u$。

因此我们得到了任意树取根链的一个解，所以取根链是对的。复杂度是 $O(n)$。这样的题为啥只有绿？感觉不是很容易想到一步转化。

```
#include<bits/stdc++.h>
using namespace std;
const int N=2e5+5;
int n,m,siz[N],vis[N];
vector<int> p[N],son[N],A,P;
void dfs(int u){siz[u]=1;for(int v:p[u])if(!siz[v]) dfs(v),siz[u]+=siz[v],son[u].push_back(v);}
void putA(int x){A.push_back(x);for(int v:son[x]) putA(v);}
void redfs(int u,int l,int r){
	P.push_back(u);
	if(l==r){return;}
	for(int v:son[u]){
		if(l+siz[v]<r-siz[v]) l+=siz[v],r-=siz[v],putA(v);
		else if(l+siz[v]==r-siz[v]){putA(v);return;}
		else{redfs(v,l,r-1);return;}
	}
}int main(){
	freopen("find.in","r",stdin);
	freopen("find.out","w",stdout);
	cin>>n>>m;
	for(int i=1,a,b;i<=m;i++) cin>>a>>b,p[a].push_back(b),p[b].push_back(a); 
	dfs(1),redfs(1,0,n-1);
	cout<<P.size()<<' '<<A.size()<<'\n'; 
	for(int v:P) vis[v]=1,cout<<v<<' ';cout<<'\n';
	for(int v:A) vis[v]=1,cout<<v<<' ',cout<<'\n';
	for(int i=1;i<=n;i++)if(!vis[i]) cout<<i<<' ';
	return 0;
}
```
