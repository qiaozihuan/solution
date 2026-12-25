一个爆标做法，~~其实没啥用~~。

先过一下官解，设 $f_i$ 表示 $i$ 天最多确定几种食物，转移 $f_i=f_{i-a}+f_{i-b}$，暴力可以直接通过第一档。

天数会很大，考虑二分天数，如果我们会快速算某个 $f_i$ 就做完了。

考虑在一个二叉树上走，左右儿子是 $i-a$ 和 $i-b$，那么 $f_i$ 就是以它为根的叶节点数，就是内部点数加一。

假设有 $i$ 次 $-a$，$j$ 次 $-b$，他是内部节点的条件是 $ia+jb+a\le n$，不难发现 $j$ 上界是 $O(\log n)$ 的，枚举 $j$，得到 $i$ 的范围，算组合数可知内部点数。

直接做是 $O(T\log^3n)$ 的。

其实就是预处理一下组合数，超过 $10^{18}$ 就不做了，但是这样还是很多，算 $\binom{n}{m}$ 时如果 $m\in[0,3]$ 就直接算，不然就用提前预处理的组合数即可。

时间复杂度：$O(P+T\log^2 n)$，$P$ 表示预处理了多少个组合数，算出来是约 8.8 万个。

代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
int T;
ll n,a,b;
vector<ll>c[61];
ll C(ll m,ll k){
	k=min(k,m-k);
	if(!k)return 1;
	if(k==1)return m;
	if(k==2){
		if(m>2e9)return n;
		return m*(m-1)/2;
	}
	if(k==3){
		if(m>2e6)return n;
		return m*(m-1)*(m-2)/6;
	}
	if(m-k>=c[k].size())return n;
	return c[k][m-k];
}
bool chk(ll t){
	ll s=1;
	for(ll j=0;j<=(t-a)/b;j++)if((s+=C((t-a-j*b)/a+j+1,j+1))>=n)return 1;
	return 0;
}
int main(){
	cin.tie(0)->sync_with_stdio(0);
	for(int k=4;k<61;k++){
		__int128 v=1;
		for(ll m=k;v<1e18;m++){
			c[k].push_back(v);
			v=v*(m+1)/(m+1-k);
		}
	}
	cin>>T;
	for(int i=1;i<=T;i++){
		cin>>n>>a>>b;
		if(n==1){
			cout<<"0\n";
			continue;
		}
		ll l=a,r=a+__lg(n)*b;
		while(l<r){
			ll mid=(l+r)/2;
			if(chk(mid))r=mid;
			else l=mid+1;
		}
		cout<<l<<'\n';
	}
}
```
