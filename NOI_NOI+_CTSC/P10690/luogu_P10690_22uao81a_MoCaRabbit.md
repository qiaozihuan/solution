好久没写过题解了，赶紧来水一篇。

这边观察到数据范围非常小，于是开卡。

首先，一种做法是设 $t_{l,r}$ 为以 $l$ 开头的区间中右端点小于等于 $r$ 的异或和最大值。

查询时枚举所有左端点就行了。

这样就可以做到 $O(n^2+nm)$，但空间 $O(n^2)$，好像会炸。

那我们来算算 $\dfrac{12000\times 12000\times 4}{1024*1024}$ 大约是 549MB，好像真可以卡。

又发现一个长度为 $n$ 的序列的区间数量大概是 $\dfrac{n^2}{2}$ 个。

所以只用开大约 274MB 的空间，就可以过了。

具体实现可以用 `vector`。

注意解密时会爆 `long long`。

```cpp
#include<bits/stdc++.h>
using namespace std;
int n,m,s[12010];
vector<int>t[12010];
signed main() {
	cin>>n>>m;
	for(int i=1;i<=n;i++) cin>>s[i],s[i]^=s[i-1];
	for(int i=1;i<=n;i++){
		t[i].resize(n-i+1);
		t[i][0]=s[i]^s[i-1];
		for(int j=1;j<=n-i;j++) t[i][j]=max(t[i][j-1],s[i+j]^s[i-1]);
	}
	int lans=0;
	while(m--){
		long long l,r;
		cin>>l>>r;
		l=(l+lans)%n+1,r=(r+lans)%n+1;
		if(l>r) swap(l,r);
		int ans=0;
		for(int i=l;i<=r;i++) ans=max(ans,t[i][r-i]);
		cout<<(lans=ans)<<"\n";
	}
	return 0;
}
```
