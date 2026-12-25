本题目前题解区已有 $O(n \times r^3)$ 和 $O(n \times r^4)$ 的做法，但尚无 $O(n \times r^2)$ 的解法，于是来补一篇。

观察序列 $A$ 的性质：一定存在一个分界点 $i$，使得 $i$ 之前的元素全部互不相同，而 $i$ 之后的元素全部相同。因此，我们可以将算法分为两步处理：先只考虑全部互不相同的情况，最后再统计答案（如果直接 DP 可能会导致重复计数）。

考虑一个常见的 Trick：**提前 DP**。

设 $f_{i,l,r}$ 表示前 $i$ 个数**已经确定**，且 $A_{i+1}$ 的值域被限定在 $l$ 到 $r$ 的方案数。

转移非常显然。考虑从 $i$ 转移到 $i+1$，枚举 $A_{i+1}$ 的取值，假设为 $x$。

由于在 $A_1 \sim A_{i-1}$ 中必定包含 $l$ 和 $r$ 这两个值，因此 $A_{i+2} \in (l, x) \cup (x, r)$。

加上前缀和优化后，时间复杂度即可降为 $O(n \times r^2)$。

目前在洛谷上是最优解，最大测试点仅需 $66 \text{ ms}$。

```cpp
#include<iostream>
#include<cstdio>
#include<algorithm>
#include<cmath>
#include<cstring>
typedef long long LL;
using namespace std;
namespace Read{
	inline int read(){
		int f=0, d=1; char op;
		while(op=getchar(), !isdigit(op)) if(op=='-') d=-1;
		while(isdigit(op)) f=(f<<1)+(f<<3)+(op^48), op=getchar();
		return f*d;
	}
} using namespace Read;
namespace YYY{
	const int N=52, M=155, Mod=998244353, INF=0x3f3f3f3f;
	int n, a[N], minn[N];
	int f[N][M][M];
	signed main(){
		n=read();
		int maxx=0;
		for(int i=1; i<=n; i++) a[i]=read(), maxx=max(maxx, a[i]);
		minn[n+1]=INF;
		for(int i=n; i>=1; i--) minn[i]=min(minn[i+1], a[i]);
		f[0][0][maxx+1]=1;
		int ans=minn[1];
		for(int i=1; i<n; i++){
			for(int l=0; l<=maxx+1; l++){
				int sum=0;
				for(int r=maxx+1; r>l; r--){
					if(r<=a[i]) f[i][l][r]=sum;
					sum=(sum+f[i-1][l][r])%Mod;
				}
			}
			for(int r=0; r<=maxx+1; r++){
				int sum=0;
				for(int l=0; l<r; l++){
					if(l<=a[i]) f[i][l][r]=(f[i][l][r]+sum)%Mod;
					sum=(sum+f[i-1][l][r])%Mod;
				}
			}
			//计算从后面开始全部相同的方案 
			if(i+2<=n){
				for(int l=0; l<=maxx+1; l++){
					for(int r=l; r<=maxx+1; r++){
						int L=l+1, R=min(r-1, minn[i+1]);
						int len=max(R-L+1, 0);
						ans=(ans+(LL)len*f[i][l][r])%Mod;
					}
				}
				for(int l=0; l<=maxx+1; l++){
					for(int r=l; r<=maxx+1; r++){
						int L=l+1, R=min(r-1, a[i+1]);
						int len=max(R-L+1, 0);
						if(l!=0 && l<=minn[i+2]) ans=(ans+(LL)f[i][l][r]*len)%Mod;
						if(r!=0 && r<=minn[i+2]) ans=(ans+(LL)f[i][l][r]*len)%Mod;
					}
				}
			}
		}
		//计算没有重复的 
		for(int l=0; l<=maxx+1; l++){
			for(int r=l; r<=maxx+1; r++){
				int L=l+1, R=min(r-1, a[n]);
				int len=max(R-L+1, 0);
				ans=(ans+(LL)len*f[n-1][l][r])%Mod;
			}
		}
		cout<<ans<<'\n';
		return 0;
	}
}
signed main(){
	return YYY::main();
}
```
