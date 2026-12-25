P2490

不妨 $k\gets \frac{k}{2}$，设白黑棋子间可以缩小的间隔分别为 $a_1,\dots a_k$，那么操作就是每次选择 $x\in[1,d]$ 个 $a$ 使其严格变小，不能操作的人失败。我没有力气和手段自己发明创造出来这个 $d-nim$ 问题的解法所以我选择介绍一下结论和证明。

用 $(x)_y$ 表示 $x$ 二进制下第 $y$ 位的值，我们声称 $\forall x,\sum_{i=1}^k(a_i)_x\mod{d+1}=0$ 的局面必败，反之，$\exists x,\sum_{i=1}^k(a_i)_x\mod{d+1}\neq 0$ 的局面必胜。注意到这是一个 DAG 上的游戏，那么能到达必败态的是必胜态，不能到达必败态的是必败态，我们可以证明这个。

+ 必胜态能到达必败态：注意到一个 $a$ 如果在一个二进制位 $1\to 0$，那么后面的位随便变化 $a$ 都是变小的。动态维护变化了的数的集合，按照二进制位从高到低考虑，在集合里面暂时随便额外加入当前位为 $1$ 的数直到没有这种数或者集合大小为 $d$，如果最后集合大小没有达到 $d$，当前位为 $1$ 的肯定都加进去了，那么随便选一些 $1\to 0$ 一定是够的，下面考虑集合大小是 $d$ 的情况，当前集合当前位为 $1$ 的使用 $1\to 0$ 肯定没有问题，当前集合当前位为 $0$ 的一定是以前在某一位下降过的所以使用 $0\to 1$ 肯定没有问题，设有 $d-x/x$ 个当前位为 $1/0$ 的，可以造成的影响区间显然是 $[-x,d-x]$，这个显然可以帮助这一位的和在 $\mod{d+1}$ 意义下碰到为 $0$ 的，最后再删除集合中从来没有下降过的数即可

+ 必败态不能到达必败态：$a_i$ 一位上的扰动一定在 $(-d,d)$ 之间，不能够到两边的 $0$，更不能全都是中间的 $0$

显然必败态数量更好考虑，不妨用总方案数 $\binom{n}{2k}$ 减去必败的方案数。然后就是要考虑怎么 dp 了，不妨按照二进制位来考虑，设 $f_{i,j}$ 表示考虑了二进制下 $(\infty,i]$ 位 $\sum a=j$ 的方案数，初始化显然是 $f_{\infty,0}=1$。转移的话考虑当前位使用了 $p$ 个 $1$，要求 $d+1|p,0\leq p\leq k$，转移有 $f_{i+1,j-2^i\times p}\times\binom{k}{p}\to f_{i,j}$，最后的答案显然是 $\sum_{i=1}^n f_{0,i}\times \binom{n-i-k}{k}$，组合数是插板来的。 

```cpp
#include<bits/stdc++.h>
#define int long long
#define up(i,l,r) for(int i=l; i<=r; ++i)
#define dn(i,r,l) for(int i=r; i>=l; --i)

using namespace std;

const int N=10005, M=15, P=1e9+7;

int n, k, d, f[M][N], Ans, mul[N], inv[N]; 

int C(int n,int m) {
	if(m<0||n<m) return 0;
	return mul[n]*inv[m]%P*inv[n-m]%P;
}

signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0);
	mul[0]=inv[0]=inv[1]=1;
	up(i,1,1e4) mul[i]=mul[i-1]*i%P;
	up(i,2,1e4) inv[i]=inv[P%i]*(P-P/i)%P;
	up(i,2,1e4) inv[i]=inv[i-1]*inv[i]%P;
	cin >> n >> k >> d, f[14][0]=1, Ans=C(n,k), k>>=1;
	dn(i,13,0) up(j,0,n) for(int p=0; p<=k; p+=d+1) {
		if(j-(1<<i)*p<0) continue;
		(f[i][j]+=f[i+1][j-(1<<i)*p]*C(k,p)%P)%=P;
	}
	up(i,0,n) (Ans-=f[0][i]*C(n-i-k,k)%P)%=P;
	cout << (Ans%P+P)%P << '\n';
	return 0; 
}
```
