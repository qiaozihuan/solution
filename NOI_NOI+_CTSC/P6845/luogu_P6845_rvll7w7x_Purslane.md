# Solution

考虑如何刻画直径。直径即为 $\max_{1\le u,v \le n} \{d_u+d_v-2d_{\text{lca}(u,v)}\}$，其中 $d$ 表示节点深度。

考虑把这棵树拍成欧拉序。那么两个点的 $d_{\text{lca}(u,v)}$ 其实就是 $[\min\{L_u,L_v\},\max\{R_u,R_v\}]$ 中的最小值，其中 $L$ 和 $R$ 表示一个节点在欧拉序列中第一次和最后一次出现的位置。

再考虑到它前面的符号是负号，所以你没取最小值而是更大一些的数会使答案更劣，不会这么做。同样的，如果我们的左端点不是 $\min\{L_u,L_v\}$，右端点不是 $\max\{R_u,R_v\}$，也不会取到更大的答案。

因此我们只需要求出：

对于一个序列 $\{a\}$，$\max_{i \le j \le k}\{a_i+a_k-2a_j\}$，这个可以用很朴素的线段树维护。

```cpp
#include<bits/stdc++.h>
#define lson (k<<1)
#define rson (k<<1|1)
#define mid (l+r>>1)
#define int long long 
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=2e5+10;
map<pair<int,int>,int> mmp;
int n,q,w,lstans,dfn,id[MAXN],dep[MAXN],rev[MAXN],wid[MAXN],val[MAXN],tag[MAXN<<2],L[MAXN],R[MAXN];
struct INFO {int ans,mx,mn,lmx,rmx;}t[MAXN<<2];
INFO operator +(INFO A,INFO B) {return {max({A.ans,B.ans,A.lmx+B.mx,A.mx+B.rmx}),max(A.mx,B.mx),min(A.mn,B.mn),max({A.lmx,B.lmx,A.mx-2*B.mn}),max({A.rmx,B.rmx,B.mx-2*A.mn})};}
INFO operator +(INFO A,int B) {return {A.ans,A.mx+B,A.mn+B,A.lmx-B,A.rmx-B};}
void push_down(int k,int l,int r) {return t[lson]=t[lson]+tag[k],t[rson]=t[rson]+tag[k],tag[lson]=tag[lson]+tag[k],tag[rson]=tag[rson]+tag[k],tag[k]=0,void();}
void build(int k,int l,int r) {
	if(l==r) return t[k]={-0x3f3f3f3f3f3f3f3f,val[l],val[l],-0x3f3f3f3f3f3f3f3f,-0x3f3f3f3f3f3f3f3f},void();
	build(lson,l,mid),build(rson,mid+1,r);
	return t[k]=t[lson]+t[rson],void();
}
void update(int k,int l,int r,int x,int y,int tg) {
	if(x<=l&&r<=y) return tag[k]=tag[k]+tg,t[k]=t[k]+tg,void();
	push_down(k,l,r);
	if(x<=mid) update(lson,l,mid,x,y,tg);
	if(y>mid) update(rson,mid+1,r,x,y,tg);
	return t[k]=t[lson]+t[rson],void();
}
vector<pair<int,int>> G[MAXN];
void dfs(int u,int f) {id[u]=mmp[{u,f}],dep[u]=dep[f]+wid[u],rev[id[u]]=u,++dfn,L[u]=R[u]=dfn,val[dfn]=dep[u];for(auto pr:G[u]) if(pr.first!=f) wid[pr.first]=pr.second,dfs(pr.first,u),++dfn,val[dfn]=dep[u],R[u]=dfn;return ;}
signed main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>q>>w; ffor(i,1,n-1) {int u,v,w;cin>>u>>v>>w,G[u].push_back({v,w}),G[v].push_back({u,w}),mmp[{u,v}]=mmp[{v,u}]=i;}
	dfs(1,0),build(1,1,dfn);
	ffor(i,1,q) {
		int d,e; cin>>d>>e,d=rev[(d+lstans)%(n-1)+1],e=(e+lstans)%w;
		update(1,1,dfn,L[d],R[d],e-wid[d]),wid[d]=e;
		cout<<(lstans=max(t[1].mx,t[1].ans))<<'\n';
	}
	return 0;
}
```
