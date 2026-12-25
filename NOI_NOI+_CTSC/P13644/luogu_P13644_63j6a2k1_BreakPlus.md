~~这是一个在线的做法，跑得比较满。目前链的 subtask 还没卡过，是特判过的。~~

**UPD：利用本题可以离线的性质卡过了，现在下面放的代码能 AC。说明见文末。**

考虑对点的编号进行序列分块，令块长为 $B$。每次询问 $[l,r]$ 时，将两端散块部分先不考虑，留下整块的部分（设整块的编号区间为 $[L,R]$），直接用预处理的答案 $f(L,R)$。

如果散块点对答案产生影响，选取的子树显然至少包含一个散块点。

因此枚举一个散块的点，在从它到根的链上进行二分。check 的时候相当于查询一个子树内（也就是 dfn 序的一个区间内）有多少值在 $[l,r]$ 之间的数，用持久化线段树维护即可。

因此散块部分的时间复杂度为 $\mathcal{O}(qB\log^2n)$。

----

现在需要预处理 $f(L,R)$。枚举一个点 $u$，令 $g_i$ 表示编号为 $i$ 的块中有多少个点在子树 $u$ 内。

假设我们维护出了这个桶 $g$，显然可以跑一个 $\mathcal{O}(\dfrac{n}{B})$ 的双指针。总复杂度 $\mathcal{O}(\dfrac{n^2}{B})$。

维护 $g$ 是容易的，比如 DSU on tree 就可以 $\mathcal{O}(n \log n)$ 维护。但是 $f$ 数组占用了 $\mathcal{O}(\dfrac{n^2}{B^2})$ 的空间，128MB 很紧，不能允许我们再跑一个树上 dfs。

没关系，我们可以莫队 $\mathcal{O}(n \sqrt{n})$ 维护，这样不占额外空间。

----

平衡一下这两个东西，取 $B = \dfrac{n}{\sqrt{q} \log n}$，总时间复杂度 $\mathcal{O}(n\sqrt{q}\log n)$。

实测 $B=15$ 比较快。



