[Problem Link](https://www.luogu.com.cn/problem/P10813)

**题目大意**

> 给定 $m$ 个操作 $(p_i,q_i)$，如果序列 $a$ 满足 $a_{p_i}>a_{q_i}$ 就交换两个元素，求有多少长度为 $n$，值域为 $[1,V]$ 的 $a$ 顺次进行 $m$ 个操作后单调不降。
>
> 数据范围：$n\le 18,m\le 200,V\le 10^{9}$。

**思路分析**

考虑 01 分界，即选定一个 $x$，定义 $S=\{i\mid a_i\ge x\}$，那么对于每个 $S$，我们倒序维护进行操作 $[x,m]$ 后能升序排列的所有 $S$，这部分复杂度 $\mathcal O(m2^n)$。

然后考虑一个 $a_i$，一组 $a_i$ 从随着 $x$ 逐渐增加，可以看成一条从 $\varnothing$ 变化到全集的路径，每次当前集合增加如若干 $=x$ 的元素，我们只要对这样的路径计数。

注意到我们只关心 $a_i$ 中本质不同的颜色数，那么考虑每次加入一种最大的颜色，就会把当前的 $S$ 转移到 $S$ 的一个合法超集上，可以 FWT 解决。

全集的方案数即为合法序列数，乘一个选颜色的组合数即可。

时间复杂度 $\mathcal O((m+n^2)2^n)$。

**代码呈现**

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int MOD=1e9+7;
ll ksm(ll a,ll b=MOD-2) { ll s=1; for(;b;a=a*a%MOD,b>>=1) if(b&1) s=s*a%MOD; return s; }
bool ok[1<<18],tk[1<<18];
int f[1<<18],g[1<<18];
void add(int &x,int y) { x=(x+y>=MOD)?x+y-MOD:x+y; }
void sub(int &x,int y) { x=(x>=y)?x-y:x+MOD-y; }
ll C(int x,int y) {
	ll s=1;
	for(int i=1;i<=y;++i) s=s*ksm(i)%MOD*(x-i+1)%MOD;
	return s;
}
signed main() {
	int n,V,m;
	scanf("%d%d%d",&n,&V,&m);
	vector <array<int,2>> opr(m);
	for(auto&z:opr) scanf("%d%d",&z[0],&z[1]);
	reverse(opr.begin(),opr.end());
	ok[0]=true;
	for(int i=1;i<=n;++i) ok[((1<<i)-1)<<(n-i)]=true;
	for(auto z:opr) {
		int u=z[0]-1,v=z[1]-1;
		if(u==v) continue;
		memset(tk,0,sizeof(tk));
		for(int s=0;s<(1<<n);++s) {
			int x=s>>u&1,y=s>>v&1;
			tk[s]=x>y?ok[s^(1<<u)^(1<<v)]:ok[s];
		}
		memcpy(ok,tk,sizeof(ok));
	}
	f[0]=1;
	ll ans=0;
	for(int c=1;c<=n&&c<=V;++c) {
		memcpy(g,f,sizeof(g));
		for(int i=0;i<n;++i) for(int s=0;s<(1<<n);++s) if(s>>i&1) add(f[s],f[s^(1<<i)]);
		for(int s=0;s<(1<<n);++s) {
			if(!ok[s]) f[s]=0;
			else sub(f[s],g[s]);
		}
		ans=(ans+C(V,c)*f[(1<<n)-1])%MOD;
	}
	printf("%lld\n",ans);
	return 0;
}
```
