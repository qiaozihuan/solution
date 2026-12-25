## 前言

又是看数据范围知复杂度的一集。

## 思路

首先看眼数据范围猜是 $O(n2^k)$ 的算法，这里 $k=13$，可能是状压什么的，此为看到题的第一感觉。

看到前缀异或，那么肯定考虑差分之后变成单点修改怎么做（此处的差分都是定义在异或意义上的），然后前缀的话每次改两个点不好维护，那么把序列倒过来，就是要后缀异或使其单调不增（此后出现的数组都默认是倒转后的）。

考虑一个自然的 dp，在异或的差分数组往后扫，记 $f_{i,j}$ 为扫到第 $i$ 个时，值为 $j$ 的最小花费，那么显然会有两种转移：

如果不修改，那么枚举上一次的状态 $x$，如果 $a_i\oplus x \le x$，即加入这个能使得序列不增，那么直接更新。

如果修改，那么枚举当前 $i$ 的最终值，那么大于等于它的都可以转移，再加上修改的花销 $b_i$。

然后写写写，交一发，35 pts。

当 $a_i$ 较大的时候无法通过，为什么呢？

$a_i$ 的最终取值真的一定 $\le 2^{13}$ 吗？

由于单调不增，实际上只要考虑 $a_1$ ，如果进行了修改，那么对于高于 $2^{13}$ 的位，实际上可以任意取值，那么对于后面的有什么影响呢？考虑上面转移的第二种情况，对于高于 $2^{13}$ 的位，显然可以随便构造一下让它小一点，也就是说，对于低位来说就没有限制了。

即，钦定第一个必须修改，同时此后修改的转移是没有大小限制的，再 dp 一遍两者取较小值。

## 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int INF=1e16;
const int N=1ll<<13,M=5010;
int f[2][N],g[2][N],n,a[M],b[M];
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	int T;
	cin>>T;
	while(T--){
		cin>>n;
		for(int i=1;i<=n;i++){
			cin>>a[n-i+1];
		}
		a[0]=0;
		for(int i=n;i>=1;i--){
			a[i]=a[i]^a[i-1];
		}
		for(int i=1;i<=n;i++){
			cin>>b[n-i+1];
		}
		int mx=N;
		for(int x=0;x<mx;x++){
			f[1][x]=b[1];
			g[1][x]=0;
		}
		f[1][a[1]]=0;
		int ans=0;
		for(int i=2;i<=n;i++){
			for(int x=0;x<mx;x++){
				f[i&1][x]=INF;
				g[i&1][x]=INF;	
			}
			for(int x=0;x<mx;x++){
				if((x^a[i])<=x){
					f[i&1][x^a[i]]=min(f[i&1][x^a[i]],f[(i&1)^1][x]);
					g[i&1][x^a[i]]=min(g[i&1][x^a[i]],g[(i&1)^1][x]);
				}
			}
			int mn;
			mn=ans=INF;
			int mnn=INF;
			for(int x=mx-1;x>=0;x--){
				mn=min(f[(i&1)^1][x],mn);
				mnn=min(g[(i&1)^1][x],mnn);
				f[i&1][x]=min(f[i&1][x],mn+b[i]);
				ans=min(f[i&1][x],ans);
			}
			for(int x=0;x<mx;x++){
				g[i&1][x]=min(g[i&1][x],mnn+b[i]);
				ans=min(g[i&1][x]+b[1],ans);
			}
		}
		cout<<ans<<'\n';
	}
	return 0;
}
```
