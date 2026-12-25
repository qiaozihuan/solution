这个题，没有人类了。

做这种题不能着急，要敢想敢猜，一步一步优化，才会摸到正解。

# 思路分析

不妨思考这样一个问题：如过确定了排列，那么如何对于任何 $0\le i\le n$。快速找出 $f(l,r)=i$ 的子区间个数。

假设排列中 $0$ 的位置为 $p_0$，当子区间不经过 $0$ 时为对应的 $\text{mex}$ 为 $0$，即 $p^2+(n-p)^2$。

假设 $[l,r]$ 为包含了 $1\sim k-1$ 的最小区间，假设此时 $k$ 的位置为 $p_k$，分类讨论：

1. $p_k\in [l,r]$，此时不存在 $f(l,r)=k$，因为一旦满足 $[l,r]$ 包含了 $1\sim k-1$，此时一定包含 $k$，对应的 $\text{mex}$ 一定 $>k$。

2. $p_k<l$，此时当区间左端点 $L\in (p_k,l],R\in [r,n]$ 时，$f(L,R)=k$。

3. $r<p_k$，此时区间右端点 $L\in [1,n],R\in [r,p_k)$，有 $f(L,R)=k$。

有什么用呢？发现一旦出现第二或第三种情况，原本的极小区间 $[l,r]$ 就会扩张到 $[l,p_k]$ 或 $[p_k,r]$，可以依据此设计 dp，设 $dp_{i,l,r}$ 表示插入 $1\sim i$，满足目前所有限制的合法排列数。

显然可以初始化 $dp_{0,i,i}$，依据 $c_i$ 的值转移：

1. 若 $c_i=0$，说明区间不会扩充，即若 $1\sim i-1$ 的极小区间为 $[l,r]$，加入 $i$ 后依然为 $[l,r]$，此时确定 $[l,r]$ 中有 $i-1$ 个数，剩下有 $(r-l+1)-(i-1)$ 个位置放数。

2. 若 $c_i$ 不等于 $0$，考虑 $i$ 出现的位置，若出现在 $j<l$，则需要满足 $(l-j)(n-r+1)=c_i$。若出现在 $j>r$，则需要满足 $l(j-r)=c_i$。

直接转移即可做到 $O(n^4)$，不难发现若确定了 $l,r$，则对应的 $j$ 可以直接获得，复杂度降低为 $O(n^3)$。

::::info[Code]
```cpp
#include <iostream>
#include <cstdio>
#define int long long
using namespace std;
const int mod=998244353;
const int N=305;
int n,dp[N][N][N],c[N];
signed main(){
	scanf("%lld",&n);
	for(int i=0;i<n;i++){
		scanf("%lld",c+i);
	}
	for(int i=1;i<=n;i++){
		if((i-1)*i/2+(n-i)*(n-i+1)/2==c[0])dp[0][i][i]=1;
	}
	for(int i=1;i<=n-1;i++){
		for(int l=1;l<=n;l++){
			for(int r=l+i,p;r<=n;r++){
				if(c[i]==0){
					dp[i][l][r]=dp[i-1][l][r]*(r-l-i+1)%mod;
					dp[i][l][r]%=mod;
				}else{
					if(c[i]%(n-r+1)==0){
						p=c[i]/(n-r+1);
						dp[i][l][r]+=dp[i-1][l+p][r];
						dp[i][l][r]%=mod;
					}
					if(c[i]%l==0){
						int p=c[i]/l;
						dp[i][l][r]+=dp[i-1][l][r-p];
						dp[i][l][r]%=mod;
					}
				}
			}
		}
	}
	printf("%lld\n",dp[n-1][1][n]);
	return 0;
} 
```
::::

不难发现题目最后的 $n\le 5\times 10^5$，~~做题的时候大家都应该能感受到深深的绝望感~~。不过可以继续优化。

