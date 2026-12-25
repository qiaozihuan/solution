板题。


#### 思路分析

显然是两种联通性问题的建树板子。

对于第一问，考虑边双，将同一连通分量缩为一点，然后保留的边都为割边，判断 $bel_c,bel_d$ 是否均在 $bel_a,bel_b$ 的路径上即可，直接算距离判是否相等即可，记得判一下是否在同一连通分量内。

对于第一问，考虑点双，建圆方树，判断 $c$ 是否在 $a,b$ 路径上即可。

时间复杂度为 $\mathcal{O}(n \log n)$。


#### 完整代码
不知道为啥要关 $O_2$ 才过。


```cpp
#include<bits/stdc++.h>
using namespace std;
#define lli long long
#define db long double
#define ull unsigned long long
#define F(i,k,n) for (int i=k;i<=n;i++)
#define R(i,k,n) for (int i=k;i>=n;i--)
#define pu push_back
#define mpr make_pair
#define ins insert
#define lowb(x) (x&(-x))
#define ls(p) (p<<1)
#define rs(p) (p<<1|1)
#define mes(a,b) memset(a,b,sizeof a)
const int N=4e5+40;
const int M=21;
const db inf=1e18;
const int mod=20051131;
const db eps=1e-6;
vector<int>e[N],T[N],T2[N];
int a,b,c,d,n,m,q,num,cnt;
int fa1[N][M],fa2[N][M];
int dep1[N],dep2[N];
int w[N];
int op;
int low[N],dfn[N],td;
int st[N],top;
int bel[N];
void tarjan(int u){
	td++;
	low[u]=dfn[u]=td;
	top++;
	st[top]=u;
	F(i,0,(int)e[u].size()-1){
		int v=e[u][i];
		if (!dfn[v]){
			tarjan(v);
			low[u]=min(low[u],low[v]);
			if (low[v]==dfn[u]){
				num++;
				while (st[top]!=v){
					T[st[top]].pu(num);
					T[num].pu(st[top]);
					top--;
				}
				T[st[top]].pu(num);
				T[num].pu(st[top]);
				top--;
				T[u].pu(num);
				T[num].pu(u);
			}
		}
		else low[u]=min(low[u],dfn[v]);
	}
}
void tarjan2(int u,int p){
	td++;
	low[u]=dfn[u]=td;
	top++;
	st[top]=u;
	F(i,0,(int)e[u].size()-1){
		int v=e[u][i];
		if (v==p) continue;
		if (!dfn[v]){
			tarjan2(v,u);
			low[u]=min(low[u],low[v]);
		}
		else low[u]=min(low[u],dfn[v]);
	}
	if (low[u]==dfn[u]){
		cnt++;
		while (st[top]!=u){
			bel[st[top]]=cnt;
			top--;
		}
		bel[st[top]]=cnt;
		top--;
	}
}
void dfs(int u,int p){
//	cout<<u<<' '<<p<<'\n';
	dep1[u]=dep1[p]+1;
	fa1[u][0]=p;
	F(i,1,20){
		fa1[u][i]=fa1[fa1[u][i-1]][i-1];
	}
	for (auto v:T[u]){
		if (v==p) continue;
		dfs(v,u);
	}
}
void dfs2(int u,int p){
	dep2[u]=dep2[p]+1;
	fa2[u][0]=p;
	F(i,1,20){
		fa2[u][i]=fa2[fa2[u][i-1]][i-1];
	}
	for (auto v:T2[u]){
		if (v==p) continue;
		dfs2(v,u);
	}
}
int LCA1(int x,int y){
    if (x==y) return x;
	if (dep1[x]<dep1[y]) swap(x,y);
	int delta=dep1[x]-dep1[y];
	R(i,20,0){
		if (delta>=(1<<i)){
			x=fa1[x][i];
			delta-=(1<<i);
		}
	}
	if (x==y) return x;
	R(i,20,0){
		if (fa1[x][i]!=fa1[y][i]){
			x=fa1[x][i],y=fa1[y][i];
		}
	}
	return fa1[x][0];
}
int LCA2(int x,int y){
    if (x==y) return x;
	if (dep2[x]<dep2[y]) swap(x,y);
	int delta=dep2[x]-dep2[y];
	R(i,20,0){
		if (delta>=(1<<i)){
			x=fa2[x][i];
			delta-=(1<<i);
		}
	}
	if (x==y) return x;
	R(i,20,0){
		if (fa2[x][i]!=fa2[y][i]){
			x=fa2[x][i],y=fa2[y][i];
		}
	}
	return fa2[x][0];
}
int len1(int x,int y){
	return dep1[x]+dep1[y]-2*dep1[LCA1(x,y)];
}
int len2(int x,int y){
	return dep2[x]+dep2[y]-2*dep2[LCA2(x,y)];
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cin>>n>>m;
	F(i,1,m){
		cin>>a>>b;
		e[a].pu(b);
		e[b].pu(a);
	}
	num=n;
	tarjan(1);
	memset(dfn,0,sizeof dfn);
	memset(low,0,sizeof low);
	td=0;
	top=0;
	tarjan2(1,0);
	F(i,1,n){
		F(j,0,(int)e[i].size()-1){
			int to=e[i][j];
			if (bel[to]!=bel[i]) T2[bel[i]].pu(bel[to]);
		}
	}
	dfs(1,0);
	dfs2(1,0);
	cin>>q;
	int gg=0;
	while (q--){
		gg++;
		cin>>op;
		if (op==1){
			cin>>a>>b>>c>>d;
			a=bel[a];
			b=bel[b];
			c=bel[c];
			d=bel[d];
			swap(a,c);
			swap(b,d);
			if (a==b || c==d){
				cout<<"yes\n";
			}
			else{
				if (len2(d,b)+len2(b,c)==len2(c,d) && len2(d,a)+len2(a,c)==len2(c,d)){
					cout<<"no\n";
				}
				else cout<<"yes\n";
			}
		}
		else{
			cin>>a>>b>>c;
			if (len1(a,c)+len1(b,c)==len1(a,b)){
				cout<<"no\n";
			}
			else cout<<"yes\n";
		}
	}
	return 0;
}
```
