首先，我们发现，如果 $a$ 的非严格下降的长度 $\ge 3$，那么一定不存在 $k$ 有解，原因显然。

我们定义前缀 max 数组为 $b$，后缀 min 的数组为 $c$，我们按照所有 $b_i<c_{i+1}$ 为端点分段，那么相邻的两段完全不受里面怎么选择的影响，我们把这个转成了一个独立的问题。

通过手玩可以发现，我们要么选择这一段所有满足 $b_i = a_i,b_{i-1}<b_i$ 的位置，要么都不选选补集，证明大概就是，如果我不选择全满足那个条件的点，无法调整出另外一个合法的解。

记每一段要么选 $x$ 个要么选 $y$ 个，那么至少要选择 $\min\{x,y\}$ 个，然后可以选择多选 $|x-y|$ 个，这就是一个 01 背包问题了，直接暴力做是 $O(\frac{n^2}{w})$ 的，无法通过。

考虑优化，我们发现多选的总和至多是 $n$ 的，我们把相同的合并一下，那么种类数是 $\sqrt n$ 量级的，上多重背包的二进制分组优化即可做到 $O(\frac{n\sqrt n\log n}{w})$ 了。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=4e5+10;
int a[N],n,b[N],vis[N],c[N];
bitset<N>f;
int cnt[N];
#define pii pair<int,int>
vector<bool> increasing_split(vector<int>A){
	n=A.size();for (int i=1;i<=n;i++) a[i]=A[i-1];c[n+1]=2e9;
	vector<int>tmpp;
	for (int i=1;i<=n;i++){
		if (tmpp.empty()||tmpp.back()>=a[i]) tmpp.push_back(a[i]);
		else tmpp[upper_bound(tmpp.begin(),tmpp.end(),a[i],greater<int>())-tmpp.begin()]=a[i];
		if (tmpp.size()>2){vector<bool>tmp;tmp.resize(n+1);return tmp;}
	}
	for (int i=1;i<=n;i++) b[i]=max(b[i-1],a[i]);
	for (int i=n;i>0;i--) c[i]=min(c[i+1],a[i]);
	for (int i=1;i<=n;i++) if (a[i]==b[i]&&b[i-1]<b[i]) vis[i]=1;
	int sum=0,last=1;
	for (int i=1;i<=n;i++) if (b[i]<c[i+1]){
		int x=0,y=0;
		for (int j=last;j<=i;j++) x+=vis[j],y+=1-vis[j];
		cnt[abs(x-y)]++,sum+=min(x,y); 
		last=i+1;
	}
	f.set(sum);
	for (int i=1;i<=n;i++) if (cnt[i]){for (int j=1;j<=cnt[i];j<<=1) f|=f<<j*i,cnt[i]-=j;f|=f<<cnt[i]*i;} 
	vector<bool>tmp;
	for (int i=0;i<=n;i++) tmp.push_back(f[i]);
	return tmp;
} 
```