首先可以发现一个性质，当我们确定 $i,l$ 时，对应的 $r$ 是唯一的。首先，假设 $[l,r]$ 为包含 $1\sim i$ 的极小区间，则 $f(L,R)\ge i+1$ 的充要条件是 $L\le l,r\le R$，即合法区间个数为 $l(n-r+1)$。而 $\text{mex}\ge i+1$ 的区间个数题目已经给出，所以一定可以唯一确定，这样就将第三维舍掉了。复杂度优化到 $O(n^2)$。

::::info[Code]
```cpp
#include <iostream>
#include <cstdio>
using namespace std;
const int mod=998244353;
typedef long long ll;
const int N=5005;
int n;
ll dp[N][N],c[N],sum;
signed main(){
	scanf("%lld",&n);
	for(int i=0;i<n;i++){
		scanf("%lld",c+i);
	}
	sum=n*(n+1)/2-c[0];
	for(int i=1;i<=n;i++){
		if((i-1)*i/2+(n-i)*(n-i+1)/2==c[0])dp[0][i]=1;
	}
	for(int i=1;i<n;i++){
		sum-=c[i];
		for(int l=1;l<=n;l++){
			if(sum%l==0){
				int r=n+1-sum/l,p;
				if(c[i]==0){
					dp[i][l]=dp[i-1][l]*(r-l-i+1)%mod;
				}else{
					if(c[i]%(n-r+1)==0){
						p=c[i]/(n-r+1);
						dp[i][l]+=dp[i-1][l+p];
						dp[i][l]%=mod;
					}
					if(c[i]%l==0){
						int p=c[i]/l;
						dp[i][l]+=dp[i-1][l];
						dp[i][l]%=mod;
					}
				}
			}
		}
	}
	printf("%lld\n",dp[n-1][1]);
	return 0;
} 

```
::::

最后会发现，若 $[l,r]$ 在 $i$ 阶段会用到，一定是和 $c_i$ 的因数有一些关系，启发我们状态数实际上是 $O(n\sqrt{n})$ 的。

这样暴力从 $dp_{0,i,i}$ 出发，不断拓展，每次只保留有用的状态转移，复杂度为 $O(n\sqrt{n})$。

::::info[Code]
```cpp
#include <iostream>
#include <cstdio>
#include <vector>
#define int long long
using namespace std;
typedef long long ll;
const int mod=998244353;
const int N=5e5+10;
vector<int>sta,nxt;
int vis[N],n;
ll dp[2][N],to[2][N],c[N];
ll calc(int n){return 1ll*n*(n+1)/2;}
signed main(){
	scanf("%lld",&n);
	for(int i=0;i<n;i++)scanf("%lld",c+i);
	for(int i=1;i<=n;i++){
		if(calc(i-1)+calc(n-i)==c[0]){
			dp[0][i]=1,sta.push_back(i),to[0][i]=i;
		}
	}
	for(int i=1;i<n;i++){
		int o,p,r,L,R;
		nxt.clear();o=(i&1);
		for(auto l:sta){
			if(vis[l])continue;
			vis[l]=1,r=to[o^1][l];
			if(c[i]==0){
				if(r-l+1-i>=1){
					dp[o][l]=(dp[o][l]+dp[o^1][l]*(r-l+1-i)%mod)%mod;
					nxt.push_back(l),to[o][l]=r;
				}
			}else{
				if(c[i]%l==0){
					R=r+c[i]/l;
					dp[o][l]=(dp[o][l]+dp[o^1][l])%mod;
					nxt.push_back(l),to[o][l]=R;
				}
				if(c[i]%(n-r+1)==0){
					L=l-c[i]/(n-r+1);
					dp[o][L]=(dp[o][L]+dp[o^1][l])%mod;
					nxt.push_back(L),to[o][L]=r;
				}
			}
		}
		for(auto l:sta)vis[l]=0,dp[o^1][l]=0;	
		sta.swap(nxt);
	}
	printf("%lld\n",dp[(n-1)&1][1]);
	return 0;
}
```
::::
