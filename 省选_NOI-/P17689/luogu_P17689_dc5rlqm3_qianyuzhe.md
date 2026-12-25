## 题意简述

定义：

- $\operatorname{GCD}(l,r)=\gcd\limits_{i=l}^ra_i$
- $\operatorname{Max}(l,r)=\max\limits_{i=l}^ra_i$。

给定序列 $a_1,\dots,a_n$，求 $\sum\limits_{l=1}^n\sum\limits_{r=l}^n\operatorname{GCD}(l,r)\operatorname{Max}(l,r)$ 的值。

## 题目分析

$\gcd$ 是比较难做的，我们考虑先处理这个。从左到右扫描 $r$，根据经典结论，本质不同的 $\operatorname{GCD}(l,r)$ 区间只有 $\mathcal O(\log V)$ 个，存一下它们。

现在我们需要对于每一个 $\operatorname{GCD}(l,r)$ 区间快速求出 $\sum\limits_{i=l}^r\operatorname{Max}(i,r)$ 的值，用单调栈维护一下 $\max$ 的变化位置和前缀和，二分找出分界点后直接算即可。

时间复杂度 $\mathcal O(n\log n\log V)$。

## 代码

```cpp
#include<bits/stdc++.h>
#define mod 1000000007
#define int long long
#define N 200005
using namespace std;
int n,c,p,f,i,j,a[N],s[N],q[N];
vector<pair<int,int> >u,v;
signed main(){
	cin.tie(0)->sync_with_stdio(0);
	cin>>n;
	for(i=1;i<=n;i++){
		cin>>a[i];
		for(auto&j:v)j.second=__gcd(j.second,a[i]);
		v.emplace_back(i,a[i]);
		u={v[0]};
		for(j=1;j<v.size();j++)if(v[j].second!=v[j-1].second)u.push_back(v[j]);
		v=move(u);
		while(c&&a[i]>=a[s[c]])c--;
		q[c+1]=(q[c]+(i-s[c])*a[i])%mod;
		s[++c]=i;
		for(j=0;j<v.size();j++){
			p=lower_bound(s+1,s+c+1,v[j].first)-s;
			f=(f+(q[c]-q[p]+(s[p]-v[j].first+1)*a[s[p]])%mod*(v[j].second-(j?v[j-1].second:0)))%mod;
		}
	}
	cout<<f;
}
```
