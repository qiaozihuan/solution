# Solution

设 $dp_i$ 表示前 $i$ 个数最多划分成多少段，以及方案数。（重载运算）很容易先出线性 DP：

$$
dp_i = \sum_{j < i,(j+1,i) \text{ is legal}} (dp_j+1)
$$

这里的 $+1$ 表示把划分段数加一，外层求和表示重载运算符。

使用 CDQ 分治优化转移。

也就是 $j \le p$，$i>p$，其中 $p$ 是分治中心。

只考虑  $(i,p]$ 和 $(p,j]$ 中的限制。$i$ 对 $j$ 的限制和 $j$ 对 $i$ 的限制都是一段区间。

使用线段树扫描一遍即可（枚举 $j$ 的时候，将 $i$ 加入或删除线段树，查询的时候做区间询问）。

复杂度 $O(n \log^2 n)$，足已通过本题。

```cpp
#include<bits/stdc++.h>
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=1e6+10,MOD=1e9+7;
int n,c[MAXN],d[MAXN];
struct Node {
	int mx,cnt;
}dp[MAXN];
Node operator +(Node A,Node B) {
	if(A.mx>B.mx) return A;
	if(A.mx<B.mx) return B;
	return {A.mx,(A.cnt+B.cnt)%MOD};	
}
namespace DS {
	#define lson (k<<1)
	#define rson (k<<1|1)
	#define mid (l+r>>1)
	Node t[MAXN<<2];
	void build(int k,int l,int r) {
		t[k]={-0x3f3f3f3f,0};
		if(l!=r) build(lson,l,mid),build(rson,mid+1,r);
		return ;	
	}
	void update(int k,int l,int r,int pos,Node nd) {
		if(l==r) return t[k]=nd,void();
		if(pos<=mid) update(lson,l,mid,pos,nd);
		else update(rson,mid+1,r,pos,nd);
		return t[k]=t[lson]+t[rson],void();	
	}
	Node query(int k,int l,int r,int x,int y) {
		if(x<=l&&r<=y) return t[k];
		if(y<=mid) return query(lson,l,mid,x,y);
		if(x>mid) return query(rson,mid+1,r,x,y);
		return query(lson,l,mid,x,y)+query(rson,mid+1,r,x,y);	
	}
	#undef mid
};
vector<int> ins[MAXN],del[MAXN];
void cdq(int l,int r) {
	if(l==r) return ;
	int mid=(l+r>>1);
	cdq(l,mid);
	int cmx=0,dmn=n+1;
	ffor(i,mid+1,r) ins[i].clear(),del[i].clear();
	roff(i,mid,l) {
		//(i+cmx,i+dmn)
		int ll=max(i+cmx,mid+1),rr=min(i+dmn,r);
		if(ll<=rr) ins[ll].push_back(i),del[rr+1].push_back(i);
		cmx=max(cmx,c[i]),dmn=min(dmn,d[i]);
	}
	cmx=0,dmn=n+1;
	ffor(i,mid+1,r) {
		for(auto id:ins[i]) DS::update(1,0,n,id,{dp[id].mx+1,dp[id].cnt});
		for(auto id:del[i]) DS::update(1,0,n,id,{-0x3f3f3f3f,0});	
		cmx=max(cmx,c[i]),dmn=min(dmn,d[i]);
		int ll=max(l,i-dmn),rr=min(mid+1,i-cmx);
		if(ll<=rr) dp[i]=dp[i]+DS::query(1,0,n,ll,rr);
	}
	ffor(i,mid+1,r) for(auto id:ins[i]) DS::update(1,0,n,id,{-0x3f3f3f3f,0});
	cdq(mid+1,r);
	return ;
}
int main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n;
	ffor(i,1,n) cin>>c[i]>>d[i];
	ffor(i,1,n) dp[i]={-0x3f3f3f3f,0};
	dp[0]={0,1};
	DS::build(1,0,n);
	cdq(0,n);
	if(dp[n].mx>=0) cout<<dp[n].mx<<' '<<dp[n].cnt;
	else cout<<"NIE";
	return 0;
}
```
