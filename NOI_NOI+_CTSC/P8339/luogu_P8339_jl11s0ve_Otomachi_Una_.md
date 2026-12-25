## B. 钥匙（keys）

码量题。

我们首先考虑只有一种颜色的情况。我们考虑这样的一个过程：

> 维护一个初始为空的栈 $S$，每次访问到一个节点：
>
> - 当前为宝藏：如果栈中还有钥匙，则用栈顶钥匙开锁。
> - 否则，把钥匙加入栈。

我们发现一个钥匙 $u$ 和一个宝藏 $v$ 是相配的，当且仅当满足下面条件：

- $u\to v$ 的路径上宝藏与钥匙数目相等。
- $u\to v$ 的路径上除了 $v$ 没有与 $u$ 相配的宝藏。

于是这个问题是简单的，我们只需要对每个钥匙 $u$ 进行 dfs，找到所有相配的宝藏 $v$。那么一个路径如果依次经过 $u,v$ 那么答案加一。

原问题变成了有 $\mathcal O(n)$ 的点对 $(u,v)$，问 $s\to t$ 路径上依次经过的点对的数目。我们考虑每个 $u,v$ 的贡献：

- 如果 $u,v$ 没有祖先关系，则 $s,t$ 必须依次为 $u,v$ 的子孙。
- 如果 $u$ 是 $v$ 的祖先，假设 $v$ 在 $u$ 儿子 $p$ 的子树内。则 $s$ 不能在 $p$ 子树内，$t$ 必须在 $v$ 子树内。
- 如果 $v$ 是 $u$ 的祖先，假设 $u$ 在 $v$ 儿子 $p$ 子树内。则 $s$ 必须在 $u$ 子树内，$t$ 不需不在 $p$ 子树内。

实现是简单的，拍成 dfs 序变成区间加了。

现在有多个颜色，只要建虚树就好了。

时间复杂度 $\mathcal O(n\log n)$，常数巨大。下面这份代码很慢。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define MP make_pair
mt19937 rnd(time(0));
const int MAXN=5e5+5;
int n,m;
int le[MAXN<<1],ri[MAXN<<1],ans[MAXN<<1];
vector<int> edg[MAXN],nd[MAXN],tre[MAXN],que[MAXN];
struct node{int l,r,d;};
vector<node> cot[MAXN]; 
int op[MAXN],col[MAXN];
int fa[20][MAXN],in[MAXN],out[MAXN],dep[MAXN],cnt[MAXN],tot=0;
int st[MAXN],top=0;
bool vis[MAXN];
bool insub(int x,int y){
	// return y is in x's subtree
	return in[x]<=in[y]&&out[y]<=out[x];
}
void ymh(int l,int r,int L,int R,int x){
	cot[l].push_back({L,R,x});
	cot[r+1].push_back({L,R,-x});
}
int findanc(int u,int v){
	for(int i=19;i>=0;i--) if((dep[u]-dep[v]-1)>>i&1) u=fa[i][u];
	return u;
}
void Add(int x,int y){
	// from x to y answer will add 1
	if(insub(x,y)){
		ymh(1,n,in[y],out[y],1);
		int p=findanc(y,x);
		ymh(in[p],out[p],in[y],out[y],-1);
	}else if(insub(y,x)){
		ymh(in[x],out[x],1,n,1);
		int p=findanc(x,y);
		ymh(in[x],out[x],in[p],out[p],-1);
	}else{
		ymh(in[x],out[x],in[y],out[y],1);
	}
} 
void dfs(int u,int f){
	in[u]=++tot;fa[0][u]=f;
	for(int i=1;i<20;i++) fa[i][u]=fa[i-1][fa[i-1][u]];
	for(int v:edg[u]) if(v!=f){
		dep[v]=dep[u]+1;
		dfs(v,u);
	}
	out[u]=tot;
}
void dfs1(int rt,int u,int f,int i){
	if(cnt[u]==0){
		Add(rt,u);
		return;
	}
	for(int v:tre[u]) if(v!=f){
		cnt[v]=cnt[u]+(col[v]==i)*(op[v]==1?1:-1);
		dfs1(rt,v,u,i);
	}
	return;
}
int LCA(int u,int v){
	if(dep[u]<dep[v]) swap(u,v);
	for(int i=19;i>=0;i--) if((dep[u]-dep[v])>>i&1) u=fa[i][u];
	if(u==v) return u;
	for(int i=19;i>=0;i--) if(fa[i][u]!=fa[i][v]) u=fa[i][u],v=fa[i][v];
	return fa[0][u];
}
struct BIT{
int a[MAXN];
void add(int x,int d){while(x<=n){a[x]+=d;x+=(x&-x);}}
int ask(int x){int r=0;while(x){r+=a[x];x-=(x&-x);}return r;}
}T;
int main(){
	ios::sync_with_stdio(false);
//	freopen("keys4.in","r",stdin);
//	freopen("keys.out","w",stdout);
	cin>>n>>m;
	for(int i=1;i<=n;i++){
		cin>>op[i]>>col[i];
		nd[col[i]].push_back(i);
	}
	for(int i=1;i<n;i++){
		int u,v;cin>>u>>v;
		edg[u].push_back(v);
		edg[v].push_back(u); 
	}
	dep[1]=1;dfs(1,0);
	for(int i=1;i<=n;i++) if(!nd[i].empty()) {
		vector<int> vir;
		auto add=[&](int x,int y){
			tre[x].push_back(y);
			tre[y].push_back(x);
			vir.push_back(x);vir.push_back(y);
		};
		sort(nd[i].begin(),nd[i].end(),[&](int x,int y){return in[x]<in[y];});
		st[top=1]=1;
		for(int j:nd[i]) if(j!=1) {
			vir.push_back(j); 
			int p=LCA(st[top],j);
			if(p==st[top]){
				st[++top]=j;
			}else{
				while(dep[st[top-1]]>=dep[p]){
					add(st[top],st[top-1]);
					top--;
				} 
				if(st[top]==p){
					st[++top]=j;
				}else{
					add(st[top],p);
					st[top]=p;
					st[++top]=j;
				}
			}
		}
		while(top>1){
			add(st[top],st[top-1]);
			top--;
		}
		for(int j:nd[i]) if(!vis[j]&&op[j]==1){
			vis[j]=true;
			cnt[j]=1;dfs1(j,j,0,i);
		}
		for(int j:vir) tre[j].clear();
	}
	for(int i=1;i<=m;i++){
		cin>>le[i]>>ri[i];
		que[in[le[i]]].push_back(i);
	}
	for(int i=1;i<=n;i++){
		for(auto j:cot[i]){
			T.add(j.l,j.d);
			T.add(j.r+1,-j.d);
		}
		for(int id:que[i]){
			ans[id]=T.ask(in[ri[id]]);
		}
	}
	for(int i=1;i<=m;i++) cout<<ans[i]<<endl;
	return 0;
}
```
