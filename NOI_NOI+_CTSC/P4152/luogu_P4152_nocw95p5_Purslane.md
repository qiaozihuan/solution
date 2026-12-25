# Solution

希望别假了啊 /kk

考虑我们在相邻两个点之间连线。那么我们会得到一些差分向量 $\vec{a_i}$。题目要求所有的 $\vec{a_i}$ 互相平行。 

考虑每个向量把所有维的最大公约数除去，我们会得到一个所有维最大公约数为 $1$ 的向量，我们称之为**本原向量**。那么很显然，所有 $\vec{a_i}$ 对应的本原向量也都是平行的，而且必定相同。

所以考虑枚举这个本原向量 $\vec{h}$。每个差分向量本质上都是 $\lambda \vec{h}$，$\lambda \in \mathbb{N+}$。所以考虑枚举 $\sum_{i=1}^{c-1} \lambda_i=t$。那么对于每一个 $1 \le i \le n$，$\vec{h}$ 对应的这一维都有 $th_i\le m_i$，也就是我们知道了 $1 \le h_i \le \lfloor \frac{m_i}{t} \rfloor$。

因此我们对于每个 $t$ 求：

$$\sum_{\gcd(h_1,h_2,\dots,h_n)=1,1 \le h_i \le \lfloor \frac{m_i}{t} \rfloor} C_{t-1}^{c-2} \prod_{i=1}^n (m_i-th_i)$$

然后考虑写成这样

$$\sum_{1 \le h_i \le \lfloor \frac{m_i}{t} \rfloor} [\gcd(h_1,h_2,\dots,h_n)=1] C_{t-1}^{c-2} \prod_{i=1}^n (m_i-th_i)$$

用莫比乌斯反演拆开得到

$$ \sum_{t=1}^{\min\{m_i\}}C_{t-1}^{c-2} \sum_{d=1}^{\min\{\lfloor \frac{m_i}{t} \rfloor\}} \mu(d) \prod_{i=1}^n \sum_{j=1}^{\lfloor \frac{m_i}{dt}\rfloor} (m_i-tdj)$$

这个东西看着就比较邪恶。然后很显然，最后面的和式可以 $O(1)$ 用等差数列计算。因此当 $t$ 一定的时候，我们就可以 $O(n \min\{\lfloor \frac{m_i}{t} \rfloor\})$ 的算出这个式子。 如果你直接枚举 $t$ 的话，差不多可以获得一个 $O(nm \log m)$ 的做法。很显然过不了。

然后考虑枚举 $td$。于是你只需要求出 $\sum_{d|n} C_{d-1}^{c-2} \mu (\frac{n}{d})$ 即可。

很显然，可以使用质数的高维前缀和。（还不能算是前缀和吧，枚举质数然后倒着加）这样就可以在 $O(cm \log m)$ 的复杂度内全给预处理出来。

所以总体复杂度是 $O(Tnm+cm \log m)$。如今的电脑算个 $5 \times 10^8$ 都有可能过！

看看我能不能冲过去。

卡常心得：

1. `inline` 和 `const`。
2. 内存小一点的基本变量类型运算快一点。
3. 少取模。
4. 数组小的一维在前面（为啥我的犇犇里面一堆人在讨论这个事情）

```cpp
#include<bits/stdc++.h>
#define ffor(i,a,b) for(int i=(a);i<=(b);++i)
#define roff(i,a,b) for(int i=(a);i>=(b);--i)
using namespace std;
const int MAXN=1e5+10,MOD=10007;
int T,n,c,mx=100000,m[MAXN];
short C[21][MAXN],f[21][MAXN];
vector<int> pr; int flg[MAXN];
void init(int mx) {
	ffor(i,2,mx) {
		if(!flg[i]) pr.push_back(i);
		for(auto v:pr) {
			if(i*v>mx) break;
			flg[i*v]=1;
			if(i%v==0) break;	
		}
	}
	return ;
}
inline short kmod(const short a) {if(a<0) return a+MOD; if(a>=MOD) return a-MOD; return a;}
int main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	init(mx);
	C[0][0]=1;
	ffor(i,1,mx) {C[0][i]=1;ffor(j,1,18) C[j][i]=kmod(C[j-1][i-1]+C[j][i-1]);}
	ffor(c,2,20) {
		ffor(i,1,mx) f[c][i]=C[c-2][i-1];
		for(auto v:pr) roff(i,mx/v,1) f[c][i*v]=kmod(f[c][i*v]-f[c][i]);
	}
	cin>>T;
	while(T--) {
		cin>>n>>c; ffor(i,1,n) cin>>m[i];
		int ans=0,mn=*min_element(m+1,m+n+1);
		ffor(td,1,mn-1) {
			short mul=f[c][td];
			ffor(i,1,n) mul=1ll*mul*(m[i]-td+m[i]%td)*(m[i]/td)/2%MOD;
			ans=kmod(ans+mul);
		}
		cout<<ans<<'\n';
	}
	return 0;
}

```

不保证下一次提交还能过。
