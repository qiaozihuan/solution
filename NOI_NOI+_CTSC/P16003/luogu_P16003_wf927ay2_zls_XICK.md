## Preface

感觉需要一个比较通用的东西，或者说从原理出发讲 DP of DP。

广告：欢迎参观我的博客 [My Blog](https://www.cnblogs.com/zlsBlog)，本题解的博客地址 [Sol](https://www.cnblogs.com/zlsBlog/p/23716239/Sol12)。

## Sol

DP of DP 确实比其它 DP 稍微抽象一点。

基于**确定性有限状态自动机（DFA）**，我们把内层 DP 视为一个状态（其实就是状压），考虑新加入字符对状态转移的贡献。

本来想挂个 OI wiki 上的 DFA 介绍，感觉有点广了，简单来讲，就是一个函数 $\delta\left(A,c\right)=B$，表示 $A$ 状态加上一个新字符 $c$ 后转移成 $B$，于是外层 DP 方程：

$$f_B=\sum_{\delta\left(A,c\right)=B}f_A$$

这个适用于计数情况的 DP of DP，其它的根据其特点改一下就行。

回到这题，[LGP2758 编辑距离](https://www.luogu.com.cn/problem/P2758) 就是内层的 DP，$dp_{i,j}$ 表示 $s$ 前 $i$ 位和 $t$ 前 $j$ 位的编辑距离，方程为：

$$dp_{i,j}=\min\left\{dp_{i-1,j}+1,dp_{i,j-1}+1,dp_{i-1,j-1}+\left[s_i \ne t_j\right]\right\}$$

注意到 $dp_{i,j}-dp_{i-1,j} \in \left\{ -1,0,1 \right\}$，我们把差分结果 $+1$ 后用**三进制**表示，然后 $\delta$ 函数是好实现的，例如 $\delta\left(A,c\right)$，把 $A$ 复原成原来的 $dp_{1\sim n,j}$ 然后按照上面的转移，再压缩回一个新状态即可。

求长度为 $n$ 的 $s$ 编辑距离为 $d$ 的所有串数，那么显然这些串的长度 $\in \left[\max(0,n-d),n+d\right]$，我们设计 $f_{j,mask}$ 表示考虑到长度为 $j$ 的 $t$（即答案串），内层 DP 状态为 $mask$ 的结果，于是枚举新字符 $c$ 很容易实现 $f_{j,\delta(mask,c)}\leftarrow f_{j-1,mask}$ 的转移。

最后就是答案统计，可以预处理一个 $ok_{mask}$ 表示 $mask$ 状态下的编辑贡献，于是 $j+ok_{mask}=d$ 时就可以贡献答案。

$\delta$ 函数相当于原 DP 的一次处理，是 $\mathcal{O}(n)$ 的，总复杂度 $\mathcal{O}(n 3^n V)$，$V$ 为字符集大小；



::::success[AC Code]
```cpp
#include <bits/stdc++.h>
#define zls rp++
#define ll long long
#define ull unsigned long long
using namespace std;
const ll inf=2e18;
const ll md=998244353;
string s;
int d,n,f[25][60005],N=1,p[15];
int to[60005][30],ok[60005],ans=0;
int g[15],h[15];
int delta(int mask,int c){
	for(int i=1;i<=n;i++)
		g[i]=mask%3-1,mask/=3;
	h[0]=1;
	for(int i=1;i<=n;i++)
		g[i]+=g[i-1],
		h[i]=min(min(g[i]+1,h[i-1]+1),g[i-1]+(p[i]!=c));
	int res=0;
	for(int i=n;i;i--)
		res*=3,
		res+=h[i]-h[i-1]+1;
	return res;
}
void work(){
	cin>>s>>d;
	n=s.size();
	if(!d){
		cout<<1;
		return ;
	}
	for(int i=1;i<=n;i++)p[i]=s[i-1]-'A'+1;
	for(int i=1;i<=n;i++)N*=3;
	for(int i=0;i<N;i++){
		int j=i,cnt=0;
		for(int t=1;t<=n;t++)
			cnt+=(j%3)-1,j/=3;
		ok[i]=cnt;
		for(int c=1;c<=26;c++)
			to[i][c]=delta(i,c);
	}
	f[0][N-1]=1;
	if(n==d)ans++;//空串 
	for(int i=1;i<=n+d;i++){
		for(int j=0;j<N;j++)
			if(f[i-1][j])
				for(int c=1;c<=26;c++)
					f[i][to[j][c]]=(f[i][to[j][c]]+f[i-1][j])%md;
		for(int j=0;j<N;j++)
			if(i+ok[j]==d)ans=(ans+f[i][j])%md;
	}
	cout<<ans;
}
int main(){
	//freopen("ansin.in","r",stdin);
	//freopen("ansout.out","w",stdout);
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	work();
	return 0;
}

```
::::
