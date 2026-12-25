[题目](https://www.luogu.com.cn/problem/P4333)

感谢 [da](https://www.luogu.com.cn/user/724448)[lao](https://www.luogu.com.cn/user/1346586) 讲解。

首先考虑什么样的序列是良列。

$$
P=\sum_{i=0}^{n-1}S_{i+1}\times 5^{i}\equiv 3 \pmod{8}\\
$$

发现 $5^{2x}\equiv 25^x \equiv 1 \pmod{8}$。

不妨设 $ev = \sum_{i=0,2\mid i}^{n-1}S_{i+1},od = \sum_{i=0,2\nmid i}^{n-1}S_{i+1},sum=od+ev$。

$$
ev+5od \equiv 3 \pmod{8}\\
5sum-4ev \equiv 3 \pmod{8}\\
3sum+4ev \equiv 5 \pmod{8}\\
\begin{cases}
sum\equiv 7\pmod{8},2\mid ev\\
sum\equiv 3\pmod{8},2\nmid ev\\
\end{cases}
$$

此时再考虑良序的条件。

如果一个序列存在 $a,b$ 一奇一偶。

此时选数一定可以使得 $a,b$ 在分别序列的两端。

而两种此时选法的 $a,b$ 和 $b,a$ 的差值为。

$$
a5^{n-2}+b5^{n-1}-(b5^{n-2}+a5^{n-1})=5^{n-2}(1-5)(a-b) \equiv 4\pmod{8}
$$

于是当 $sum \equiv 3 \pmod{4}$ 的且有奇有偶，那么一定为良列，至于必要性，因为 $\sum_{i=0}^{n-1}S_{i+1}\times 5^{i}\equiv 3 \pmod{4}$，所以这个是充要条件。

当全部为奇数时。

此时 $sum,n$ 的奇偶性相同（$n$ 为序列长度），那么 $n$ 必为奇数（否则必为刁列）。

那么 $P\equiv sum+4[\frac{n-1}{2}]\equiv sum+2(n-1)\equiv 3 \pmod{8}$。

这是必要条件，再根据前面的可以知道这是充分的，于是这是充要条件。

进一步转换，考虑把序列所有的奇数加 $2$，设有 $c$ 个奇数。

当全部为偶数时显然为刁列。

此时有 $c\equiv sum(\bmod 2)$。

可以记新的和 $A=sum+2c$。

那么我们可以进一步进行调整。

当有奇有偶时，$A\equiv 1\pmod{4}$ 是良列否则为刁列。

当全部为奇时，$A\equiv 5\pmod{8}$ 是良列否则为刁列。

当全部为偶时，为刁列。

此时再进行统计答案。

考虑容斥，不合法的情况是有一个良列，一个刁列，另一个任意选。

设 $dp_{u}$ 表示以 $u$ 为端点 $u\sim v$ 为良列的 $v$ 的数量（$v\neq u$）。

那么 $ans=\binom{m}{3}-\frac{1}{2}\sum_{i=1}^{m}dp_{i}(m-1-dp_{i})$。

此时换根 DP 转移即可。

时间复杂度 $O(M)$。

:::success[code]
```cpp
#include<bits/stdc++.h>
#define rep(i,l,r) for(int (i)=(l);(i)<=(r);++(i))
#define per(i,r,l) for(int (i)=(r);(i)>=(l);--(i))
using namespace std;
#define getc() (uu==vv&&(vv=(uu=In)+fread(In,1,1<<15,stdin),uu==vv)?EOF:*uu++)
char In[1<<15],*uu=In,*vv=In;
template<class T>
void R(T &x){
	char c=getc();bool f=0; x=0;
	for(;!isdigit(c);f|=(c=='-'),c=getc());
	for(;isdigit(c);x=(x<<1)+(x<<3)+(c^48),c=getc());
	f&&(x=-x);
} 
using ll = long long;
const int N=1e5+5,inf=1e9;
int m,f[N];
ll a[N],g[N][8][3],dp[N][8][3];//ev,od,ev&od 
void solve(){
	R(m);ll x;
	rep(i,1,m){
		R(f[i]),R(x);x=(x%8+8)&7;
		a[i]=(x+(x&1)*2)&7;
		dp[i][a[i]][x&1]=1;
	}
	per(i,m,2)
		rep(la,0,7){
			int j=(la+a[f[i]])&7;
			bool p=a[f[i]]&1;
			g[i][j][2]+=dp[i][la][2];
			dp[f[i]][j][2]+=dp[i][la][2];
			g[i][j][2]+=dp[i][la][p^1];
			dp[f[i]][j][2]+=dp[i][la][p^1];
			g[i][j][p]+=dp[i][la][p];
			dp[f[i]][j][p]+=dp[i][la][p];
		}
	rep(i,2,m)
		rep(la,0,7){
			int j=(la+a[i])&7;
			bool p=a[i]&1;
			dp[i][j][2]+=dp[f[i]][la][2]-g[i][la][2];
			dp[i][j][2]+=dp[f[i]][la][p^1]-g[i][la][p^1];
			dp[i][j][p]+=dp[f[i]][la][p]-g[i][la][p];
		}
	ll ans=1ll*m*(m-1)*(m-2)/6,res=0;
	rep(i,1,m)x=dp[i][1][2]+dp[i][5][2]+dp[i][5][1]-(a[i]==5),res+=x*(m-1-x);
	cout<<ans-(res>>1)<<'\n';
}
int main(){
//	freopen("a.in","r",stdin);
//	freopen("a.out","w",stdout);
	solve();
}
```
:::
