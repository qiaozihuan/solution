搞笑做法~~目前好像是代码最短的~~

首先，我们显然的有从后往前每次取大于上一段的最短的一段，预处理前缀和再暴力二分，最劣复杂度 $O(n^2\log(n))$

这样在刻意构造的数据下显然会 TLE，我们观察我们进行的查询，不难发现其中有大量重复的，所以考虑记忆化。但是直接记忆化 $f_{i,j}$ 表示到 $i$ 号位置，后一段为 $[i+1,j]$ 直接存会爆空间，用 unordered_map 会 TLE。

所以我们继续观察，发现其实对每个位置的查询中的连续段并不多，只记忆化上一次查询。

复杂度 $O(能过)$，感性理解一下，如果 $a_i\geq a_{i-1}$，次数非常有限，否则可以靠记忆化的内容比较快速的完成查询。

如果不放心觉得这样可能还会被卡可以尝试每个位置记忆化两个或三个。

具体细节见代码


```cpp
#include<bits/stdc++.h>
#define ll long long
#define N 100009
#define fi first
#define se second
using namespace std;
ll s[N];
int n;
ll f[N]; //f[i]表示上次记忆化的是哪个查询
pair<ll,int> g[N];//上次记忆化的内容
pair<ll,int> calc(int x,ll y){//参数x表示区间[0,x]，y表示后面一段的和，返回值里面first是前面几段的值，second是前面有几段
	ll z=s[x]-y;
	if(z<=0||(!x)) return make_pair(0ll,0);
	if(y&&f[x]==y) return g[x];
	int t=lower_bound(s+1,s+x+1,z)-s;
	auto tmp=calc(t-1,s[x]-s[t-1]);
	tmp=make_pair(tmp.fi+1ll*(tmp.se+1)*t,tmp.se+1);
	g[x]=tmp;f[x]=y;
	return tmp;
}
int main(){
	scanf("%d",&n);
	for(int i=1;i<=n;i++){
		scanf("%lld",&s[i]);s[i]+=s[i-1];
		auto tmp=calc(i,0ll);
		printf("%lld ",tmp.fi+1ll*(tmp.se+1)*(i+1));
	}
	return 0;
}
```
