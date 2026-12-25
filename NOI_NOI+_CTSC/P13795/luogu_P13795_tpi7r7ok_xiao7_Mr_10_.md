## 前言

模拟赛题，之前没见过这个 trick，现在会了，但估计睡一觉就 forget all about it 了。

## 正文

首先发现 $n \le 30$，这启示我们做法大概是暴力设计状态并分析状态数。考虑交换操作的维护方法，一个简单的想法是正难则反，倒序考虑还原询问序列，这显然是等价的。具体而言从最终合法状态（所有位置归位）跑 dp，记录当前序列状态 $s$ 转移，查询时直接查询对应状态，但状态数是爆炸的。

从置换环的角度思考。对于一组确定的排列状态 $p_i$，建图时令 $i$ 连向 $p_i$，对于一次交换，我们发现如下性质：

1. 如果 $p_i$ 和 $p_j$ 在同一个环上，交换之后整个环会被分裂成两个环。

2. 如果 $p_i$ 和 $p_j$ 不在同一个环上，交换后相当于是把它们所属的两个环合并在一起。

整个交换过程中，我们考虑只关注环的大小，而不关心其编号。想到这一点的灵感来自最终 $p_i = i$ 的状态，这里我们会有一种 $n$ 个大小为 $1$ 的环的状态，有 $n$ 个大小为 $1$ 的环的状态也只对应着一种排列。这启示我们按环的大小做 dp，意味着我们不需要考虑标号问题了。

这样我们的状态数实际上是整数拆分级别的 $p(n)$，实际测试总状态数 $S$ 至多为 $5604$，完全可以接受。

于是我们设计状态为 $f_{i,s}$ 表示在前 $i$ 次交换操作后，当前所有环的状态是 $s$。其中 $s_i$ 表示大小为 $i$ 的环的个数，初始化 $s_1 = n$ 且 $f_{0,s} = 1$。

转移大致分为两种：合并和拆分。细分为四种情况：

- 合并两个大小为 $x,y$ 的环，其中 $x<y$。转移系数是 $s_x \times s_y \times x \times y$，表示在第一个环中选 $x$ 条边，在第二个环中选 $y$ 条边，再考虑相同大小的环有多少个。

- 合并两个大小为 $x$ 的环。系数是 $\frac{s_x \times (s_{x}-1)}{2}\times x^2$，只是环数量的变化。

- 将一个大小为 $x+y$ 的环拆分为两个大小分别为 $x,y$ 的环，注意这里要求 $x \neq y$。转移系数是 $s_{x+y} \times (x+y)$，可以理解为选 $x+y$ 个点交换并乘上环个数。

- 将一个大小为 $x$ 的环拆分为两个大小均为 $\frac{x}{2}$ 的环。转移系数是 $\frac{s_x \times x}{2}$，和第三条类似，只是需要注意环大小的问题以及 $x$ 的奇偶性，这里 $x$ 必须是偶数。

枚举所有合法状态 $s$ 并做以上转移，最终的 $f_{i,s}$ 为无标号的环计数答案，组合意义还原后需要将其除以 $\frac{n!}{\prod^{n}_{i=1} i^{s_i} s_i!}$。这里表示所有标号后除以每个环的合法排列方案以及对于个数所代表的系数。

如果存状态使用的是暴搜后用字典树之类的方法得到状态标号转移常数即为 $O(n)$，但是实际上用 map 会更简单并且 $O(\log S)$ 理论上是小于 $O(n)$ 的。总的复杂度取决于怎么存状态，我写的代码基于 map，时间复杂度为 $O(n^2 K \log S)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=45,mod=1e9+7;
int n,K,t,jc[N],inv[N],f[N],siz[N],col[N];
map <vector<int>,int> dp[2];
int fpow(int a,int b){
	int ans=1;
	while(b){
		if(b&1ll)ans=ans*a%mod;
		a=a*a%mod;
		b>>=1ll;
	}return ans;
}
int getf(int u){
	if(f[u]==u)return u;
	return f[u]=getf(f[u]);
}
void merge(int x,int y){
	x=getf(x),y=getf(y);
	if(x==y)return;f[x]=y,siz[y]+=siz[x];siz[x]=0;
}
void work(){
	vector <int> a(n+1,0),b(n+1,0);
	for(int i = 1;i <= n;i++)cin >> a[i],f[i]=i,siz[i]=1,col[i]=0;
	for(int i = 1;i <= n;i++)merge(i,a[i]);
	for(int i = 1;i <= n;i++)if(i==getf(i))col[siz[i]]++;
	for(int i = 1;i <= n;i++)b[i]=col[i];
	int ans = dp[K&1][b]*inv[n]%mod;
	for(int i = 1;i <= n;i++)ans=ans*fpow(i,col[i])%mod*jc[col[i]]%mod;
	cout << ans << "\n";
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	cin >> n >> K >> t;
	vector <int> a(n+1,0);a[1]=n;
	dp[0][a]=1;jc[0]=inv[0]=1;
	for(int i = 1;i <= 30;i++)jc[i]=jc[i-1]*i%mod;
	inv[30]=fpow(jc[30],mod-2);
	for(int i = 29;i >= 1;i--)inv[i]=inv[i+1]*(i+1)%mod;
	for(int i = 1;i <= K;i++){
		int now=(i&1),lst=now^1;dp[now].clear();
		for(auto it:dp[lst]){
			vector <int> s =it.first;int val = it.second;
			for(int j = 1;j <= n;j++){
				if(!s[j])continue;
				for(int k = j+1;k <= n;k++){
					if(!s[k])continue;
					vector <int> nxt = s;
					nxt[j]--,nxt[k]--,nxt[j+k]++;
					dp[now][nxt]=(dp[now][nxt]+k*j*s[j]*s[k]%mod*val)%mod;
				}
				if(s[j]>1){
					vector <int> nxt = s;
					nxt[j]-=2;
					nxt[j*2]++;
					dp[now][nxt]=(dp[now][nxt]+val*(s[j]-1)*s[j]/2ll*j%mod*j)%mod;
				}
				for(int k = 1;k < j-k;k++){
					vector <int> nxt=s;
					nxt[k]++,nxt[j-k]++;nxt[j]--;
					dp[now][nxt]=(dp[now][nxt]+val*s[j]*j%mod)%mod;
				}
				if(j%2==0){
					vector <int> nxt=s;
					nxt[j]--,nxt[j/2]+=2;
					dp[now][nxt]=(dp[now][nxt]+val*j*s[j]/2ll)%mod;
				}			
			} 
		}
	}
	for(int i = 1;i <= t;i++)work();
	return 0;
}
```
