记位置 $i$ 的类型为 $op_i$。

这题的计数主要分为 3 个维度：
1. 血量的赋值方案
2. 每个人类型的赋值
3. 前两个条件确定后最终存活的人的 $p_i$ 的乘积

#### 最终存活的人的性质

显然不可能出现 $i,j$，其中 $i<j,op_i=1,op_j=0$，且两人都存活。

因为在 $i$ 向右移动过程中，$i$ 一定会和一些 $k\ (k>i,op_k=0)$ 相遇。

- 要么 $i$ 被某一个 $k$ 打爆；
- 要么 $i$ 打爆了所有 $k$，那么 $j$ 也在其中。

所以**最终的情况一定是** $\bm{0\ 0\cdots0\ 1\ 1\cdots1}$（可能没有 $0$ 或 $1$ 存活）。

同时，对于存活的 $op_i=0$：
- 使它血量减少的 $op_k=1$ 一定在**上一个**存活的 $op_j=0$ 位置之**后**。
- 于是**在这之间（包含 $i$）的 $op=0$ 的血量和 $>$ $op=1$ 的血量和**。

同理，对于存活的 $op_i=1$：
- 使它血量减少的 $op_k=0$ 一定在**下一个**存活的 $op_j=1$ 位置之**前**。
- 于是**在这之间（包含 $i$）的 $op=1$ 的血量和 $>$ $op=0$ 的血量和**。

#### 拆分问题

我们把所有人拆成两半：第一个存活的 $op_i=1$ 之前的人；他和之后的人。

> 注：第一部分不是最后一个存活的 $op_i=0$ 的人和他前面的人，因为这中间可能有若干 $op=0$ 和 $op=1$ 的**抵消**。

对于第一部分，记结果为 $g_{i,j}$，意为 $i+1$ 为第一个存活的 $op=1$，且 $1\sim i$ 的人的初始血量之和为 $j$。

对于第二部分，记结果为 $h_{i,j}$，意为 $i$ 为第一个存活的 $op=1$，且 $i\sim n$ 的人的初始血量之和为 $j$。

那么**答案为** $\bm{g_{n,m}+h_{1,m}+\sum_{i=1}^{n-1}+\sum_{j=1}^{m-1}g_{i,j}h_{i+1,m-j}}$。

#### 求解 $g_{i,j}$

设 $f_{i,j,k}$ 为前 $i$ 个人血量为 $j$，在上一个存活的 $op=0$ 后，$op=1$ 血量之和减去 $op=0$ 血量之和。

> 注：这里 $k\ge0$，因为若 $k<0$ 则说明前面的 $1$ 都死亡了，于是 $i$ 存活，此时 $k=0$。

转移：
- 放 $op=1$：$\qquad\qquad\ f_{i,j,k+b_i}\gets f_{i-1,j-b_i,k}$
- 放 $op=0$，且存活：$\ \ \ f_{i,j,0}\gets f_{i-1,j-b_i,k}\times p_i\ (k<b_i)$
- 放 $op=0$，且未存活：$f_{i,j,k-b_i}\gets f_{i-1,j-b_i,k}\quad(k\ge b_i)$

更新 $g$：显然这个位置放的是 $op=0$，否则他可以归入第二部分。
$$g_{i,j}\gets f_{i-1,j-b_i,k}\times p_i\ (k<b_i)\\
\blue{g_{i,j}\gets f_{i-1,j-b_i,k}\qquad\ (k=b_i)}$$

对于血量不确定的情况，可以用前缀和优化。

复杂度 $O(nm^2)$。

#### 求解 $h_{i,j}$

从后往前 dp，和求 $g_{i,j}$ 类似，但是前面式子里那行蓝色的要去掉，因为要求 $i$ 必须是存活的。

### 代码

70pts：（用了前缀和优化代码就很长）
```cpp
#include <bits/stdc++.h>
#define ll long long
#define F(i,l,r) for(ll i=l;i<=r;i++)
using namespace std;const ll _=998244353;
ll n,m,a[505],p[505],f[2][505][505],g[505][505],h[505][505];
int main(){cin>>n>>m;
	F(i,1,n)cin>>a[i];F(i,1,n)cin>>p[i];
	f[0][0][0]=1;
	F(i,1,n){
		memset(f[i&1],0,sizeof f[i&1]);
		F(t,(a[i]?a[i]:1),(a[i]?a[i]:m-n+1))F(j,t,m)F(k,0,j){
			ll o=f[(i-1)&1][j-t][k];
			(f[i&1][j][max(k-t,0ll)]+=o*(k<t?p[i]:1))%=_;//放 0
			if(k<=t)(g[i][j]+=o*(k<t?p[i]:1))%=_;//放 0,且最后存在或和1抵消 
			(f[i&1][j][k+t]+=o)%=_;//放 1
		}
	}memset(f,0,sizeof f),f[n+1&1][0][0]=1;
	for(ll i=n;i;i--){
		memset(f[i&1],0,sizeof f[i&1]);
		F(t,(a[i]?a[i]:1),(a[i]?a[i]:m-n+1))F(j,t,m)F(k,0,j){
			ll o=f[(i+1)&1][j-t][k];
			(f[i&1][j][max(k-t,0ll)]+=o*(k<t?p[i]:1))%=_;//放 1
			if(k<t)(h[i][j]+=o*p[i])%=_;//放 1,且最后存在 
			(f[i&1][j][k+t]+=o)%=_;//放 0
		}
	}
	ll ans=(g[n][m]+h[1][m])%_;
	F(i,1,n-1)F(j,1,m-1)ans=(ans+g[i][j]*h[i+1][m-j])%_;
	cout<<ans;return 0;
}
```

