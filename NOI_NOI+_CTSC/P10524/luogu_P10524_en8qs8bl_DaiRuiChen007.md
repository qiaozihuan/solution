[Problem Link](https://www.luogu.com.cn/problem/P10524)

**题目大意**

> 给定长度为 $2^n$ 的序列 $a$，求一个循环移位最大化 $\sum a_i\operatorname{AND}i,\sum a_i\operatorname{OR}i,\sum a_i\oplus i$。
>
> 数据范围：$n\le 20$。

**思路分析**

考虑暴力枚举循环移位的大小，即每次将所有元素左移一位，动态维护三个答案。

用支持全局 $+1$ 的 Trie，从高到低位维护，每次循环移位相当于交换 $\mathcal O(n)$ 对左右兄弟。

我们在深度为 $d$ 的节点维护第 $d$ 位的贡献，push up 的时候只需要数左右子树有多少个 $a_i$ 的第 $d$ 位为 $1$，这是简单的。

时间复杂度 $\mathcal O(n2^n)$。

**代码呈现**

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int MAXN=1<<21;
int n,a[MAXN],d[MAXN],tg[MAXN],f[MAXN];
ll X[MAXN],Y[MAXN],Z[MAXN];
void ins(int p,int u,int x) {
	if(p>1) f[p]+=x>>(d[p]-1)&1;
	if(d[p]==n) return ;
	int c=u>>d[p]&1;
	ins(p<<1|c,u,x);
}
void psu(int p) {
	int k=d[p],s=1<<(n-k-1),ls=p<<1|tg[p],rs=ls^1;
	X[p]=X[ls]+X[rs]+((ll)(f[ls]+s-f[rs])<<k);
	Y[p]=Y[ls]+Y[rs]+((ll)f[rs]<<k);
	Z[p]=Z[ls]+Z[rs]+((ll)(f[ls]+s)<<k);
}
void rot(int p) {
	if(d[p]==n) return ;
	rot(p<<1|tg[p]),tg[p]^=1,psu(p);
}
signed main() {
	ios::sync_with_stdio(false);
	cin>>n;
	for(int i=2;i<(2<<n);++i) d[i]=d[i>>1]+1;
	for(int i=0;i<(1<<n);++i) cin>>a[i],ins(1,i,a[i]);
	for(int i=(1<<n)-1;i;--i) psu(i);
	ll sx=X[1],sy=Y[1],sz=Z[1];
	for(int i=1;i<(1<<n);++i) rot(1),sx=max(sx,X[1]),sy=max(sy,Y[1]),sz=max(sz,Z[1]);
	cout<<sx<<" "<<sy<<" "<<sz<<"\n";
	return 0;
}
```
