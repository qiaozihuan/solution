> 有一个长度为 $n$ 的数组 $a$，初始时所有 $a_i$ 均为 $0$。
>
> 同时给定 $m$ 个数 $x_1\sim x_m$。$\forall i\in [1,m]$，你需要选择某个下标 $j_i$，并令 $a_{j_i}=x_i-a_{j_i}$。
>
> 问所有操作后，$\sum_{i=1}^na_i$ 的最大值。
>
> $1\le 10000,1\le n,m\le 3\times 10^5$。

考虑一个位置发生了什么，假设依次被操作了 $x_{p_1}\sim x_{p_k}$，初始为 $0$

发现贡献符号**从后往前**看时为 $+,-,+,-,\cdots$，于是把 $x_1\sim x_k$ 倒着处理。

考虑记录当前有多少个位置被操作了奇数次，记为 $h$，考虑处理 $x_i$。

若放到操作次数为偶数的位置，那么这个位置变为奇数次，$h\to h+1$，贡献 $+x_i$，否则 $h\to h-1$，贡献 $-x_i$。

显然任意时刻需要满足 $h\in [0,n]$，于是原问题等价于给每个 $x_i$ 赋一个符号 $k_i\in \{-1,1\}$，最大化 $\sum k_ix_i$，且所有前缀和满足 $\Big(\sum_{j=1}^i k_j\Big)\in [0,n]$。

于是有朴素 dp，设 $f_{i,j}$ 表示处理完前 $i$ 个数之后，$h=j$ 的最大贡献，初始值 $f_{0,0}=0$，转移有 $f_{i,j}\leftarrow \max(f_{i-1,j-1}+x_i,f_{i-1,j+1}-x_i)$。

时间复杂度 $\mathcal{O}(nm)$，考虑优化。

我们不妨先假设所有 $x_i$ 都贡献 $-x_i$，那么取 $-$ 无额外贡献，取 $+$ 额外贡献 $2x_i$。

我们只需最大化这个额外贡献，假设在前 $i$ 个数选了 $p$ 个正号，那么 $h=p-(i-p)=2p-i$ 要 $\in [0,n]$。

化简得到 $\lceil\frac{i}{2}\rceil\le p\le \lfloor\frac{i+n}{2}\rfloor$，于是原问题变成第 $i$ 个物品价值为 $2x_i$，且前 $i$ 个物品选择的数量要 $\in [l_i,r_i]$，求最大总价值。

于是我们记录强制选的物品价值和 $sum$ 和数量 $nw$，用 multiset 维护未决定的集合 $S$。

当处理到第 $i$ 个物品时要求 $nw\ge l_i$，然后如果 $nw+|S|>r_i$ 那么超出 $r_i$ 个的部分不能选择，从 $S$ 中弹出，显然弹出价值最小的最优。

时间复杂度 $\mathcal{O}(m\log m)$。

```c++
#include<bits/stdc++.h>
#define FL(i,a,b) for(int i=(a);i<=(b);i++)
#define FR(i,a,b) for(int i=(a);i>=(b);i--)
#define ll long long
using namespace std;
const int MAXN = 3e5 + 10;

int n,m,nw;
ll sum;
int a[MAXN];
multiset<int,greater<int> >st;

int main(){
	int Num;
	scanf("%d",&Num);
	while(Num--){
		scanf("%d%d",&n,&m),sum=nw=0,st.clear();
		FL(i,1,m) scanf("%d",&a[i]),sum+=(-a[i]);
		reverse(a+1,a+m+1);
		FL(i,1,m){
			int l=(i+1)/2,r=(i+n)/2;
			st.insert(2*a[i]);
			while(nw<l) sum+=(*st.begin()),st.erase(st.begin()),nw++;
			while(nw+(int)st.size()>r) st.erase(--st.end());
		}
		for(int i:st) if(i>0) sum+=i;
		printf("%lld\n",sum);
	}
}
```