:::success[100pts]
```cpp
#include <bits/stdc++.h>
#define ll long long
#define F(i,l,r) for(ll i=l;i<=r;i++)
using namespace std;const ll _=998244353;
ll n,m,a[505],p[505],f[2][505][505],s[505][505],g[505][505],h[505][505];
int main(){cin>>n>>m;
	F(i,1,n)cin>>a[i];F(i,1,n)cin>>p[i];
	f[0][0][0]=1;
	F(i,1,n){
		memset(f[i&1],0,sizeof f[i&1]);
		if(a[i]){ll t=a[i];
			F(j,t,m)F(k,0,j){
				ll o=f[(i-1)&1][j-t][k];
				(f[i&1][j][max(k-t,0ll)]+=o*(k<t?p[i]:1))%=_;//放 0
				if(k<=t)(g[i][j]+=o*(k<t?p[i]:1))%=_;//放 0,且最后存在或和1抵消 
				(f[i&1][j][k+t]+=o)%=_;//放 1
			}
		}else{
			memset(s,0,sizeof s);
			F(k,0,m)s[0][k]=f[(i-1)&1][0][k];
			F(j,1,m)F(k,0,m)s[j][k]=(s[j-1][k+1]+f[(i-1)&1][j][k])%_;
			
			F(j,1,m)F(k,0,j)(f[i&1][j][k]+=s[j-1][k+1])%=_;
			
			memset(s,0,sizeof s);
			F(k,0,m)s[0][k]=f[(i-1)&1][0][k];
			F(j,1,m)F(k,0,m)s[j][k]=(s[j-1][k]+f[(i-1)&1][j][k])%_;
			
			F(j,1,m)F(k,0,j-1)//k<t<=j
				(g[i][j]+=s[j-k-1][k]*p[i])%=_,
				(f[i&1][j][0]+=s[j-k-1][k]*p[i])%=_;
			
			F(t,1,m)F(j,t,m)(g[i][j]+=f[(i-1)&1][j-t][t])%=_;//k==t
			
			memset(s,0,sizeof s);
			F(k,0,m)s[0][k]=f[(i-1)&1][0][k],s[k][0]=f[(i-1)&1][k][0];
			F(j,1,m)F(k,1,m)s[j][k]=(s[j-1][k-1]+f[(i-1)&1][j][k])%_;
			
			F(j,1,m)F(k,0,j)(f[i&1][j][k]+=s[j-1][k-1])%=_;
		}
	}
	memset(f,0,sizeof f),f[n+1&1][0][0]=1;
	for(ll i=n;i;i--){
		memset(f[i&1],0,sizeof f[i&1]);
		if(a[i]){ll t=a[i];
			F(j,t,m)F(k,0,j){
				ll o=f[(i+1)&1][j-t][k];
				(f[i&1][j][max(k-t,0ll)]+=o*(k<t?p[i]:1))%=_;//放 1
				if(k<t)(h[i][j]+=o*p[i])%=_;//放 1,且最后存在 
				(f[i&1][j][k+t]+=o)%=_;//放 0
			}
		}else{
			memset(s,0,sizeof s);
			F(k,0,m)s[0][k]=f[(i-1)&1][0][k];
			F(j,1,m)F(k,0,m)s[j][k]=(s[j-1][k+1]+f[(i-1)&1][j][k])%_;
			
			F(j,1,m)F(k,0,j)(f[i&1][j][k]+=s[j-1][k+1])%=_;
			
			memset(s,0,sizeof s);
			F(k,0,m)s[0][k]=f[(i-1)&1][0][k];
			F(j,1,m)F(k,0,m)s[j][k]=(s[j-1][k]+f[(i-1)&1][j][k])%_;
			
			F(j,1,m)F(k,0,j-1)//k<t<=j
				(h[i][j]+=s[j-k-1][k]*p[i])%=_,
				(f[i&1][j][0]+=s[j-k-1][k]*p[i])%=_;
			
//			F(t,1,m)F(j,t,m)(g[i][j]+=f[(i-1)&1][j-t][t])%=_;//k==t
			
			memset(s,0,sizeof s);
			F(k,0,m)s[0][k]=f[(i-1)&1][0][k],s[k][0]=f[(i-1)&1][k][0];
			F(j,1,m)F(k,1,m)s[j][k]=(s[j-1][k-1]+f[(i-1)&1][j][k])%_;
			
			F(j,1,m)F(k,0,j)(f[i&1][j][k]+=s[j-1][k-1])%=_;
		}
	}
	ll ans=(g[n][m]+h[1][m])%_;
	F(i,1,n-1)F(j,1,m-1)ans=(ans+g[i][j]*h[i+1][m-j])%_;
	cout<<ans;return 0;
}
```
:::
