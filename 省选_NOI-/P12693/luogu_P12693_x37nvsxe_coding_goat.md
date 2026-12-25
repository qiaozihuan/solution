题目大意：你需要支持维护一棵有点权的树，子树加，求 $k$ 条链的并（$1\le k\le 5$）。

我们回忆树剖的查询过程，是将一条路径转换为若干条 `dfn` 连续的链进行加减。而这道题需要我们求链的并，注意到 $k$ 的范围极小，我们只需要先把这 $k$ 条原本的链拆成若干条相连的 `dfn` 的短链即可，然后考虑合并有交集的短链。

我们先将所有短链按左端点排序，随后记录 $L,R$ 为当前最长的合并后的短链的 `dfn` 的起点和终点，遍历每一个短链，其左端点为 $l,r$。

- 如果有 $l\le R$，则区间相交，将 $R$ 更新为 $\max(R,r)$。

- 否则这一段短链与当前维护的 $[L,R]$ 并不相交，计算 $[L,R]$ 的权值和，分别更新 $L,R$ 为 $l,r$ 继续计算即可。

由于一段链最多会出现 $\log n$ 段区间，那么有 $k$ 段链就会有 $O(k\log n)$ 段区间。线段树更新和查询的时间复杂度为 $O(\log n)$，那么时间复杂度为 $O(qk \log^2 n)$。

::::success[代码见下]

```cpp
#include<bits/stdc++.h>

#define int ll
#define pii pair<int,int> 
#define pll pair<long long,long long> 
#define ll long long
#define i128 __int128

#define mem(a,b) memset((a),(b),sizeof(a))
#define m0(a) memset((a),0,sizeof(a))
#define m1(a) memset(a,-1,sizeof(a))
#define lb(x) ((x)&-(x))
#define lc(x) ((x)<<1)
#define rc(x) (((x)<<1)|1)
#define pb(G,x) (G).push_back((x))
#define For(a,b,c) for(int a=(b);a<=(c);a++)
#define Rep(a,b,c) for(int a=(b);a>=(c);a--)
#define in1(a) a=read()
#define in2(a,b) a=read(), b=read()
#define in3(a,b,c) a=read(), b=read(), c=read()
#define in4(a,b,c,d) a=read(), b=read(), c=read(), d=read()
#define fst first 
#define scd second 
#define dbg puts("IAKIOI")

using namespace std;

int read() {
	int x=0,f=1; char c=getchar();
	for(;c<'0'||c>'9';c=getchar()) f=(c=='-'?-1:1); 
	for(;c<='9'&&c>='0';c=getchar()) x=(x<<1)+(x<<3)+(c^48);
	return x*f;
}
void write(int x) { if(x>=10) write(x/10); putchar('0'+x%10); }

const int mod = 1ll<<31;
int qpo(int a,int b) {int res=1; for(;b;b>>=1,a=(a*a)%mod) if(b&1) res=res*a%mod; return res; }
int inv(int a) {return qpo(a,mod-2); }

#define maxn 200050

int n;
vector<int> G[maxn];

struct pt {
	int dep,fa,siz,mxs,top,dfn;
}tr[maxn]; int dfncnt;

void dfs1(int u,int fa) {
	tr[u].dep=tr[fa].dep+1,tr[u].siz=1,tr[u].fa=fa;
	for(auto v:G[u]) if(v!=fa) {
		dfs1(v,u);
		tr[u].siz+=tr[v].siz;
		if(tr[v].siz>tr[tr[u].mxs].siz) tr[u].mxs=v;
	}
}

void dfs2(int u,int top) {
	tr[u].dfn=++dfncnt; tr[u].top=top;
	if(tr[u].mxs) dfs2(tr[u].mxs,top);
	for(auto v:G[u]) if(v!=tr[u].fa&&v!=tr[u].mxs) dfs2(v,v);
}

struct SegT {
	int tr[maxn<<2],tag[maxn<<2];
	void psu(int idx) {
		tr[idx]=(tr[lc(idx)]+tr[rc(idx)])%mod;
	}
	void psd(int idx,int l,int r) {
		if(tag[idx]==0) return ;
		int mid=l+r>>1;
		(tr[lc(idx)]+=tag[idx]*(mid-l+1)%mod)%=mod;
		(tag[lc(idx)]+=tag[idx])%=mod;
		(tr[rc(idx)]+=tag[idx]*(r-mid)%mod)%=mod;
		(tag[rc(idx)]+=tag[idx])%=mod;
		tag[idx]=0;
	}
	void modi (int idx,int l,int r,int L,int R,int val) {
		if(L<=l&&r<=R) {
			(tr[idx]+=val*(r-l+1)%mod)%=mod;
			(tag[idx]+=val)%=mod;
			return ;
		}
		psd(idx,l,r);
		int mid=l+r>>1;
		if(L<=mid) modi(lc(idx),l,mid,L,R,val);
		if(R>mid) modi(rc(idx),mid+1,r,L,R,val);
		psu(idx);
	}
	int query(int idx,int l,int r,int L,int R) {
		if(L<=l&&r<=R) return tr[idx];
		psd(idx,l,r);
		int mid=l+r>>1,res=0;
		if(L<=mid) (res+=query(lc(idx),l,mid,L,R))%=mod;
		if(R>mid) (res+=query(rc(idx),mid+1,r,L,R))%=mod;
		return res;
	}
}Tr;

pii qur[6]; 

bool cmp(pii a,pii b) {
	return a.first==b.first?a.second<b.second:a.first<b.first;
}

int query(int k) {
	int res=0;
	vector<pii> a;
	For(i,1,k) {
		auto [x,y]=qur[i];
		while(tr[x].top!=tr[y].top) {
			if(tr[tr[x].top].dep<tr[tr[y].top].dep) swap(x,y);
			a.push_back({tr[tr[x].top].dfn,tr[x].dfn});
			x=tr[tr[x].top].fa;
		}
		if(tr[x].dep>tr[y].dep) swap(x,y);
		a.push_back({tr[x].dfn,tr[y].dfn});
	}
	sort(a.begin(),a.end(),cmp);
	int L=a[0].first,R=a[0].second;
	For(i,1,((int)a.size())-1) {
		auto [l,r]=a[i];
		if(l<=R) R=max(R,r);
		else (res+=Tr.query(1,1,n,L,R))%=mod,L=l,R=r;
	}
	(res+=Tr.query(1,1,n,L,R))%=mod;
	return res%mod;
}

void work() {
	in1(n);
	For(i,2,n) {
		int u,v; in2(u,v);
		G[u].push_back(v),G[v].push_back(u);
	}
	dfs1(1,1),dfs2(1,1);
	int q=read();
	while(q--) {
		int opt,x;
		in2(opt,x);
		if(opt==0) {
			int y=read();
			Tr.modi(1,1,n,tr[x].dfn,tr[x].dfn+tr[x].siz-1,y);
		} else { 
			For(i,1,x) in2(qur[i].first,qur[i].second);
			cout<<query(x)<<'\n';
		}
	}
}

signed main() {
//	freopen("data.in","r",stdin);
//	freopen("myans.out","w",stdout);
//	ios::sync_with_stdio(false); 
//	cin.tie(0); cout.tie(0);
	double stt=clock();
	int _=1;
//	_=read();
//	cin>>_;
	For(i,1,_) {
		work();
	}
	cerr<<"\nTotal Time is:"<<(clock()-stt)*1.0/1000<<" second(s)."<<'\n';
	return 0;
}
```

::::
