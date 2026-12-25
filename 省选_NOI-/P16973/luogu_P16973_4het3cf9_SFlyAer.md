还挺不错的一题。

首先按照下标 dp 是错的，考虑按照值域 dp。

先进行离散化。

如果所有的数不同，那么显然可以保留不切的 $(a_i,a_{i+1})$ 一定满足 $a_i+1=a_{i+1}$。

但是有重复元素。重复元素的顺序无所谓，所以相当于给重复元素找一个最优的内部顺序，然后按照上面的判断。

可以知道连续相同的一定不会断开。所以只需要另外考虑一下内部顺序中最前和最后的位置。

设 $f_i$ 为 $a_i$ 中最后的位置是 $i$，考虑转移到 $a_{i+1}$ 的过程：

- 如果 $cnt(a_{i+1})=1$，那么最前最后都是同一个地方，对于位置 $u$，可以是 $\max(f_v),a_v=i$，如果 $a_{u-1}+1=a_u$，那么也可以是 $f_{u-1}+1$。

- 否则有多个。存在 $a_{u-1}+1=a_u$ 可以发现维护最大的两个（这个是因为不能同时作为最前最后）转移就好了。

```cpp
#include <bits/stdc++.h>

using namespace std;

using ll = long long;

const int N = 1e6+6;

int n,h[N],ls[N],tot,f[N]; 
vector<int> g[N];

int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);

	cin>>n;
	for (int i=1; i<=n; i++){
		cin>>h[i];
		ls[++tot]=h[i];
	}
	sort(ls+1,ls+1+tot);
	tot=unique(ls+1,ls+1+tot)-ls-1;
	for (int i=1; i<=n; i++){
		h[i]=lower_bound(ls+1,ls+1+tot,h[i])-ls; 
		g[h[i]].push_back(i);
	}
	int ans=0;
	for (int i=2; i<=n; i++){
		if (h[i-1]==h[i]) ans++;
	}
	memset(f,-0x3f,sizeof f);
	for (auto u : g[1]){
		f[u]=0;
	}
	for (int i=2; i<=tot; i++){
		if (g[i].size()==1){
			int mx=0;
			for (auto u : g[i-1]) mx=max(mx,f[u]);
			for (auto u : g[i]){
				f[u]=mx;
				if (h[u-1]+1==h[u]) f[u]=max(f[u],f[u-1]+1);
			}
		}
		else{
			int mx=0;
			for (auto u : g[i-1]) mx=max(mx,f[u]);
			for (auto u : g[i]) f[u]=mx;
			int mx1=-1e9,mx2=-1e9;
			for (auto u : g[i]){
				if (h[u-1]+1==h[u]){
					int val=f[u-1]+1;
					if (mx1<val) mx2=mx1,mx1=val;
					else if (mx2<val) mx2=val;
				}
			}
			for (auto u : g[i]){
				if (h[u-1]+1==h[u]){
					int val=f[u-1]+1;
					if (val==mx1) f[u]=max(f[u],mx2);
					else f[u]=max(f[u],mx1);
				} else f[u]=max(f[u],mx1);
			}
		}
	}
	int mx=0;
	for (int i=1; i<=n; i++) mx=max(mx,f[i]);
	cout<<n-1-ans-mx<<"\n";
	return 0;
}
```
