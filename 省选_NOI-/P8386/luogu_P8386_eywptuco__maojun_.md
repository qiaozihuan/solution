好像完全不同的，很绕的思路。来自大佬 @[缪凌锴_Mathew](https://www.luogu.com.cn/user/372409) /bx/bx/bx。

---

首先观察不到区间无交，所以我们考虑寻思一些用以统计的东西。

定义一种“关键点”。定义 $1$ 为关键点，若 $i(i>1)$ 为关键点，则 $[1,i-1]$ 可消，且不存在 $j<i$ 且 $a_j=a_i$ 使得 $j$ 为关键点。

这样若用 $f_i=0/1$ 表示 $i$ 是否为关键点，则可以把原序列映射到一个 $01$ 序列上，再对于 $f$ dp 计数原序列。这就是大体思路。

设一个 $dp_{i,j}$ 表示前 $i$ 个数设置了 $j$ 个关键点，钦定 $i$ 为关键点。观察到关键点不相邻，$j\le\left\lceil\frac i2\right\rceil$。

枚举上一个关键点的位置 $k(k\le i-2)$，这样可以从 $dp_{k,j-1}$ 转移过了。发现系数比较复杂。

考虑填入 $[k+1,i]$。$i$ 为关键点，所以 $i$ 不为之前关键点的颜色，$i-1$ 为之前关键点的颜色。记一个 $g_{i,j}$ 表示 $i$ 种有关键点颜色，要填入 $j$ 个空，且最后一个一定不是关键点颜色，倒数第二个一定是关键点颜色。则转移系数为 $g_{j-1,i-k}$。

对于 $g$，枚举一个采取关键点颜色的点数 $k$，由定义得关键点和非关键点都至少一个，则

$$g_{i,j}=\sum\limits_{k=1}^{j-1}i^k(m-i)^{j-k}$$

考虑计算答案。若 $n$ 为关键点显然不可行，否则需考虑 $[i+1,n]$ 填什么，于是类似的记一个 $h_{i,j}$ 作为系数，同于 $g$ 的是 $n$ 一定用的是关键点颜色，不同于 $g$ 的是不需要钦定某个数为非关键点颜色，于是

$$h_{i,j}=\sum\limits_{k=1}^ji^k(m-i)^{j-k}$$

则可以得到一个 $O(n^3)$ 的 dp：

$$dp_{1,1}=m$$

$$dp_{i,j}=\sum\limits_{k=1}^{i-2}g_{j-1,i-k}dp_{k,j-1}$$

$$\mathrm{ans}=\sum\limits_{i=1}^{n-1}\sum\limits_{j=1}^{\left\lceil\frac i2\right\rceil}h_{j,n-i}dp_{i,j}$$

---

接下来就是一些套路的优化：

首先观察到 $g_{i,j-1}=\sum\limits_{k=1}^{j-2}i^k(m-i)^{j-k-1}$。

于是有

$$
\begin{aligned}
g_{i,j}
&=\sum\limits_{k=1}^{j-1}i^k(m-i)^{j-k}\\
&=(m-i)(\sum\limits_{k=1}^{j-2}i^k(m-i)^{j-k-1})+i^{j-1}(m-i)\\
&=(g_{i,j-1}+i^{j-1})(m-i)
\end{aligned}
$$

这样可以 $O(n^2)$ 递推出 $g$，$h$ 同理。

然后观察到 $dp_{i-1,j}=\sum\limits_{k=1}^{i-3}g_{j-1,i-k-1}dp_{k,j-1}$

于是有

$$
\begin{aligned}
dp_{i,j}&=\sum\limits_{k=1}^{i-2}g_{j-1,i-k}dp_{k,j-1}\\
&=\sum\limits_{k=1}^{i-3}g_{j-1,i-k}dp_{k,j-1}+g_{j-1,2}dp_{k,j-1}\\
&=\sum\limits_{k=1}^{i-3}(g_{j-1,i-k-1}+(j-1)^{i-k-1})(m-j+1)dp_{k,j-1}+g_{j-1,2}dp_{k,j-1}\\
&=(m-j+1)(\sum\limits_{k=1}^{i-3}g_{j-1,i-k-1}dp_{k,j-1}+\sum\limits_{k=1}^{i-3}(j-1)^{i-k-1}dp_{k,j-1})+g_{j-1,2}dp_{k,j-1}\\
&=(m-j+1)(dp_{i-1,j}+\sum\limits_{k=1}^{i-3}(j-1)^{i-k-1}dp_{k,j-1})+g_{j-1,2}dp_{k,j-1}\\
\end{aligned}
$$

再记一个辅助数组 $s_{i,j}=\sum\limits_{k=1}^{i-3}(j-1)^{i-k-1}dp_{k,j-1}$，则 $dp_{i,j}=(m-j+1)(dp_{i-1,j}+s_{i,j})+g_{j-1,2}dp_{k,j-1}$。

发现 $g$ 只剩一个 $g_{j-1,2}=(j-1)(m-j+1)$ 了，可以不用预处理了。

继续观察到 $s_{i-1,j}=\sum\limits_{k=1}^{i-4}(j-1)^{i-k-2}dp_{k,j-1}$

于是有

$$
\begin{aligned}
s_{i,j}&=\sum\limits_{k=1}^{i-3}(j-1)^{i-k-1}dp_{k,j-1}\\
&=(j-1)(\sum\limits_{k=1}^{i-4}(j-1)^{i-k-2}dp_{k,j-1})+(j-1)^2dp_{i-3,j-1}\\
&=(j-1)s_{i-1,j}+(j-1)^2dp_{i-3,j-1}
\end{aligned}
$$

这样就 $O(n^2)$ 地完成了转移。真的非常绕呢。

---

但是代码还是很好写的。

```cpp
typedef long long ll;
const int N=3e3+5,MOD=1e9+7;
int n,m;

ll dp[N][N],h[N][N],s[N][N];
int main(){
	scanf("%d%d",&n,&m);
	for(int i=1;i<=n;i++)for(int j=1,k=1;j<=n;j++)		// 预处理
		h[i][j]=(h[i][j-1]*(m-i)+(k=(ll)k*i%MOD))%MOD;
	dp[1][1]=m;
	for(int i=3;i<=n;i++)for(int j=1;j<=i+1>>1;j++){	// 转移
		s[i][j]=(dp[i-3][j-1]*(j-1)%MOD*(j-1)+s[i-1][j]*(j-1))%MOD;
		dp[i][j]=(dp[i-2][j-1]*(j-1)+dp[i-1][j]+s[i][j])%MOD*(m-j+1)%MOD;
	}
	ll res=0;
	for(int i=1;i<n;i++)for(int j=1;j<=i+1>>1;j++)		// 计算答案
		res=(res+h[j][n-i]*dp[i][j])%MOD;
	printf("%lld\n",res);
	return 0;
}
```
