### [题目传送门](https://www.luogu.com.cn/problem/P4063)

## 展示题意

多康几次就能理解：目标是构造长度为 $n$ 的序列，满足以下条件：

- $1 \le A_i \le r_i$。

- 对于任意 $3 \le i \le n$ ，令 $R$ 为 $A_1$ 至 $A_{i-2}$  中大于等于 $A_{i−1}$ 的**最小值**，$L$ 为 $A_1$ 至 $A_{i−2}$ 中小于等于 $A_{i−1}$ 的**最大值**。 $A_i$ 必须满足 $L \le A_i \le R$。如果不存在**大于等于** $A_{i−1}$ 的，那么 $R=+∞$；如果不存在**小于等于** $A_{i−1}$ 的，那么 $L=−∞$。

### 思路

我们考虑使用动态规划，定 $dp_{i,x,l,r}$ 表示长度为 $i$，$a[i]$ 的值为 $x$，前 $i-1$ 个数小于等于 $x$ 的最大值为 $L$，前 $i-1$ 个数大于等于 $x$ 的最小值。

**则：**

- 当三数互不相等时，推一推就能发现：$a_{i-1}$ 等于 $l$ 或 $r$。

- 当三数其中有两数相同时，不成立。

- 当 $x=l=r$ 时，这个时候就有两种情况：

  - $A_{i-1} = x$；
 
  - $A_{i-1} \ne x$；
 
  这两种情况分别分开循环。

最后好像还可以压维哦！！

**预处理环节**：

提前求所谓的正无限与负无限，看好数据范围：负无限为零，正无限就是限制 $A$ 数组的 $R_i$ 最大值加一。

## AC CODE

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define mod 998244353
int n;
int r[55];
int f[155][155][155];
int sl[155][155][155];
int sr[155][155][155];
int maxx;
int ans;
signed main() {
	cin>>n;
	for(int i=1;i<=n;i++) {
		cin>>r[i];
		maxx=max(maxx,r[i]+1);
	}
	for(int i=0;i<=maxx;i++) {
		sl[0][i][maxx]=sr[0][0][i]=1;
	}
	for(int i=1;i<=n;i++) {
		memset(f,0,sizeof(f));
		for(int ai=1;ai<=r[i];ai++) {
			for(int l=0;l<ai;l++) {
				for(int r=ai+1;r<=maxx;r++) {
					f[ai][l][r]=(sl[l][l][r]+sr[r][l][r])%mod;
				}
			}
			for(int r=ai;r<=maxx;r++) {
				f[ai][ai][ai]=(f[ai][ai][ai]+sl[ai][maxx][r])%mod;
			}
			for(int aj=0;aj<=maxx;aj++) {
				if(aj!=ai) {
					f[ai][ai][ai]=(f[ai][ai][ai]+sl[aj][aj][ai]+sr[aj][ai][aj])%mod;
				}
			}
		}
		memset(sl,0,sizeof(sl));
		memset(sr,0,sizeof(sr));
		for(int ai=1;ai<=r[i];ai++) {
			for(int l=0;l<=maxx;l++) {
				for(int r=ai;r<=maxx;r++) {
					sl[ai][l][r]=(f[ai][l][r]+(!l ? 0 : sl[ai][l-1][r]))%mod;
				}
			}
		}
		for(int ai=1;ai<=r[i];ai++) {
			for(int l=0;l<=ai;l++) {
				for(int r=maxx;r>=0;r--) {
					sr[ai][l][r]=(f[ai][l][r]+sr[ai][l][r+1])%mod;
				}
			}
		}
	}
	for(int ai=1;ai<=r[n];ai++) {
		for(int l=0;l<=ai;l++) {
			for(int r=ai;r<=maxx;r++) {
				ans=(ans+f[ai][l][r])%mod;
			}
		}
	}
	printf("%lld",ans);
	return 0;
}
```

**~~点个赞吧qwq。~~**
