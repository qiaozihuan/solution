# Solution

如果 $b$ 并不是全选，那么答案 $\le 5 \times 10^5$，因此考虑判定每个数是否能够成为答案。

维护数组 $s_i$，我们需要对 $\forall x \nmid a_i$，$s_x \leftarrow \gcd(s_x,b_i)$。

只需要一个质数 $p$ 满足 $v_p(x) > v_p(s_i)$，就不整除。

这是容易维护的，找到几个点做高维前缀和即可。

```cpp
#include<bits/stdc++.h>
#define ll long long
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=1e6+10;
int n,tot,m=500000,sv[MAXN],a[MAXN],Lst[MAXN],lst[MAXN],rnk[MAXN],flg[MAXN];
ll b[MAXN],pre[MAXN];
vector<int> vc;
inline void init(const int mx) {
	sv[1]=1;
	ffor(i,2,mx) {
		if(!flg[i]) sv[i]=i,lst[i]=i,Lst[i]=i,vc.push_back(i),rnk[i]=++tot;
		for(auto v:vc) {
			if(i*v>mx) break ;
			flg[i*v]=1,lst[i*v]=v;
			if(i%v==0) {sv[i*v]=sv[i],Lst[i*v]=Lst[i]*v;break ;}
			Lst[i*v]=v,sv[i*v]=sv[i]*v;
		}
	}
	return ;
}
inline vector<pair<int,ll>> gain(int a) {
	vector<pair<int,ll>> ans;
	while(a!=1) ans.push_back({lst[a],1ll*Lst[a]*lst[a]}),a/=Lst[a];
	return ans;
}
namespace DS {
	ll tag[MAXN<<2];
	#define lson (k<<1)
	#define rson (k<<1|1)
	#define mid (l+r>>1)
	inline void update(const int k,const int l,const int r,const int x,const int y,const ll v) {
		if(x<=l&&r<=y) return tag[k]=gcd(tag[k],v),void();
		if(x<=mid) update(lson,l,mid,x,y,v);
		if(y>mid) update(rson,mid+1,r,x,y,v);
		return ;
	}
	inline void dfs(const int k,const int l,const int r,ll v) {
		v=gcd(v,tag[k]);
		if(l==r) pre[vc[l-1]]=gcd(pre[vc[l-1]],v);
		else dfs(lson,l,mid,v),dfs(rson,mid+1,r,v);
		return ;
	}
};
class IO_helper{
private:
	static const int L = 1 << 16;
	char in_buf[L], *in_st, *out_st;

	char _getc(){
		if (in_st == out_st)
		{
			out_st = (in_st = in_buf) + fread(in_buf, 1, L, stdin);
			if (in_st == out_st) return EOF;
		}
		return *in_st++;
	}
public:
	template <typename IntType>
	IO_helper &operator>>(IntType &x){
		bool ok=0;
		char c; while ((c = _getc()) < '0' || c > '9')ok|=c=='-';
		for (x = 0; c >= '0' && c <= '9'; c = _getc())
			x = x * 10 + c - '0';
		x=(ok?-x:x);
		return *this;
	}
} IO;
ll yh[MAXN],tmp[MAXN];
signed main() {	
	IO>>n;
	ffor(i,1,n) IO>>a[i]>>b[i],tmp[a[i]]=gcd(tmp[a[i]],b[i]);
	n=0;
	ffor(i,1,m) if(tmp[i]) ++n,a[n]=i,b[n]=tmp[i];
	init(m);
	ffor(i,1,n) {
		auto vc=gain(a[i]);
		int mul=sv[a[i]];
		yh[mul]=gcd(yh[mul],b[i]);
		for(auto pr:vc) if(pr.second<=m) pre[pr.second]=gcd(pre[pr.second],b[i]);
	}
	ffor(i,1,m) if(yh[i]) {
		int psl=i;
		vector<int> vc;
		while(psl!=1) vc.push_back(rnk[lst[psl]]),psl/=lst[psl];
		vc.push_back(tot+1);
		int lst=0;
		for(auto id:vc) {
			if(lst!=id-1) DS::update(1,1,tot,lst+1,id-1,yh[i]);
			lst=id;	
		}
	}
	DS::dfs(1,1,tot,0);
	for(auto p:vc) ffor(i,1,m/p) pre[i*p]=__gcd(pre[i*p],pre[i]);
	ll ans=0;
	ffor(i,1,n) ans=__gcd(ans,b[i]);
	ffor(i,1,m) if(pre[i]%i==0) ans=max(ans,1ll*i);
	printf("%lld",ans);
	return 0;
}
```
