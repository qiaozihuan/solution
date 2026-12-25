题意已经够简洁了不再赘述。

如果没有药品合成的魔法，那么很显然是个简单的多重背包。但是有魔法，且有使用魔法的限制次数，这启示我们可以把魔法看做第二种容量。

考虑到魔法合成可以嵌套，所以可以求出第 $i$ 种药品通过使用 $j$ 次魔法的最小代价，设为 $f_{i,j}$。但是不太好转移，再创造一个辅助的转移数组 $g_{i,j}$，表示使用某种魔法时，前 $i$ 种原料在使用 $j$ 次魔法后的最小代价。

转移：
1. $g_{i,j} \gets \min(g_{i,j},f_{l_i,k}+g_{i-1,j-k})$；
2. $f_{i,j} \gets \min(f_{i,j},g_{num,j-1})$。

其中 $l_i$ 为使用魔法 $i$ 时的第 $l_i$ 种原料，$k$ 为得到 $l_i$ 时使用的魔法次数。$num$ 为使用魔法的原料数量。

令 $dp_{i,j}$ 为花费 $i$ 的代价，使用 $j$ 次魔法后的最大**回收价**。

转移：$dp_{i,j}=\max(dp_{i,j},dp_{i-f_{k,l},j-l}+val_k)$。其中 $val_k$ 为第 $k$ 种药品的回收价。

最后的答案就是 $\max\limits_{0\le i\le V,0\le j\le K}(dp_{i,j}-i)$。

代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
#define IOS ios::sync_with_stdio(false);cin.tie(0);cout.tie(0)
#define endl '\n'
const int N=1005;
const int M=305;
const int K=35;
inline int max(int lty,int yzl){return lty>yzl?lty:yzl;}
inline int min(int lty,int yzl){return lty<yzl?lty:yzl;}
int n,m,V,k;
const int inf=0x3f3f3f3f;
int dp[N][K];
int w[M],v[M];
int f[M][K],g[M][K];
struct magic{
	int t,p;
	int a[M];
}mg[M];
int main(){
	IOS;
	cin>>n>>m>>V>>k;
	for(int i=1;i<=n;++i)cin>>w[i]>>v[i];
	for(int i=1;i<=m;++i){
		cin>>mg[i].t>>mg[i].p;
		for(int j=1;j<=mg[i].p;++j)
			cin>>mg[i].a[j];
	}
	for(int i=1;i<=n;++i)for(int j=0;j<=k;++j)f[i][j]=w[i];
	for(int i=1;i<=k;++i){
		for(int j=1;j<=m;++j){
			for(int l=1;l<=mg[j].p;++l){
				for(int t=0;t<=i;++t){
					g[l][t]=inf;
					for(int tt=0;tt<=t;++tt)
						g[l][t]=min(g[l][t],g[l-1][t-tt]+f[mg[j].a[l]][tt]);
				}
			}
			f[mg[j].t][i]=min(f[mg[j].t][i],g[mg[j].p][i-1]);
		}
	}
	for(int i=1;i<=n;++i)
		for(int t=0;t<=k;++t)
			for(int tt=0;tt<=t;++tt)
				for(int j=f[i][tt];j<=V;++j)
					dp[j][t]=max(dp[j][t],dp[j-f[i][tt]][t-tt]+v[i]);
	int res=0;
	for(int i=0;i<=V;++i)for(int j=0;j<=k;++j)res=max(res,dp[i][j]-i);
	cout<<res<<endl;
	return 0;
}
```
[记录](https://www.luogu.com.cn/record/283132574)。
