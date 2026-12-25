## 一个结论

若 $a\gt b\gt c$，则 $a\operatorname{xor}c\gt\min\{a\operatorname{xor}b,b\operatorname{xor}c\}$。下作证明。

设 $a$ 写成二进制为 $\overline{a_na_{n-1}\dots a_1a_0}$，$b,c$ 类似。

如果 $a_n=b_n=c_n,a_{n-1}=b_{n-1}=c_{n-1},\dots,a_k=b_k=c_k$，则去掉 $a,b,c$ 二进制下的前 $n-k+1$ 位不改变 $a\operatorname{xor}c,a\operatorname{xor}b,b\operatorname{xor}c$。因此可以不妨设 $a_n,b_n,c_n$ 不全相同。由 $a\gt b\gt c$ 知 $a_n=1,c_n=0$。

因此当 $b_n=1$ 时 $a\operatorname{xor}b$ 的第 $n$ 位为 $0$，当 $b_n=0$ 时 $b\operatorname{xor}c$ 的第 $n$ 位为 $0$。故 $\min\{a\operatorname{xor}b,b\operatorname{xor}c\}$ 的第 $n$ 位必为 $0$。但 $a\operatorname{xor}c$ 的第 $n$ 位为 $(a_n+c_n)\bmod 2=1$，故 $a\operatorname{xor}c\gt\min\{a\operatorname{xor}b,b\operatorname{xor}c\}$。证毕！

## DP

令 $w(S)=w(\{x_1,x_2,\dots,x_k\})=\displaystyle\min_{1\le i\lt j\le k}\{x_i\operatorname{xor}x_j\}$，其中 $x_1\lt x_2\lt \dots \lt x_k$。（若 $k=1$ 则 $w(S)=+\infty$。）由上述结论知对 $p\lt q\lt r$，$x_p\operatorname{xor}x_r\gt\min\{x_p\operatorname{xor}x_q,x_q\operatorname{xor}x_r\}$。故 $w(S)=\displaystyle\min_{1\le i\lt k}\{x_i\operatorname{xor}x_{i+1}\}$。

现在原题要求将 $\{a_1,a_2,\dots,a_n\}$ 划分为两个集合 $S_0,S_1$，使 $w(S_j)\ge k_j$（$j=0,1$，这里的 $k_0$ 是原题的 $k_1$，这里的 $k_1$ 是原题的 $k_2$），求方案数。

考虑将 $\{a_i\}$ 从小到大排序。设 $dp_{i,p,t}$ 为已经划分了 $a_1,a_2,\dots,a_i$，$a_i$ 被划分到 $S_t$，且上一个被划分到 $S_{1-t}$ 的元素为 $a_p$（若 $p=0$ 意为此前没有元素被划分入 $S_{1-t}$），此时 $w(S_j)\ge k_j$（$j=0,1$）或有一个 $S_j$ 为空集的方案数。

设 $[A]$ 表示若 $A$ 为真其值为 $1$，若 $A$ 为假其值为 $0$。转移方程为：

$$
dp_{i,p,t}=
\begin{cases}
dp_{i-1,p,t}[a_{i-1}\operatorname{xor}a_i\ge k_t],\space p\neq i-1 \\
dp_{i-1,0,1-t}+\sum_{c=1}^{i-2}dp_{i-1,c,1-t}[a_i\operatorname{xor}a_c\ge k_t],\space p=i-1
\end{cases}
$$

初始值为：$dp_{1,0,0}=dp_{1,0,1}=1$。

注意到统计答案时 $S_0,S_1$ 不能为空集，故答案为

$$
\sum_{c=1}^{n-1}\sum_{t=0}^{1}dp_{n,c,t}
$$

这样直接转移就是 $O(n^2)$。

## 优化 DP

$$
dp_{i,p,t}=dp_{i-1,p,t}[a_{i-1}\operatorname{xor}a_i\ge k_t],\space p\neq i-1
$$

因此对于固定的 $p$，所有 $dp_{i,p,t}$（$i\gt p$）应该形如 $x,x,\dots,x,0,0,\dots,0$，其中 $x=dp_{p+1,p,t}$，变为 $0$ 的位置，就是某个 $i_0$ 使 $a_{i_0-1}\operatorname{xor}a_{i_0}\lt k_t$。

现在考虑**滚动数组**，把 $i$ 这一维去掉。遍历 $i=2,\dots,n$，对 $t=0,1$，若发现 $a_{i-1}\operatorname{xor}a_i\lt k_t$，则对 $c=0,\dots,i-2$ 令 $dp_{c,t}\gets 0$。显然每次置零操作只需从上一次置零操作的末尾开始，因此这里就做到了 $O(n)$。

$$
dp_{i,i-1,t}=dp_{i-1,0,1-t}+\sum_{c=1}^{i-2}dp_{i-1,c,1-t}[a_i\operatorname{xor}a_c\ge k_t]
$$

这个转移在滚动数组后变成了求所有 $dp_{c,t}$ 中满足 $a_i\operatorname{xor}a_c\ge k_t$ 的 $c$ 的 $dp_{c,t}$ 之和。这可以用一个 01-trie 维护，单次询问是 $O(\log V)$ 的，$V$ 为值域。

于是整个 DP 的复杂度降为了 $O(n\log V)$。

## Code

代码的实现可能与上述分析略有差异。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define N 200009
#define M 60
#define ll long long
#define mod 1000000007
int n;ll k[2],a[N];
ll dp[N][2],ans;
struct trie{
	int s[N*M+9][2],cnt;ll a[N*M+9];
	void insert(ll f,ll x){
		static int p;static ll k,d;
		p=0;
		for(int i=M-1;i>=0;--i){
			k=(f>>i)&1;
			if(!s[p][k])s[p][k]=++cnt;
			p=s[p][k];
		}
		d=x-a[p];
		p=0;
		for(int i=M-1;i>=0;--i){
			p=s[p][(f>>i)&1];
			a[p]+=d;
		}
	}
	ll qr(ll y,ll f){
		static int p,t;static ll k,ans;
		ans=0;p=0;
		for(int i=M-1;i>=0;--i){
			k=(f>>i)&1;
			if(k==0){
				t=s[p][((y>>i)&1)^1];
				if(t)ans+=a[t],ans%=mod;
				p=s[p][(y>>i)&1];
			}
			else p=s[p][((y>>i)&1)^1];
			if(p==0)break;
		}
		ans+=a[p],ans%=mod;
		return ans;
	}
}tr[2];
int main(){
    //Happy birthday to Nahida!
	scanf("%d%lld%lld",&n,&k[0],&k[1]);
	if(n==1)return puts("0"),0;
	for(int i=1;i<=n;++i)scanf("%lld",&a[i]);
	sort(a+1,a+n+1);
	dp[1][0]=dp[1][1]=1;
	static int l[2];l[0]=l[1]=1;
	for(int i=2;i<=n;++i){
		for(int j=0;j<=1;++j)dp[i][j]=(tr[j^1].qr(a[i],k[j])+dp[1][j^1])%mod;
		for(int j=0;j<=1;++j)if((a[i]^a[i-1])<k[j])
			while(l[j]<i){
				dp[l[j]][j]=0;
				if(l[j]>1)tr[j].insert(a[l[j]-1],0);
				++l[j];
			}
		for(int j=0;j<=1;++j)tr[j].insert(a[i-1],dp[i][j]);
	}
	for(int i=2;i<=n;++i)ans=(ans+dp[i][0]+dp[i][1])%mod;
	printf("%lld\n",(ans+mod)%mod);
	return 0;
}
```
