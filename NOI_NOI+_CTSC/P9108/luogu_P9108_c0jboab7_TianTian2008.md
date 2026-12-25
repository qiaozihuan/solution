容易想到 $O(nm^2)$ 的 DP。

设 $f_{i,l,r}$ 为考虑了前 $i$ 列，第 $i$ 列区间为 $[l,r]$ 的方案数，有 $f_{i,l,r}=\sum\limits_{[u,v]\cap[l,r]\neq\empty}f_{i-1,u,v}$。

但两个区间有交其实不太好表示，所以我们用逆命题来表示：$f_{i,l,r}=\sum f_{i-1,u,v}-\sum\limits_{[u,v]\cap[l,r]=\empty}f_{i-1,u,v}=\sum f_{i-1,u,v}-\sum\limits_{v\le l}f_{i-1,u,v}-\sum\limits_{r\le u}f_{i-1,u,v}$。

不妨记 $\text{pre}_v=\sum f_{i-1,u,v},\text{suf}_u=\sum f_{i-1,u,v}$，然后给 $\text{pre}$ 做前缀和得 $\text{pre}'$、给 $\text{suf}$ 做后缀和得 $\text{suf}'$，则有 $f_{i,l,r}=\sum f_{i-1,u,v}-\text{pre}'_{l-1}-\text{suf}'_{r+1}$。

接下来我们发现从 $f_{i-1}\rightarrow f_i$ 的过程只需要 $\sum,\text{pre},\text{suf}$ 就够了，所以我们不维护 $f$ 了，转而维护 $\text{pre},\text{suf}$。

拆一下式子发现再给 $\text{pre}',\text{suf}'$ 做个前/后缀和就随便维护了。

```cpp
#include <iostream>
#include <cstdio>
#define int long long
using namespace std;
int n,m,mod,pre[2][10000010],suf[2][10000010],tp[10000010],ts[10000010];
signed main() {
	scanf("%lld%lld%lld",&n,&m,&mod);
	for(int i=1;i<=m;++i) {
		pre[1][i]=i;
		suf[1][i]=m-i+1;
	}
	for(int i=2;i<=n;++i) {
		int x=i&1,y=x^1;
		for(int j=1;j<=m;++j) {
			pre[y][j]=(pre[y][j]+pre[y][j-1])%mod;
			tp[j]=(tp[j-1]+pre[y][j])%mod;
		}
		for(int j=m;j>=1;--j) {
			suf[y][j]=(suf[y][j]+suf[y][j+1])%mod;
			ts[j]=(ts[j+1]+suf[y][j])%mod;
		}
		for(int j=1;j<=m;++j) {
			pre[x][j]=((pre[y][m]-suf[y][j+1])*j-tp[j-1])%mod;
			suf[x][j]=((pre[y][m]-pre[y][j-1])*(m-j+1)-ts[j+1])%mod;
		}
	}
	int ans=0;
	for(int i=1;i<=m;++i) ans=(ans+pre[n&1][i])%mod;
	printf("%lld",(ans+mod)%mod);
	return 0;
}
```
