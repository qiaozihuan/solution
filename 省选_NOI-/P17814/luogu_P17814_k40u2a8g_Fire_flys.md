树上启发式合并模板。

首先我们有一个显然的思路：枚举 LCA，然后计算每个点 $u$ 作为 LCA 对答案的贡献。

然后就是一个非常经典的做法，先存好重儿子 $son_u$ 的信息，然后枚举轻儿子 $v$ 及其子树内的所有点，计算每个轻儿子对答案的贡献，计算完撤销轻儿子信息，保留重儿子信息即可。时间复杂度是 $O(n\log n)$ 的。

然后讲一下怎么算贡献，发现当枚举轻儿子里一个点 $x$ 的时候，我们已经定下来了两个点 $u$ 和 $x$，那么 $y$ 会有限制。

最短路径不超过 $k$，则有：

$$
dep_x+dep_y-2\times dep_u\le k
$$

然后由于这个 $y$ 要在 $u$ 子树内，所以：

$$
dep_u+1\le dep_y\le k+2\times dep_u-dep_x
$$

然后还有一个权值的限制，也就是：

$$
v_y=2v_u-v_x
$$

那么只需要满足上述两个条件，$(x,y)$ 就是一个合法点对，然后由于 $(x,y)$ 和 $(y,x)$ 是两个不同的点对，最终答案乘以二即可。

想到这里我第一时间想直接上树套树维护，但是三只老哥过不去。

发现第二个限制是个等式但第一个限制是不等式，考虑对每个权值 $v_i$ 单独开一棵树状数组，把深度离散化再存进去，然后修改的时候就是在某个权值上的深度进行修改，查询就是在某个权值的树状数组上面找一个深度的范围里有多少点就可以了。

时间复杂度 $O(n\log^2n)$。

::::info[参考代码]
```
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=4e5+10;
int n,k,dep[N],dfn[N],siz[N],tim[N],num=0,son[N];
int a[N],ans=0;
vector<int> g[N],T[N],t[N];//T记录每一个权值的树状数组，然后在dep那里搞一个1
inline int lowbit(int x){
	return x&(-x);
}
void update(int x,int y,int d){
	int j=lower_bound(T[x].begin(),T[x].end(),y)-T[x].begin()+1;
	for(;j<=T[x].size();j+=lowbit(j))t[x][j]+=d;
} 
int ask(int x,int y){
	if(!T[x].size())return 0;
	//cout<<"x="<<x<<" y="<<y<<"\n";
	int j=upper_bound(T[x].begin(),T[x].end(),y)-T[x].begin();
	int res=0;
	for(;j;j-=lowbit(j))res+=t[x][j];
	return res;
}
void dfs(int u,int fa){
	dep[u]=dep[fa]+1;
	siz[u]=1;son[u]=0;
	dfn[u]=++num;
	tim[num]=u;
	for(int v:g[u]){
		if(v==fa)continue;
		dfs(v,u);
		siz[u]+=siz[v];
		if(!son[u]||siz[son[u]]<siz[v])son[u]=v;
	}
}
void dfs2(int u,int fa,bool flag){
	for(int v:g[u]){
		if(v==fa||v==son[u])continue;
		dfs2(v,u,0);
	}
	if(son[u])dfs2(son[u],u,1);
//	cout<<"u="<<u<<" fa="<<fa<<"\n";
	update(a[u],dep[u],1);
	for(int v:g[u]){
		if(v==fa||v==son[u])continue;
		for(int j=dfn[v];j<=dfn[v]+siz[v]-1;j++){
			int x=tim[j];
			int L=dep[u]+1,R=k+2*dep[u]-dep[x];
			if(R<=0||L>R)continue;
			ans+=ask(2*a[u]-a[x],R)-ask(2*a[u]-a[x],L-1);
		}
		for(int j=dfn[v];j<=dfn[v]+siz[v]-1;j++){
			int x=tim[j];
			update(a[x],dep[x],1);
		}
	}
	if(!flag){
		for(int j=dfn[u];j<=dfn[u]+siz[u]-1;j++){
			int x=tim[j];
			update(a[x],dep[x],-1);
		}
	}
}
bool bz[N];
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n>>k;
	for(int i=1;i<=n;i++)cin>>a[i],a[i]++;
	for(int i=2,fa;i<=n;i++){
		cin>>fa;
		g[i].push_back(fa);
		g[fa].push_back(i);
	}
	dfs(1,0);
	for(int i=1;i<=n;i++)T[a[i]].push_back(dep[i]);
	for(int i=1;i<=n;i++){
		if(!bz[a[i]]){
			sort(T[a[i]].begin(),T[a[i]].end());
			T[a[i]].erase(unique(T[a[i]].begin(),T[a[i]].end()),T[a[i]].end());
			t[a[i]].resize(T[a[i]].size()+2);
			bz[a[i]]=1;			
		}
	//	cout<<"t["<<a[i]<<"].size()="<<t[a[i]].size()<<"\n";
	}
	dfs2(1,0,0);
	cout<<ans*2<<"\n";
	return 0;
}
/*3 2
2 1 3
1 1


5 2
2 1 3 0 1
1 1 2 2

8 2
5 5 5 5 5 5 5 5
1 1 1 1 1 1 1

8 4
10 5 15 8 12 7 13 10
1 1 2 2 3 3 4
*/
```

::::
