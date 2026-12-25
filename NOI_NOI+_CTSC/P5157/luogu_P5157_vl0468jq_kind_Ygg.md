一种不太牛的做法。

题目是 @[GCSG01](https://www.luogu.com.cn/user/1032267) 找到的，然后在 CSP-S2026 的考前给我讲了一下，但是感觉哪个做法的切入点不是很好想（其实是我菜），然后自己想了一个不一样的做法。
## 题目大意
给出一颗无根树，并且有 $m$ 对限制条件形如 $(a_i,b_i)$ 表示 $a_i$ 号点要在 $b_i$ 号点之前删，每次删的点一定是满足所有限制条件的叶子节点，然后要求每个点是否能最后被删。
## 思路
题意已经被转化成上面那个样子了，我们考虑什么时候一个点可以最后被删，手玩一下样例会发现对于整颗树以其为根，所有限制条件不存在 $a_i$ 是 $b_i$ 的祖先（因为这样的话，作为祖先节点 $a_i$ 一定会比 $b_i$ 后删，不然 $a_i$ 根本不能成为叶子节点，就会和限制条件矛盾），直接做是 $O(n^2+nm\log n)$ 的，也是直接爆了好吧。

如何用更加优秀的时间复杂度刻画上面那个东西，既然对于每个点是不好考虑的，不妨将注意力移到限制上，也就是说，每个限制会使得哪一部分的点无解，我们对于限制进行 $a_i\rightarrow b_i$ 的连边操作，由于这些边不是树边，类比 tarjan，分成 3 种边（横叉边，返租边，子树边）考虑。


对于横叉边，若 $rt$（即根节点）变成 $a_i$ 子树内就无解；返租边，同横叉边；子树边，会使得除 $b_i$ 所在的 $a_i$ 的子结点 $v$ 的子树中的点以外（也就是在 $a_i$ 和 $b_i$ 所在链上的 $a_i$ 子结点），全都不合法。上面这些东西都是对于一棵子树进行操作，因此只要打个差分 `tag` 即可，具体实现要判断子树边需要倍增，因此复杂度是 $O(n+m\log n)$，非常不牛，不会线性。

但是，还没有做完，还需要考虑如果限制绕成了环，那就全部无解了，所以再用拓扑排序判一下就行了。
## Code
```cpp
#include<bits/stdc++.h>
#define int long long 
using namespace std;
int n,m;
int u,v;
const int N=1e5+5;
vector<int> ed[N];
vector<int> lim[N];
int d[N],dep[N],fa[N][20];
int deg[N];
int que[N],fr,bk,del;
void dfs(int x,int f){
	fa[x][0]=f;
	dep[x]=dep[f]+1;
	for(auto v:ed[x]){
		if(v==f) continue;
		dfs(v,x);
	}
}
int jump(int u,int Dep){
	int val=dep[u]-Dep;
	if(val<0) return 0;
	for(int i=18;i>=0;i--)
		if((1ll<<i)<=val){
			u=fa[u][i];
			val-=(1ll<<i);
		}
	return u;
}
void dfs3(int x){//还原
	d[x]+=d[fa[x][0]];
	for(auto v:ed[x]){
		if(v==fa[x][0]) continue;
		dfs3(v);
	}
}
void topo(){
	fr=1,bk=0;
	for(int i=1;i<=n;i++)
		if(!deg[i])
			que[++bk]=i;
	while(fr<=bk){
		int u=que[fr];
		del++,++fr;
		for(auto v:lim[u]){
			deg[v]--;
			if(!deg[v]) que[++bk]=v;
		}
	}
}
signed main(){
	cin>>n>>m;
	for(int i=1;i<n;i++){
		cin>>u>>v;
		ed[u].push_back(v);
		ed[v].push_back(u);
	}//连边（树边）
	dfs(1,0);//处理 fa 和 deep
	for(int i=1;i<=m;i++){
		cin>>u>>v;
		lim[u].push_back(v);
		deg[v]++;
	}//连边（限制边）
	topo();
	if(del<n){
		for(int i=1;i<=n;i++) cout<<0<<'\n';
		exit(0);
	}//跑拓扑排序判断是否存在限制环
	for(int j=1;j<=18;j++)
		for(int i=1;i<=n;i++)
			fa[i][j]=fa[fa[i][j-1]][j-1];//处理倍增数组
	for(int i=1;i<=n;i++)
		for(auto v:lim[i]){
			if(jump(v,dep[i])==i) d[1]++,d[jump(v,dep[i]+1)]--;
			else d[i]++;
			break;
		}
	dfs3(1);
	for(int i=1;i<=n;i++) cout<<(d[i]?0:1)<<'\n';
	return 0;
}
```
