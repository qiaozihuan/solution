做起来非常舒服的题目。

### 思路

首先我们先把这样的路径双射成一个序列 $x_0,x_1,\cdots,x_{n-1}$，满足 $x_i\in\{0,1,\cdots,m\}$ 且**单调不降**。其意义是：$x_i$ 是路径上的点坐标第一维是 $i$ 时最大的第二维。

然后路径的得分就是 $\sum\limits_{i=0}^{n-1}(-1)^i[2\nmid x_i]$，方括号是艾弗森括号。

然后推一下式子。首先把艾弗森括号拆成 $-1$ 的次幂，于是得分是：$k=-\dfrac 1 2\sum\limits_{i=0}^{n-1}(-1)^i((-1)^{x_i}-1)$。

整理得到 $\sum\limits_{i=0}^{n-1}(-1)^{i+x_i}=\sum\limits_{i=0}^{n-1}(-1)^i-2k$。

设 $k'=\sum\limits_{i=0}^{n-1}(-1)^i-2k,y_i=i+x_i$，那么序列 $x_i$ 就可以再次双射成序列 $y_i$，满足 $y_i\in\{0,1,\cdots,m+n-1\}$ 且**严格递增**，$\sum\limits_{i=0}^{n-1}(-1)^{y_i}=k'$。

设 $y_i$ 中有 $p$ 个奇数，$q$ 个偶数，根据序列长度和得分可以列出方程 $p+q=n,q-p=k'$，于是 $p,q$ 至多只有一组。若不存在合法的 $p,q$ 输出 $0$。

否则考虑 $y_i$ 的奇数子列和偶数子列。如果确定两个子列，这两个子列归并可以得到 $y_i$；已知 $y_i$，把奇数和偶数分别挑出来可以得到这两个子列。于是这也是个双射。

两个子列分别严格递增且长度已知。所以答案为 $\dbinom{O}{p}\dbinom{E}{q}$，其中 $O=\lfloor\dfrac{m+n}{2}\rfloor,E=m+n-\lfloor\dfrac{m+n}{2}\rfloor$ 表示 $y_i$ 的值域中奇数和偶数个数。

### 代码

```cpp
#include<bits/stdc++.h>
#define File(a) freopen(#a".in","r",stdin);freopen(#a".out","w",stdout)
#define ll long long
#define F(i,a,b) for(int i(a),i##i##end(b);i<=i##i##end;++i)
#define R(i,a,b) for(int i(a),i##i##end(b);i>=i##i##end;--i)
using namespace std;
const int MAXN=2e5+1,MOD=998244353;
ll qpow(ll b,int e){ll res=1;while(e){if(e&1)res=res*b%MOD;b=b*b%MOD;e>>=1;}return res;}
ll fact[MAXN],inv[MAXN]; 
ll C(int x,int y){return x>=y&&y>=0?fact[x]*inv[y]%MOD*inv[x-y]%MOD:0;}
signed main(){
	ios::sync_with_stdio(0);cin.tie(0),cout.tie(0);
	fact[0]=1;
	F(i,1,MAXN-1) fact[i]=fact[i-1]*i%MOD;
	inv[MAXN-1]=qpow(fact[MAXN-1],MOD-2);
	R(i,MAXN-1,1) inv[i-1]=inv[i]*i%MOD;
	int T,n,m,k,p,q;
	for(cin>>T;T;--T){
		cin>>n>>m>>k;
		if(n&1) k=1-2*k;
		else k=-2*k;
		p=(n-k)/2;q=(n+k)/2;
		if(p+q!=n||q-p!=k||p<0||q<0) cout<<"0\n";
		else cout<<C((m+n)/2,p)*C(m+n-(m+n)/2,q)%MOD<<"\n";
	}
	return 0;
}
```
