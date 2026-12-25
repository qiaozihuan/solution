[Problem Link](https://www.luogu.com.cn/problem/P10303)

**题目大意**

> 给定 $n$ 个函数和初值 $x_0$，每个函数 $F_i(x)$ 形如 $a_i|x|+b_ix+c_i$，求一个排列 $p_1\sim p_n$ 使得 $F_{p_1}(F_{p_2}(\cdots F_{p_n}(x_0)))$ 最大。
>
> 数据范围：$n,|x_0|,|a_i|,|b_i|,|c_i|\le 15$。

**思路分析**

暴力 dp $f_{s,v}$ 表示使用 $s$ 中函数后能否得到 $v$，但 $v$ 值域过大，需要优化状态。

先考虑 $c_i=0$ 的情况，那么 $F_i(x)$ 只会根据 $x$ 的符号不同形成两种情况，并且两个同号的人操作后依然同号。

那么我们显然只关心绝对值最大和最小的正数和负数，此时只要对每个 $f_s$ 记录这四种状态即可。

回到 $c_i\ne 0$ 的情况，$F_i(x)$ 可能会把一些绝对值较小的元素通过 $c_i$ 变号，不难发现这样的变号若发生，$x$ 初值一定 $\le nV$，其中 $V$ 是值域，那么对每个 $f_s$ 特殊记录 $[-nV,nV]$ 范围内的数能否得到即可。

时间复杂度 $\mathcal O(2^nn^2V)$。

**代码呈现**

```cpp
#include<bits/stdc++.h>
#define LL __int128
using namespace std;
const int V=250;
const LL inf=1e36;
struct info {
	LL xl,xr,yl,yr;
	bitset <505> q;
	info() { xl=0,xr=-inf,yl=inf,yr=0; }
	void ins(LL x) {
		if(-V<=x&&x<=V) q.set(x+V);
		if(x<0) xl=min(xl,x),xr=max(xr,x);
		else yl=min(yl,x),yr=max(yr,x);
	}
	void gen(vector <LL> &v) {
		if(xl<=xr) v.push_back(xl),v.push_back(xr);
		if(yl<=yr) v.push_back(yl),v.push_back(yr);
		for(int i=-V;i<=V;++i) if(q[i+V]) v.push_back(i);
	}
}	f[1<<15];
int n,o,a[15],b[15],c[15];
LL val(LL x,int i) {
	return (x<0?b[i]-a[i]:b[i]+a[i])*x+c[i];
}
int ow=0;
char obuf[105];
void write(LL x) {
	if(x<0) putchar('-'),x=-x;
	if(x>9) write(x/10);
	putchar(x%10+'0');
}
signed main() {
	scanf("%d%d",&n,&o),f[0].ins(o);
	for(int i=0;i<n;++i) scanf("%d%d%d",&a[i],&b[i],&c[i]);
	for(int s=0;s<(1<<n);++s) {
		vector <LL> z; f[s].gen(z);
		for(LL x:z) for(int i=0;i<n;++i) if(!(s>>i&1)) {
			f[s|1<<i].ins(val(x,i));
		}
		if(s==(1<<n)-1) write(*max_element(z.begin(),z.end()));
	}
	puts("");
	return 0;
}
```
