几个月前加入任务计划的，现在终于 A 了。

考虑分块，对于每个块预处理出对于每个值 $x$，依次对块内的每个值做变换后变成的数。$a_i$ 和 $v$ 都是在 $10^5$ 以内的数，所以我们也只用预处理出小于等于 $10^5$ 的 $x$ 值。对于每次询问，散块部分直接暴力，整块我们已经有预处理了。当块长取一个 $\Theta(\sqrt n)$ 级别的数时，总时间复杂度有 $\Theta(q\sqrt n)$。

那么如何预处理呢？

对于一个块 $[l,r]$，我们要求的用一个数组 $a_x$ 存储对于每个数 $x$，$0 \leq x \leq 10^5$，做 $i\sim r$ 的所有变换后变成的数，且要使 $i=l$。发现当 $i=r+1$ 时显然是容易的，直接 $a_x=x$。于是当 $i=r$ 时也是显然容易的。但是当 $i=r-1,r-2,\dots$ 就不是很容易了。但是发现这并不是没有规律的。从 $i+1$ 到 $i$ 也就是添加一个逆变换，其实就是把整个数组右移 $a_i$ 位，然后把原数组的 $[1,a_i]$ 翻转后添加到新数组的 $[0,a_i-1]$ 上。然后就可以用可持久化平衡树做了。

但是，你想打可持久化平衡树吗？

其实这本质上就是区间提取，区间复制，区间合并，区间翻转。当没有区间翻转时，这是容易地，可以用 stl 中的 rope 做。但是有区间翻转，难道就不可做了吗？

并不是。考虑用两个 rope，一个存正着的，一个存反着的，这样就就是两个 rope 之间的简单区间问题，直接做即可。由于 rope 时间复杂度是**不劣于** $\Theta(\sqrt n)$ 的（oi-Wiki上说是 $\Theta(\log n)$ 的，但是[这篇博客](https://zhuanlan.zhihu.com/p/675904773)上说的是 $\Theta(\sqrt n)$ 的，暂时存疑，反正不劣就完了），所以总时间复杂度是 $\Theta(n\sqrt n)$ 级别的。

其实 rope 跑得很慢。如果在我的代码用 rope 预处理完后加个 `return 0`（就是注释那个位置），这时最慢的点跑了 $1.5$ 秒，所以我感觉是 $\Theta(\sqrt n)$ 的。

无论如何，rope 代码很短，几下就打完了。

```cpp
#include<bits/stdc++.h>
#include<ext/pb_ds/assoc_container.hpp>
#include<ext/pb_ds/tree_policy.hpp>
#include<ext/rope>
#define int long long
#define double long double
#define rep(i,l,r) for(int i=(l),i##end=(r);i<=i##end;++i)
#define per(i,r,l) for(int i=(r),i##end=(l);i>=i##end;--i)
#define pii pair<int,int>
#define fi first
#define se second
#define pb push_back
#define rbtree(way) tree<way,null_type,less<way>,rb_tree_tag,tree_order_statistics_node_update>
using namespace std;
using namespace __gnu_cxx;
using namespace __gnu_pbds;
const int maxn=1e5+10,maxm=1e6+10,mod=998244353,bl=600,inf=INT_MAX;
inline int ksm(int x,int k,int mod=mod){
	int ans=1;
	for(;k;k>>=1,x=x*x%mod) if(k&1) ans=ans*x%mod;
	return ans;
}

int n,q,ans,a[maxn],pot[bl+10][maxn],blg[maxn];
rope<int> bt,bf,t,ft,adt,adf;

signed main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>n>>q;
	rep(i,1,n) cin>>a[i];
	rep(i,0,1e5) bt.pb(i),bf.pb(1e5-i);
	rep(i,0,(n-1)/bl){
		int l=i*bl+1,r=min(bl*(i+1),n),nw=0;
		t=bt,ft=bf;
		per(j,r,l) adt=ft.substr(1e5-a[j],a[j]),adf=t.substr(1,a[j]),
			t=(adt+t).substr(0,1e5+1),ft=(ft+adf).substr(a[j],1e5+1),blg[j]=i;
		for(int x:t) pot[i][nw++]=x;
	}
//
	rep(o,1,q){
		int l,r,v;
		cin>>l>>r>>v,l^=ans,r^=ans,v^=ans;
		if(blg[l]==blg[r]) rep(i,l,r) v=abs(v-a[i]);
		else{
			rep(i,l,(blg[l]+1)*bl) v=abs(v-a[i]);
			rep(i,blg[l]+1,blg[r]-1) v=pot[i][v];
			rep(i,blg[r]*bl+1,r) v=abs(v-a[i]);
		}
		cout<<(ans=v)<<'\n';
	}
	return 0;
}
```