```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
typedef unsigned long long ull;
typedef pair<ll,ll> P;
#define fi first
#define se second
#define mkp make_pair
#define pb emplace_back
#define popcnt __builtin_popcountll
const ll mod = 998244353;
inline ll read(){
	ll x=0, f=1; char ch=getchar();
	while(ch<'0' || ch>'9') { if(ch=='-') f=-1; ch=getchar(); }
	while(ch>='0' && ch<='9') x=x*10+ch-'0', ch=getchar();
	return x*f;
}
#pragma GCC target("avx2,bmi,bmi2,lzcnt,popcnt")
const int B = 15;
int n,q,k;
struct Edge{
	int to,nxt;
}e[200005];
int hd[100005],tot,bl[100005],dep[100005],dfn[100005],out[100005],tim;
int f[23000005],sum[6670],lf[100005],rh[100005],seq[100005],st[6670];

const int L = 320;
int bel[100005];
inline int cid(int x,int y){ 
	if(x>y) return 0; return st[x]+y;
}
inline void add(int u,int v){
	e[++tot].to=v;
	e[tot].nxt=hd[u]; hd[u]=tot;
}
int jp[17][100005];
inline void pre(int x){
	dep[x]=dep[jp[0][x]]+1;
	dfn[x]=(++tim); seq[tim]=x;
	for(int i=hd[x];i;i=e[i].nxt){
		int y=e[i].to; if(y==jp[0][x]) continue;
		jp[0][y]=x;
		pre(y);
	}
	out[x]=tim;
}
struct BIT{
	int c[100005];
	void upd(int x,int w){
		while(x <= n){
			c[x] += w;
			x += (x & -x);
		}
	}
	int qry(int x){
		int ret = 0;
		while(x){
			ret += c[x];
			x -= (x & -x);
		}
		return ret;
	}
}bit;
inline void chkmax(int &x,int y){ x=(x<y?y:x); }
inline bool check(int x){
	return bit.qry(out[x])-bit.qry(dfn[x]-1)>=k;
}
inline int solve(int x){
	int ret=0;
	for(int i=16;i>=0;i--){
		int w=jp[i][x];
		if(!w) continue;
		if(check(w)) chkmax(ret,dep[w]);
		else x=w;
	}
	if(check(x)) chkmax(ret,dep[x]);
	return ret;
}

int hf[100005],d[100005],ans[100005],ql[100005],qr[100005];

void procedure(){
	n=read(),q=read(),k=read();
	for(int i=1;i<n;i++){
		int u=read(),v=read();
		add(u,v); add(v,u);
	}

	for(int i=1;i<=n;i++) bl[i]=(i-1)/B+1,rh[bl[i]]=i;
	for(int i=n;i>=1;i--) lf[bl[i]]=i;
	for(int i=1;i<bl[n];i++) st[i+1]=st[i]+bl[n]-i+1;
	for(int i=1;i<=bl[n];i++) st[i]-=i-1;
	pre(1);
	
	for(int i=1;i<=n;i++) bel[i]=(i-1)/L+1, hf[i]=i;
	sort(hf+1, hf+n+1, [](int x,int y){
		if(bl[dfn[x]] == bl[dfn[y]]) return (bl[dfn[x]] & 1) ? (out[x] < out[y]) : (out[x] > out[y]);
		else return bl[dfn[x]] < bl[dfn[y]];
	});
	
	int L=1, R=0;
	for(int i=1;i<=n;i++){
		int ll=dfn[hf[i]], rr=out[hf[i]];
		while(R<rr) sum[bl[seq[++R]]]++;
		while(L>ll) sum[bl[seq[--L]]]++;
		while(R>rr) sum[bl[seq[R--]]]--;
		while(L<ll) sum[bl[seq[L++]]]--;

		for(int l=1,r=0,cur=0;l<=bl[n];l++){
			while(cur<k && r<bl[n]) cur+=sum[++r];
			if(cur>=k) chkmax(f[cid(l,r)], dep[hf[i]]);
			cur-=sum[l];
		}
	}
	for(int i=1;i<bl[n];i++)
		for(int j=i+1;j<=bl[n];j++)
			chkmax(f[cid(i,j)],f[cid(i,j-1)]);


	for(int i=1;i<=16;i++)
		for(int j=1;j<=n;j++) jp[i][j]=jp[i-1][jp[i-1][j]];

	int lar=1;
	for(int i=2;i<=n;i++)
		if(dep[i] > dep[lar]) lar = i;

	for(int i=1;i<=q;i++) ql[i]=read(),qr[i]=read(),hf[i]=i;
	sort(hf+1, hf+q+1, [](int x,int y){
		if(bl[ql[x]] == bl[ql[y]]) return (bl[ql[x]] & 1) ? (qr[x] < qr[y]) : (qr[x] > qr[y]);
		else return bl[ql[x]] < bl[ql[y]];
	});
	
	L=1,R=0;
	for(int i=1;i<=q;i++){
		int ll=ql[hf[i]], rr=qr[hf[i]];
		while(R<rr) bit.upd(dfn[++R],1);
		while(L>ll) bit.upd(dfn[--L],1);
		while(R>rr) bit.upd(dfn[R--],-1);
		while(L<ll) bit.upd(dfn[L++],-1);
		
		int bL=bl[L], bR=bl[R];
		if(L^lf[bL]) bL++; if(R^rh[bR]) bR--;
		int tmp=f[cid(bL,bR)]; 

		if(bL<=bR){
			for(int x=L;x<lf[bL];x++) chkmax(tmp,solve(x));
			for(int x=R;x>rh[bR];x--) chkmax(tmp,solve(x));
		}else{
			for(int x=L;x<=R;x++) chkmax(tmp,solve(x));
		}
		ans[hf[i]]=tmp;
	}
	for(int i=1;i<=q;i++) printf("%d\n", ans[i]);
}
int main(){
	#ifdef LOCAL
		assert(freopen("input.txt","r",stdin));
		assert(freopen("output.txt","w",stdout));
	#endif
	ll T=1;
	// math_init();
	// NTT::init();
	while(T--) procedure();
	return 0;
}
```

卡常方法：

注意到持久化线段树常数很大，考虑离线后莫队，动态维护一个树状数组，将 $[l,r]$ 内所有结点在 dfn 处标记。

这样查询一个子树内有多少编号属于 $[l,r]$ 的结点时就只需要树状数组了，能快一倍多。
