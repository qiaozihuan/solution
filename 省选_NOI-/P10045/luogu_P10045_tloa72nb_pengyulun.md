### 题意

给定一个长度为 $n$ 的序列 $a_1,a_2,\cdots,a_n$，保证 $a_i$ 为**奇数**。有两种操作：

1. 给定 $l,r,x$，将 $a_l,a_{l+1},\cdots,a_r$ 加上**偶数** $x$；
2. 给定 $l,r$，求 $a_l,a_{l+1},\cdots,a_r$ 的乘积，答案对 $2^{20}$ 取模。

可以发现，由于 $a_i$ 始终是奇数，而偶数加奇数还是奇数，所以序列中所有数始终保持为奇数。模数 $M = 2^{20}$ 是一个 $2$ 的幂次，这为问题的转化提供了可能。

设每个奇数 $a_i$ 可以表示为 $a_i = 1 + b_i$ ，因为 $a_i$ 始终为奇数，所以 $b_i$ 始终为偶数。 

区间 $[l,r]$ 的乘积为：
$$
\prod_{i=l}^r a_i = \prod_{i=l}^r (1 + b_i)
$$

将乘积展开，得到：
$$
\prod_{i=l}^r (1 + b_i) = \sum_{k=0}^{r-l+1} S_k
$$

其中 $S_k$ 是从 $b_l, b_{l+1}, \cdots, b_r$ 中选取 $k$ 个数的所有可能乘积之和：
$$
S_k = \sum_{1 \leq i_1 < i_2 < \cdots < i_k \leq r-l+1} b_{i_1} b_{i_2} \cdots b_{i_k}
$$

由于答案要对 $2^{20}$ 取模，当 $k \geq 20$ 时，$S_k$ 肯定是 $2^{20}$ 的倍数（每一个 $b_i$ 都至少带了一个 $2$ 因子），所以只需维护 $k=0$ 到 $k=19$ 的 $S_k$ 值即可。

#### pushup
设左儿子节点有 $dp_{left}[0..19]$，右儿子节点有 $dp_{right}[0..19]$，父节点需要计算新的 $dp[0..19]$。

父节点的 $dp[k]$ 表示从整个区间选 $k$ 个 $b$ 的乘积之和。这可以分解为：从左儿子选 $j$ 个，从右儿子选 $k-j$ 个，将它们的乘积相乘，并对所有可能的 $j$ 求和：
$$
dp[k] = \sum_{j=0}^{k} dp_{left}[j] \cdot dp_{right}[k-j] \pmod{2^{20}}
$$

#### pushdown
当给一个节点对应的区间加上 $x$ 时，需要更新 $dp[k]$ 的值。

设当前区间长度为 $L$。所有 $b_i$ 加上 $x$ 后，定义$S'_k$ 为更新完的 $S_k$ 。

根据定义，
$$
S'_k = \sum_{1 \leq i_1 < i_2 < \cdots < i_k \leq r-l+1} (b_{i_1}+x) \cdot (b_{i_2}+x) \cdots (b_{i_k}+x)
$$
可将其展开为：
$$
S'_k = S_k + C(L-k+1,1) \cdot S_{k-1} \cdot x  + C(L-k+2,2) \cdot S_{k-2} \cdot x^2 + ...+ C(L,k) \cdot S_{0} \cdot x^k
$$
即为：
$$
S'_k = \sum_{j=0}^k S_j \cdot C(L-j, k-j) \cdot x^{k-j}
$$

因此更新公式为：
$$
dp[k] = \sum_{j=0}^{k} dp[j] \cdot C(L-j, k-j) \cdot x^{k-j} +dp[k]\pmod{2^{20}}
$$

这样做的时间复杂度为 $O(n\cdot a^2 + q \cdot \log n \cdot a^2)$ ，其中 $a = 20$。

给出本蒟蒻的代码：
```cpp
#include <bits/stdc++.h>
using namespace std;
#define uint unsigned int
const int N=2e5+8;
const uint mod=(1<<20)-1;
struct Tree{int l,r,p,q;uint ans,lz,dp[20];} a[N<<1];
uint n,q,cnt=0,l,r,x;
uint c[N][25],pw[1<<20][20];//c[][]为组合数，pw[m][g]表示m^g 
inline void down(int u,uint k){//懒标记下传 
	int L=a[u].r-a[u].l+1;
	a[u].ans=0;
   	for (int i=min(19,L);i>=0;--i){
   		uint tmp=0;
   		for (int j=0;j<=i;++j)
		   	tmp+=a[u].dp[j]*c[L-j][i-j]*pw[k][i-j];
		a[u].dp[i]=tmp&mod;
		a[u].ans+=a[u].dp[i];
	}a[u].ans&=mod;
	a[u].lz+=k;a[u].lz&=mod;
}
int build(int l,int r){//建树 
    if (l==r) return l;
    int mid=(l+r)>>1,p=build(l,mid),q=build(mid+1,r);
    a[++cnt]={l,r,p,q};
    for (int i=0;i<20;++i){
    	a[cnt].dp[i]=0;
    	for (int j=0;j<=i;++j) a[cnt].dp[i]+=a[p].dp[j]*a[q].dp[i-j];
    	a[cnt].dp[i]&=mod;
    	a[cnt].ans+=a[cnt].dp[i];
	}
	a[cnt].ans&=mod;
    return cnt;
}
void add(int u){//区间修改 
    if (l>a[u].r||r<a[u].l) return;
    if (l<=a[u].l&&r>=a[u].r) down(u,x&mod);
    else{
        if (a[u].lz) down(a[u].p,a[u].lz),down(a[u].q,a[u].lz),a[u].lz=0;
        add(a[u].p),add(a[u].q);
        a[u].ans=0;
        for (int i=0;i<20;++i){
	    	a[u].dp[i]=0;
	    	for (int j=0;j<=i;++j) a[u].dp[i]+=a[a[u].p].dp[j]*a[a[u].q].dp[i-j];
	    	a[u].dp[i]&=mod;
			a[u].ans+=a[u].dp[i];
		}
		a[u].ans&=mod;
    }
}
uint qry(int u){//区间查询 
    if (l>a[u].r||r<a[u].l) return 1;
    if (l<=a[u].l&&r>=a[u].r) return a[u].ans;
    if (a[u].lz) down(a[u].p,a[u].lz),down(a[u].q,a[u].lz),a[u].lz=0;
    return qry(a[u].p)*qry(a[u].q);
}
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    cin >>n>>q;
    c[0][0]=1;
    for (int i=1;i<=n;++i){
    	c[i][0]=1;
    	for (int j=1;j<=min(i,20);++j) c[i][j]=c[i-1][j]+c[i-1][j-1],c[i][j]&=mod;
	}
	for (uint i=0;i<=mod;++i){
		pw[i][0]=1;
		for (int j=1;j<20;++j) pw[i][j]=pw[i][j-1]*i,pw[i][j]&=mod;
	}
	for (int i=1;i<=n;++i){
		cin >>a[++cnt].ans;
		a[i].dp[0]=1;
		a[i].dp[1]=a[i].ans-1;
		a[i].l=a[i].r=i;
	}
	int root=build(1,n);
	while (q--){
		int op;
		cin >>op>>l>>r;
		if (op==1) cin >>x,add(root);
		else cout <<(qry(root)&mod)<<'\n';
	}
    return 0;
}
```

- 如何卡常？

1.将`int`改为`unsigned int`的同时，将`%(1<<20)`改为`&((1<<20)-1)`。

2.使用快读

~~3.使用RP换取测评机的速度~~

题解如此之长，难免有错漏，欢迎大家指出。
