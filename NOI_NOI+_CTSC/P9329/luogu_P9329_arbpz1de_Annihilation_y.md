## 思路
首先我们观察数据。

- Subtask 3（30 分）：$A_i=i$，$B_i=i+1$。

容易想到用莫队加线段树来实现这一部分。

那么显然就可以用树上莫队加线段树来实现这部分。

特别注意，检查站所在的线段可能会重复，那么在处理树上莫队要加上检查点数的前缀和。

然后我们就能获得一个 $O(n \times \sqrt{n} \times \log{n})$ 的幽默做法。

然后可以想到，由于我们有 $n \times \sqrt{n}$ 次的修改点的操作，而只有 $n$ 次询问操作，所以可以使用值域分块让每次操作的时间复杂度变成 $O(1)$ 而每次询问的操作变成 $O(\sqrt{n})$，这样整体就变成了 $O(n \times \sqrt{n})$。

注意树上莫队可能需要调整块长。

## Code
~~~c++
#include <bits/stdc++.h>
using namespace std;
namespace yhy {
	const int MAXN=1e5+5;
	#define ll long long
	int n,m,q;
	int a[MAXN],b[MAXN],p[MAXN];
	ll c[MAXN],lsh_c[MAXN];
	int dfn[MAXN*3],fst[MAXN],ST[18][MAXN*3],add[MAXN*3];	
	int mp[MAXN*3],lsh[MAXN],cnt[MAXN];
	int cnt_block[MAXN];
	int fa[MAXN],from[MAXN],Deep[MAXN];
	ll Sum[MAXN*3],val[MAXN*3];
	ll Sum_block[MAXN],val_block[MAXN];
	int belong_block[MAXN];
	int belong[MAXN],Block_m;
	vector<ll> vt[MAXN];
	map<ll,int> mp1;
	int cnt_dfn;
	struct node{
		int to,id;
	};
	struct edge{
		int s,t;
		ll x,y;
		int id;
	}Ask[MAXN];
	ll ans[MAXN];
	bool cmp(edge A,edge B) {
		if(belong[A.s]==belong[B.s]) {
			return fst[A.t]<fst[B.t];
		}
		else {
			return belong[A.s]<belong[B.s];
		}
	}
	vector<node> G[MAXN];
	void dfs(int u) {
		dfn[++cnt_dfn]=u;
		add[cnt_dfn]+=add[cnt_dfn-1];
		fst[u]=cnt_dfn;
		for(auto v:G[u]) {
			if(v.to==fa[u]) continue;
			fa[v.to]=u;
			from[v.to]=v.id;
			add[cnt_dfn+1]=vt[v.id].size();
			Deep[v.to]=Deep[u]+1;
			dfs(v.to);
			dfn[++cnt_dfn]=u;
			add[cnt_dfn]+=add[cnt_dfn];
		}
	}
	void Get_LCA() {
		for(int i=1;i<=cnt_dfn;i++) {
			ST[0][i]=fst[dfn[i]];
		}
		for(int i=1;i<=log2(cnt_dfn);i++) {
			for(int j=1;j<=cnt_dfn-(1<<i)+1;j++) {
				ST[i][j]=min(ST[i-1][j],ST[i-1][j+(1<<(i-1))]);
			}
		}
	}
	int LCA(int x,int y) {
		x=fst[x],y=fst[y];
		if(x>y) swap(x,y);
		int len=log2(y-x+1);
		return dfn[min(ST[len][x],ST[len][y-(1<<len)+1])];
	}
	ll val_all=0;
	void Insert(int u) {
		int bl=belong_block[u];
		if(val[u]==1) {
			val[u]=0;
			Sum_block[bl]-=lsh_c[u];
			val_block[bl]--;
			val_all--;
		} 
		else {
			val[u]=1;
			Sum_block[bl]+=lsh_c[u];
			val_block[bl]++;
			val_all++;
		}
	}
	ll Get_Ans(ll now) {
		ll rt=0;
		for(int i=1;i<=belong_block[m];i++) {
			if(now<=Sum_block[i]) {
				for(int j=1+(i-1)*Block_m;j<=min(i*Block_m,m);j++) {
					if(val[j]) {
						if(now>=lsh_c[j]) {
							now-=lsh_c[j];
							rt++;
						}
						else {
							break;
						}
					}
				}
				break;
			}
			rt+=val_block[i];
			now-=Sum_block[i];
		}
		return rt;
	}
	void Clear() {
		val_all=0;
		for(int i=1;i<=m;i++) {
			Sum[i]=val[i]=0;
		}
		for(int i=1;i<=belong_block[m];i++) {
			Sum_block[i]=val_block[i]=0;
		}
	}
	int main() {
		// freopen("P9329_42.in","r",stdin);
		// freopen("currency.out","w",stdout);
		std::ios::sync_with_stdio(false);
		cin.tie(0);cout.tie(0);
		cin>>n>>m>>q;
		Block_m=sqrt(m);
		for(int i=1;i<n;i++) {
			cin>>a[i]>>b[i];
		}
		for(int i=1;i<=m;i++) {
			cin>>p[i]>>c[i];
			lsh_c[i]=c[i];
		}
		sort(lsh_c+1,lsh_c+1+m);
		int cnt0=0;
		for(int i=1;i<=m;i++) {
			if(lsh_c[i]==lsh_c[i-1]) continue;
			mp1[lsh_c[i]]=++cnt0;
			fst[cnt0]=i;
		}
		for(int i=1;i<=m;i++) {
			int now=mp1[c[i]];
			cnt[now]++;
			c[i]=fst[now]+cnt[now]-1;
		}
		for(int i=1;i<=m;i++) {
			vt[p[i]].push_back(c[i]);
		}
		for(int i=1;i<n;i++) {
			G[a[i]].push_back({b[i],i});
			G[b[i]].push_back({a[i],i});
		}
		for(int i=1;i<=q;i++) {
			Ask[i].id=i;
			cin>>Ask[i].s>>Ask[i].t>>Ask[i].x>>Ask[i].y;
		}
		fa[1]=-1;
		from[1]=0;
		dfs(1);
		Get_LCA();
		int block=2000;
		for(int i=1;i<=n;i++) {
			lsh[i]=fst[i];;
		}
		sort(lsh+1,lsh+1+n);
		for(int i=1;i<=n;i++) {
			mp[lsh[i]]=i;
		}
		int now=0;
		belong[1]=1;
		int nxt=1;
		int now_add=0;
		for(int i=2;i<=cnt_dfn;i++) {
			if(fst[dfn[i]]!=i) continue;
			now_add+=Deep[dfn[i]]+Deep[nxt]-2*Deep[LCA(dfn[i],nxt)];
			belong[dfn[i]]=i+add[i]+now_add;
			belong[dfn[i]]=(belong[dfn[i]]-1)/block+1;
			nxt=dfn[i];
		}
		sort(Ask+1,Ask+1+q,cmp);
		int nowx=1;
		int nowy=1;
		for(int i=1;i<=m;i++) {
			belong_block[i]=(i-1)/Block_m+1;
		}
		for(int i=1;i<=q;i++) {
			if(i==1 || belong[Ask[i].s]!=belong[Ask[i-1].s]){
				nowx=nowy=1;
				Clear();
			}
			int aimx=Ask[i].s,aimy=Ask[i].t;
			int LCAx=LCA(nowx,aimx);
			int LCAy=LCA(nowy,aimy);
			while(nowx!=LCAx) {
				for(auto v:vt[from[nowx]]) {
					Insert(v);
				}
				nowx=fa[nowx];
			}
			while(aimx!=LCAx) {
				for(auto v:vt[from[aimx]]) {
					Insert(v);
				}
				aimx=fa[aimx];
			}
			while(nowy!=LCAy) {
				for(auto v:vt[from[nowy]]) {
					Insert(v);
				}
				nowy=fa[nowy];
			}
			while(aimy!=LCAy) {
				for(auto v:vt[from[aimy]]) {
					Insert(v);
				}
				aimy=fa[aimy];
			}
			nowx=Ask[i].s;
			nowy=Ask[i].t;
			ll now_val=Get_Ans(Ask[i].y);
			now_val=val_all-now_val;
			if(Ask[i].x>=now_val) {
				ans[Ask[i].id]=Ask[i].x-now_val;
			}
			else {
				ans[Ask[i].id]=-1;
			}
		}
		for(int i=1;i<=q;i++) {
			cout<<ans[i]<<'\n';
		}
		return 0;
	}
}
signed main() {
	yhy::main();
	return 0;
}
~~~

[彩蛋](https://www.luogu.me/paste/r1kpjt1j)
