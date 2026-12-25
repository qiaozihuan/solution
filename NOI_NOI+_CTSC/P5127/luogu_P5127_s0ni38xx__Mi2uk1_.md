先考虑拆位。对于每一个二进制位，设当前查询的点集在当前二进制位上共有 $x$ 个 $0$ 和 $y$ 个 $1$，则产生的贡献次数为 $2^x\times 2^{y-1}=2^{x+y-1}$。道理是我们可以固定一个 $1$，这样对于剩下 $2^{y-1}$ 个异或值，都可以通过选或不选这个固定的 $1$ 来产生一次贡献。特别地，当 $y=0$ 时上述贡献次数为 $0$。

发现 $x+y$ 恰好就是查询的点集大小，这表明了一个二进制位的贡献只和点集中这个二进制位的或值是否为 $1$ 有关。设查询点集大小为 $cnt$，二进制第 $i$ 位的或值为 $o_i$，则总的贡献为：
$$2^{cnt-1} \times (\sum [o_i>0]2^i)=2^{cnt-1}\times osum$$
其中 $osum$ 为当前点集的或值。

这样问题就转化为了维护一颗树，支持路径异或和查询路径或。重链剖分把问题拍到一个序列上，维护区间的或和与，设其为 $o$ 和 $yo$，则当区间异或 $x$ 时，不难得到：

```
yo_new=((~o)&x)|((~x)&yo),o_new=((~yo)&x)|((~x)&o)
```

据此更新即可。

总复杂度 $O(n\log^2 n)$。
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define ull unsigned long long
#define pii pair<int,int>
#define pll pair<long long,long long>
#define i28 __int128 
#define INF (int)(1e9)
#define fir first
#define sec second
#define pb push_back
#define eb emplace_back

const int N=2e5+9,M=1e3+9;
const int MOD=1e9+7,base=251;
const double eps=1e-14;
inline void chkmax(int &x,int y){x=x<y?y:x;}
inline void chkmin(int &x,int y){x=x<y?x:y;}
inline void chkmax(ll &x,ll y){x=x<y?y:x;}
inline void chkmin(ll &x,ll y){x=x<y?x:y;}
inline int lowbit(int x){return x&(-x);}
int qpow(int a,int b,int p){
    int ret=1;
    while(b){
        if(b&1) ret=1ll*ret*a%p;
        a=1ll*a*a%p;
        b>>=1;
    }
    return ret; 
}

int n,m,a[N],dep[N];
int dfn[N],siz[N],idx,c[N];
int fa[N],wson[N],top[N];
vector<int> G[N];
void dfs1(int u,int fu){
	wson[u]=0; siz[u]=1;
	fa[u]=fu; dep[u]=dep[fu]+1;
	for(auto v:G[u]){
		if(v==fu) continue;
		dfs1(v,u);
		if(siz[v]>siz[wson[u]]) wson[u]=v;
		siz[u]+=siz[v];
	} 
}
void dfs2(int u,int tag){
	top[u]=tag;
	c[dfn[u]=++idx]=u;	
	if(wson[u]) dfs2(wson[u],tag);
	for(auto v:G[u]){
		if(v==fa[u] || v==wson[u]) continue;
		dfs2(v,v);
	} 	
}
int yo[N<<2],o[N<<2],tag[N<<2];
void push_up(int u){
	yo[u]=yo[u<<1]&yo[u<<1|1];
	o[u]=o[u<<1]|o[u<<1|1];
}
void build(int u,int l,int r){
	tag[u]=0;
	if(l==r){
		yo[u]=o[u]=a[c[l]];
		return ;
	}
	int mid=l+r>>1;
	build(u<<1,l,mid);
	build(u<<1|1,mid+1,r); 
	push_up(u);
}
void push_down(int u){
	if(!tag[u]) return ;
	int tyo=yo[u<<1],to=o[u<<1];
	yo[u<<1]=((~to)&tag[u])|((~tag[u])&tyo);
	o[u<<1]=((~tyo)&tag[u])|((~tag[u])&to);
	tyo=yo[u<<1|1],to=o[u<<1|1];
	yo[u<<1|1]=((~to)&tag[u])|((~tag[u])&tyo);
	o[u<<1|1]=((~tyo)&tag[u])|((~tag[u])&to);
	tag[u<<1]^=tag[u]; tag[u<<1|1]^=tag[u]; 
	tag[u]=0;		
}
void modify(int u,int l,int r,int L,int R,int d){
	if(L<=l && r<=R){
		int tyo=yo[u],to=o[u];
		yo[u]=((~to)&d)|((~d)&tyo);
		o[u]=((~tyo)&d)|((~d)&to);
		tag[u]^=d;
		return ;
	}
	int mid=l+r>>1;
	push_down(u);
	if(L<=mid) modify(u<<1,l,mid,L,R,d);
	if(R>mid) modify(u<<1|1,mid+1,r,L,R,d);
	push_up(u); 
}
int query(int u,int l,int r,int L,int R){
	if(L<=l && r<=R) return o[u];
	int ret=0,mid=l+r>>1;
	push_down(u);
	if(L<=mid) ret|=query(u<<1,l,mid,L,R);
	if(R>mid) ret|=query(u<<1|1,mid+1,r,L,R);
	return ret;
} 
void mdf(int u,int v,int d){
	while(top[u]!=top[v]){
        if(dep[top[u]]>dep[top[v]]) swap(u,v);
        modify(1,1,n,dfn[top[v]],dfn[v],d);
        v=fa[top[v]];
    }
    if(dep[u]>dep[v]) swap(u,v);
    modify(1,1,n,dfn[u],dfn[v],d);
}
int qry(int u,int v){
	int ret=0,cnt=0;
    while(top[u]!=top[v]){
        if(dep[top[u]]>dep[top[v]]) swap(u,v);
        ret|=query(1,1,n,dfn[top[v]],dfn[v]);
        cnt+=dfn[v]-dfn[top[v]]+1; 
        v=fa[top[v]];
    }
    if(dep[u]>dep[v]) swap(u,v);
    ret|=query(1,1,n,dfn[u],dfn[v]);
    cnt+=dfn[v]-dfn[u]+1;
    return 1ll*ret*qpow(2,cnt-1,MOD)%MOD;	
}
void Mian(){
	cin>>n>>m;
	for(int i=1;i<n;++i){
		int u,v; cin>>u>>v;
		G[u].pb(v); G[v].pb(u);
	}
	for(int i=1;i<=n;++i) cin>>a[i]; 
	dfs1(1,0);
	dfs2(1,1);
	build(1,1,n);
	while(m--){
		int op; cin>>op;
		if(op==1){
			int u,v; cin>>u>>v;
			cout<<qry(u,v)<<'\n'; 
		} 
		if(op==2){
			int u,v,d; cin>>u>>v>>d;
			mdf(u,v,d);
		}
	}
}
void Mianclr(){
	
}
signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0); cout.tie(0);
	
	//freopen("P10544_3.in","r",stdin);
	//freopen("P10544_3.op","w",stdout);
	
    int c,T=1; //cin>>T;
    while(T--){
    	Mian();
		Mianclr(); 
	}
}
```
