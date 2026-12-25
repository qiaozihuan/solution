> 给定长度为 $n$ 的序列 $a$，
>
> 每个位置恰好被分到一个连续组，其中位置 $i$ 被分配到第 $G_i$ 组，设第 $k$ 组中最大的 $a_i$ 为 $M_k$，那么：
> $$
> W_i=\sum_{k=1}^{G_i}M_k
> $$
> 求最佳分组方案下，$Ans=\sum W_i$ 的最小值。
>
> $1\le n\le 10^6,1\le a_i\le 10^9$。

设 $f_i$ 表示前 $i$ 个位置的 $a_i$ 对 $Ans$ 的最小贡献。

对于一个连续组 $[l,r]$，它的 $M$ 会对 $[l,n]$ 的 $W_i$ 造成贡献，于是有转移：
$$
f_{i}=f_j+(n-j)\cdot \max_{k=j+1}^i a_k
$$
可以 $\mathcal{O}(n^2)$，然后发现 $\max$ 很麻烦，考虑对于连续段 $[j+1,i]$，设最大值为 $a_k(k\in [j+1,i])$，如果 $a_{i+1}\le a_k$，那么选择连续段 $[j+1,i+1]$ 一定严格更优（最大值不变，当前组贡献系数变小），所以每个位置 $p$ 和 $[1,p]$ 的**前缀最大值**一起被选一定最优，于是我们只保留 $m$ 个前缀最大值，设第 $i$ 个前缀最大值为 $b_i$，设 $s_i$ 表示前 $i$ 个前缀最大值管辖的数的数量。
$$
f_{i}=\min_{j<i} \{f_{j}+(s_m-s_j)\cdot b_i\}\\
f_i-s_m\cdot b_i=\min_{j<i}\{-s_j\cdot b_i + f_j\}
$$
转化为斜率优化经典形式 $b=-kx+y$，则 $\begin{cases}b=f_{i}-s_m\cdot b_i\\k=b_i\\x=s_j\\y=f_j\\ \end{cases}$，考虑维护最优的 $(x,y)$。

发现 $P=(x,y)$ 比 $Q=(x',y')(x'>x)$ 更优，当且仅当 $-kx+y\le -kx'+y'\Rightarrow \frac{y'-y}{x'-x}\ge k$，发现 $k$ 是递增的，所以如果 $P=(x,y)$ 在之前的 $k$ 时不优，那么以后也一定不优，所以考虑单调队列。

考虑三个相邻点 $A=(x_A,y_A),B=(x_B,y_B),C=(x_C,y_C)$，如果 $B$ 要优于 $A$，要求 $\frac{y_B-y_A}{x_B-x_A}\le k$，如果 $B$ 要优于 $C$，要求 $\frac{y_C-y_B}{x_C-x_B}\ge k$，那么只有当 $\frac{y_B-y_A}{x_B-x_A}\le \frac{y_C-y_B}{x_C-x_B}$ 时，才 $\exist k$，使得 $B$ 最优，于是我们要维护斜率递增的相邻点，也就是下凸壳。

时间复杂度 $\mathcal{O}(n)$。

```c++
#include<bits/stdc++.h>
#define FL(i,a,b) for(int i=(a);i<=(b);i++)
#define FR(i,a,b) for(int i=(a);i>=(b);i--)
#define ll long long
#define i128 __int128
using namespace std;
const int MAXN = 1e6 + 10;

int n,m=0;
int a[MAXN],b[MAXN],s[MAXN];
int q[MAXN],l=1,r=0;
ll f[MAXN];

int main(){
	freopen("discharging.in","r",stdin);
	freopen("discharging.out","w",stdout);
	scanf("%d",&n);
	FL(i,1,n){
		scanf("%d",&a[i]);
		if(a[i]>b[m]) b[++m]=a[i],s[m]=s[m-1];
		s[m]++;
	}
	q[++r]=0;
	FL(i,1,m){
		while(l<r&&(f[q[l+1]]-f[q[l]])<1ll*b[i]*(s[q[l+1]]-s[q[l]])) l++;
		f[i]=f[q[l]]+1ll*b[i]*(s[m]-s[q[l]]);
		while(l<r&&(i128)(f[q[r]]-f[q[r-1]])*(s[i]-s[q[r]])>(i128)(f[i]-f[q[r]])*(s[q[r]]-s[q[r-1]])) r--;
		q[++r]=i;
	}
	printf("%lld\n",f[m]);
}
```
