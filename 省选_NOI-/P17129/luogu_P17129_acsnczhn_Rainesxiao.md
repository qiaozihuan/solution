:::info[关于本文]
本文在原稿基础上使用 GPT-6.1 Terra 辅助检查并修改了证明、公式和文字表述。
:::
## 思路

在序列两端分别加入两个不能修改的虚拟位置，令 $a_0=a_{n+1}=0$。由于 $a_i\oplus 0=a_i$，序列的价值可以写成

$$
\sum_{i=0}^{n}(a_i\oplus a_{i+1})。
$$

由于异或满足三角不等式，即

$$
(x\oplus y)+(y\oplus z)\ge x\oplus z，
$$

对于一段两端的数分别为 $a_l,a_r$ 的区间，不论中间的数如何修改，都有

$$
\sum_{i=l}^{r-1}(a_i\oplus a_{i+1})\ge a_l\oplus a_r。
$$

而当我们将中间的数全部赋值为 $a_l$ 时，恰好可以取到等号。

因此，若保留位置 $l,r$ 的原值，并修改中间的所有位置，那么这些位置产生的最小代价为

$$
(r-l-1)C+(a_l\oplus a_r)。
$$

我们可以将修改中间的数看作删除这些数，然后计算剩余相邻数的异或和，使用 DP 求解。

设 $f_i$ 表示保留位置 $i$ 的原值，且处理完位置 $0$ 到 $i$ 时的最小代价。初始时 $f_0=0$。

枚举上一个保留的位置 $j$，有

$$
f_i=\min_{0\le j<i}
\left\{f_j+(i-j-1)C+(a_i\oplus a_j)\right\}。
$$

答案为 $f_{n+1}$。

直接转移的时间复杂度为 $O(n^2)$，需要进一步优化。

### 优化转移

由于 $0\le a_i<2^{18}$，我们将 $a_i$ 拆成高九位 $p_i$ 和低九位 $q_i$，即

$$
p_i=\left\lfloor\frac{a_i}{2^9}\right\rfloor,\qquad
q_i=a_i\bmod 2^9。
$$

则有

$$
a_i\oplus a_j
=2^9(p_i\oplus p_j)+(q_i\oplus q_j)。
$$

将转移式中与 $i$、$j$ 相关的部分分离，得到

$$
f_i=(i-1)C+
\min_{0\le j<i}
\left\{f_j-jC+2^9(p_i\oplus p_j)+(q_i\oplus q_j)\right\}。
$$

考虑维护 $g_{x,y}$。在计算 $f_i$ 前，令

$$
g_{x,y}=
\min_{\substack{0\le j<i\\p_j=x}}
\left\{f_j-jC+(q_j\oplus y)\right\}。
$$

如果不存在满足条件的 $j$，则令 $g_{x,y}=+\infty$。

这样，计算 $f_i$ 时只需要枚举高九位 $x$：

$$
f_i=(i-1)C+
\min_{0\le x<2^9}
\left\{g_{x,q_i}+2^9(p_i\oplus x)\right\}。
$$

计算出 $f_i$ 后，枚举 $y$，更新

$$
g_{p_i,y}
=\min\left(g_{p_i,y},f_i-iC+(q_i\oplus y)\right)。
$$

这样，每次查询和更新都需要枚举 $2^9=512$ 种情况。

对于 $T$ 组数据，总时间复杂度为
$O\left(512\sum n+512^2T\right)$，其中第二项是每组数据初始化 $g$ 的复杂度。空间复杂度为 $O(n+512^2)$。

## 代码

```cpp
#include <bits/stdc++.h>
using namespace std;
#define ll long long 
#define db double
#define pii pair<int,int>
const int N=1e5+5,inf=1e18+5,M=600;
ll f[N],a[N],n,T,C,mx[M][M];
void insert(int v1,ll v2){
	ll x=v1>>9,y=v1%(1<<9);
	for(int i=0;i<(1<<9);i++) 
		mx[x][i]=min(mx[x][i],1ll*v2+(i^y));
}
void solve(){
	cin>>n>>C;
	for(int i=1;i<=n;i++) cin>>a[i];a[0]=a[n+1]=0;
	for(int i=1;i<=n+1;i++) f[i]=inf;
	for(int i=0;i<(1<<9);i++) for(int j=0;j<(1<<9);j++) mx[i][j]=inf;
	insert(0,0);
	for(int i=1;i<=n+1;i++){
		ll tmp=inf,v1=a[i]>>9,v2=a[i]%(1<<9);
		for(int s=0;s<(1<<9);s++) 
			tmp=min(tmp,mx[s][v2]+((v1^s)<<9));
		f[i]=(i-1)*C+tmp,insert(a[i],f[i]-i*C);
	}
	cout<<f[n+1]<<"\n"; 
}
int main() {
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>T;while(T--)solve();
	return 0;
}
```
