从最简单的 DP 想起，设 $f_{i}$ 表示从前往后匹配到第 $i$ 位时的本质不同子序列数。先不管边界情况，记 $lst_i$ 表示上一个和 $i$ 颜色相同的方块在哪，转移时对于每个 $i$:
- 可以不选第 $i$ 个块，则 $f_i \gets f_i+f_{i-1}$。
- 也可以选第 $i$ 个块，但是如果 $lst_i$ 至 $i-1$ 位置中一个块也没有选，就可能重复计算以第 $i$ 个块的颜色结尾的方案数，为防止算重，$f_i \gets f_i+f_{i-1}-f_{lst_i-1}$。
  
由于颜色形成长度为 $m$ 的循环，所以 $lst_i=i-m$，总结一下两种转移，得 $f_i=2f_{i-1}-f_{i-m-1}$。此时时间复杂度是 $O(nq)$ 的，可以拿 $60$ 分，考虑进一步优化。

- 优化思路一：考虑一个 $f_j$ 会被转移到哪里？它会使 $f_{j+m+1}$ 减去 $f_j$，会使 $f_{j+1}$ 增加 $2f_j$。把某种从 $f_0$ 连续转移到 $f_i$ 的方式称作一条转移“路径”，比如一条可能的“路径”是从 $f_0$ 转移到 $f_1$，贡献系数为 $2$，再从 $f_1$ 转移到 $f_{m+2}$，贡献系数为 $-1$。我们只要求出所有路径对 $f_n$ 的贡献总和即可。枚举转移路径中有多少步是从 $f_j$ 贡献到 $f_{j+m+1}$ 的，设这个步数为 $i$，则剩下 $n-(m+1)\times i$ 步是从 $f_j$ 贡献到 $f_{j+1}$ 的，得：
  $$f_n=\sum_{i=0}^{\lfloor \frac{n}{m+1} \rfloor} 2^{n-(m+1) \times i} \times (-1)^i \times \binom{n-(m+1) \times i+i}{i}$$
  于是可以 $O(n \log n)$ 预处理出每个 $m$ 的答案，询问时直接输出。
  
- 优化思路二：观察不出“路径”这种东西怎么办？直接用生成函数做。令 $F(x)=\sum_{i=0}^{+\infty}f_ix^i$，则根据 $f$ 的转移得：
$$F(x)=2xF(x)-x^{m+1}F(x)+1$$
移项得：
$$\begin{aligned}
F(x)-2xF(x)+x^{m+1}F(x) &=1\\
F(x) &=\frac{1}{1-2x+x^{m+1}}
\end{aligned}$$
提取系数得：
$$\begin{aligned}
f_n &= [x^n]F(x)\\
    &= [x^n] \sum_{i=0}^{+\infty} \binom{-1}{i} (x^{m+1}-2x)^i\\
    &= [x^n] \sum_{i=0}^{+\infty} (-1)^i \sum_{j=0}^{i} \binom{i}{j} x^{(m+1)j} (-2x)^{i-j}\\
    &= [x^n] \sum_{i=0}^{+\infty} (-1)^i \sum_{j=0}^{i} \binom{i}{j} x^{mj+i}(-2)^{i-j}
\end{aligned}$$

此时已经可以枚举 $j$ 来计算 $x^n$ 的系数了，因为 $mj+i=n$，所以 $i=n-mj$，则：
$$f_n=\sum_{j=0}^{\lfloor \frac{n}{m+1} \rfloor} (-1)^j 2^{n-mj-j} \binom{n-mj}{j}$$

也是可以 $O(n \log n)$ 预处理出每个 $m$ 的答案。
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=1e6+10,mod=1e9+7;
int n,q,M;
int ans[N],a[N],pw2[N],inv[N],fac[N];
int C(int x,int y){
    if(x<y) return 0;
	return fac[x]*inv[y]%mod*inv[x-y]%mod;
}
signed main(){
	cin>>n>>q;
	pw2[0]=inv[0]=fac[0]=1;
	for(int i=1;i<=n;i++)
	  pw2[i]=pw2[i-1]*2%mod,fac[i]=fac[i-1]*i%mod;
	a[1]=1,inv[1]=1;
	for(int i=2;i<=n;i++) a[i]=(mod-mod/i)*a[mod%i]%mod,inv[i]=inv[i-1]*a[i]%mod;
	for(int m=1;m<=n;m++){
		for(int i=0;i<=n/(m+1);i++){
			int tmp=pw2[n-(m+1)*i]*C(n-(m+1)*i+i,i)%mod;
			if(i%2==0) ans[m]=(ans[m]+tmp)%mod;
			else ans[m]=(ans[m]-tmp+mod)%mod;
		}
	}
	while(q--){
		scanf("%lld",&M);
		printf("%lld\n",ans[M]);
	}
	return 0;
}
```
