#### [果冻融合](https://qoj.ac/problem/17328/statement/zh_cn)

​	题目大意是给定长为 $n$ 的 $h,w$ 序列，首尾相接成环，每次可以合并环上相邻两个点，它们合并之后 $h,w$ 分别是原来两者的最大值，求在经过可能 $0$ 次操作之后，所有剩下的 $h\times w$ 的最大值。$n\leq 3\times 10^5$。

​	环上的题基本上是要放到链上做的，我们考虑链怎么做。有一个简单的 $dp$，我们设 $f_i$ 表示前 $i$ 个能合并出来的最大的和，转移是简单的 $f_i=f_{j-1}+w(i,j)$ 其中 $w(i,j)$ 表示区间最大的 $h$ 乘最大的 $w$。这个做法是 $O(n^2)$ 的，如果有决策单调性就做完了，但是可惜了没有。我们考虑怎样子的决策是不优的，如果断点处既不是最大的 $h$ 也不是最大的 $w$，那给端点单开一段，区间缩减一点，可以发现区间的 $w$ 不变，还多增加了一个段，显然是更优的，于是我们可以知道最大值一定在两个端点处取到，于是 $w(i,j)=\max(h_i,w_j,h_jw_i)$ 这样子写首先不会让答案更优，其次可以转移所有的有效情况，因为最值在端点处取到，那这个分别对斜率是 $w_i$ 和 $h_i$ 开一棵李超线段树就可以简单求最值了。

​	那回到环上怎么做呢，根据前面的分析，最值一定在端点处取到，所以 $h$ 的最大值一定要么是在开头，有么是在结尾，于是放在开头做一次链，放在结尾做一次链就好了。$O(n\log V)$。
::::success[Code]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long 
const int N=3e5+5,V=1e6+5;
int n,h[N],w[N],h_[N],w_[N];
ll ans,f[N];
struct line{ int k; ll b; };
bool cmp(line x,line y,int X){ return 1ll*x.k*X+x.b>1ll*y.k*X+y.b; }
struct LiChao{
	line tr[(V<<2)+5];
	void change(int x,int l,int r,line v){
		bool flag1=cmp(v,tr[x],l),flag2=cmp(v,tr[x],r);
		if(flag1&&flag2){ tr[x]=v; return; }
		if(!flag1&&!flag2) return;
		if(l==r) return;
		int mid=(l+r)>>1;
		bool flag=cmp(v,tr[x],mid);
		if(flag) swap(tr[x],v),flag1^=1;
		if(flag1) change(x<<1,l,mid,v);
		else change(x<<1|1,mid+1,r,v);
	}
	ll ask(int x,int l,int r,int X){
		ll ret=1ll*tr[x].k*X+tr[x].b;
		if(l==r) return ret;
		int mid=(l+r)>>1;
		if(X<=mid) ret=max(ret,ask(x<<1,l,mid,X));
		else ret=max(ret,ask(x<<1|1,mid+1,r,X));
		return ret;
	}
}H,W;
void solve(){
	for(int i=1;i<=n;i++){
		H.change(1,1,V,{h[i],f[i-1]}),W.change(1,1,V,{w[i],f[i-1]});
		f[i]=max(H.ask(1,1,V,w[i]),W.ask(1,1,V,h[i]));
	}
	ans=max(ans,f[n]);
	for(int i=1;i<=(V<<2);i++) H.tr[i]={0,0},W.tr[i]={0,0};
}
int main(){
	scanf("%d",&n);
	for(int i=1;i<=n;i++) scanf("%d%d",&h[i],&w[i]);
	int pos=0;
	for(int i=1;i<=n;i++) if(h[i]>h[pos]) pos=i;
	int tot=1;
	for(int i=pos;i<=n;i++) h_[tot]=h[i],w_[tot]=w[i],tot++;
	for(int i=1;i<pos;i++) h_[tot]=h[i],w_[tot]=w[i],tot++;
	for(int i=1;i<=n;i++) h[i]=h_[i],w[i]=w_[i];
	solve();
	for(int i=1;i<n;i++) h[i]=h_[i+1],w[i]=w_[i+1];
	h[n]=h_[1],w[n]=w_[1];
	solve();
	printf("%lld\n",ans);
}
```

::::
