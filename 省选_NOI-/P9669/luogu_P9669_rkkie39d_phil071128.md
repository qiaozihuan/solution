打 ICPC2023 Jinan R 之前可能vp过这一场，但显然当时还不会这个题，今天模拟赛搬了此题很快秒了，记录一下。

首先，自底向上 DP 是很困难且不符合 DFN 实际意义的，我们考虑自上而下做。

总的个数（即 $ans_{1,1}$）是好求的，有转移方程：$h_{x}=\prod h_{y}\times son!$，其中 $son$ 是儿子个数。

那么有了初始边界即可向下递推，考虑由 $ans_{x,i}$ 转移到 $ans_{y,i+j}$。

相当于对每个儿子进行决策，我们需要记录以下两个信息：$y$ 是 $x$ 第几个遍历的子树，$y$ 前面遍历的子树 $siz$ 和是多少。分别记作 $s_1,s_2$。

记录前者是因为，转移系数是两个阶乘相乘的形式，记录后者则是考虑接下来在 dfs 序上的位置。更具体的：
$$
ans[x][i]\times \frac{s1!\times (son-s1-1)!}{son!}\to ans[y][i+s2]
$$
这一步可以轻松做到 $O(n^3)$，所以只需解决 $s_1$ 和 $s_2$。

我们将 $s_2$ 看作背包的容量，$s_1$ 看作背包的另一个维度，每个子树大小为物品体积，即可 $O(n^2)$ 对于每个 $x$ 求出答案。但是问题在于，在子树 $y$ 转移过程中，需要强制钦定 $y$ 不能选。

想到**退背包**，对于每个 $y$，再 $O(n^2)$ 的强制钦定不选即可。退背包有模板：[P4141 消失之物 - 洛谷 | 计算机科学教育新生态](https://www.luogu.com.cn/problem/P4141)，具体思想是：正序枚举背包大小，如果 $j< w_i$，那么一定不包含当前物品，$ans[j]=dp[j]$，否则，需要减去能转移到包含当前物品的个数，即 $ans[j]=dp[j]-ans[j-w[i]]$。


```cpp
#include <bits/stdc++.h>
#define int long long
#define pii pair<int,int>
#define fi first
#define se second
using namespace std;
int read(){
	char c=getchar();int h=0,tag=1;
	while(!isdigit(c)) tag=(c=='-'?-1:1),c=getchar();
	while(isdigit(c)) h=(h<<1)+(h<<3)+(c^48),c=getchar();
	return h*tag;
}
void fil(){
	freopen("gravekeeper.in","r",stdin);
	freopen("gravekeeper.out","w",stdout);
}
const int mod=998244353,N=510;
int dp[N][N],tmp[N],f[N][N],siz[N],fac[N];
int ans[N][N],n,h[N];
vector<int>s[N];
void calcsiz(int x,int fa) {
	siz[x]=1;
	h[x]=1;
	int tot=0;
	for(int y:s[x]) {
		if(y==fa) continue;
		calcsiz(y,x);
		tot++;
		h[x]=h[x]*h[y]%mod;
		siz[x]+=siz[y];
	}
	h[x]=h[x]*fac[tot]%mod;
} 
int ksm(int a,int b) {
	if(b==1) return a;
	int s=ksm(a,b/2);s=s*s%mod;
	if(b%2==1) s=s*a%mod;
	return s;
}
void dfs(int x,int fa) {
	vector<int>g;
	for(int y:s[x]) {
		if(y==fa) continue;
		g.push_back(y);
	}
	memset(dp,0,sizeof dp);
	dp[0][0]=1;//siz[x]=1
	for(int i=0;i<g.size();i++) {
		for(int j=n;j>=siz[g[i]];j--) 
		for(int k=1;k<=g.size();k++) {
			dp[j][k]=(dp[j][k]+dp[j-siz[g[i]]][k-1])%mod;
		}
	}
	memset(f,0,sizeof f);
	memset(tmp,0,sizeof tmp);
	int _inv=ksm(fac[g.size()],mod-2);
	for(int i=0;i<g.size();i++) {
		int y=g[i];
		f[0][0]=tmp[0]=1;
		int sum=0;
		for(int j=0;j<=siz[x];j++) {
			tmp[j]=0;
			for(int k=0;k<=g.size()-1;k++) {
				if(j<siz[y]) f[j][k]=dp[j][k];
				else f[j][k]=(dp[j][k]-f[j-siz[y]][k-1]+mod)%mod;
				tmp[j]+=(f[j][k]*fac[k]%mod*fac[g.size()-k-1]%mod);
				tmp[j]%=mod; 
			}
		}
		for(int j=0;j<=n;j++) {
			for(int k=1;k<=n&&k+j+1<=n;k++) {
				ans[y][k+j+1]=(ans[y][k+j+1]+ans[x][k]*tmp[j]%mod*_inv%mod)%mod;
			}
		}
	}
	for(int y:g) dfs(y,x);	
}
signed main(){
//	fil();
	n=read();
	fac[0]=1;
	for(int i=1;i<=n;i++) fac[i]=fac[i-1]*i%mod;
	for(int i=1;i<n;i++) {
		int u=read(),v=read();
		s[u].push_back(v);s[v].push_back(u);
	}
	calcsiz(1,0);
	ans[1][1]=h[1];
	dfs(1,0);
	for(int i=1;i<=n;i++) {
		int sum=0;
		for(int j=1;j<=n;j++) cout<<ans[i][j]<<' ';
		cout<<"\n";
	}
	return 0;
}
```
