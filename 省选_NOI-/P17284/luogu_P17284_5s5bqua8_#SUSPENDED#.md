感觉这题不难，但就是没切。怎么回事呢。

考虑愚蠢序列的本质。首先对于 $p_i'>1$，其一定是被操作过的，于是 $p_{i-1}'=p_{i+1}'=0$。

然后看 $p_i'=1$。。如果 $p_{i+1}'=p_i'=1$，说明 $i$ 没有被操作过，那么它就会阻断两边，说明 $\sum_{j=1}^{i}p_j'=i$。然鹅需要 $p_{i-1}'\le 1$。

最后 $p_i'=0$ 是没啥限制的，

于是设计状态 $f_{i,j,0/1/2}$ 表示前 $i$ 个数的和是 $j$，且 $p_i'=0/p_i'=1/p_i'>1$ 的答案。

- 若 $p_i'=0$，前面可以是任何数：$f_{i,j,0}\leftarrow f_{i-1,j,0}+f_{i-1,j,1}+f_{i-1,j,2}$
- 若 $p_i'=1$。如果 $p_{i-1}'=0$，说明 $i$ 可能是操作出来的：$f_{i,j,1}\leftarrow f_{i-1,j-1,0}\times x_i$
  
   否则 $p_{i-1}'=1$，需要满足 $i=j$。$f_{i,j,1}\leftarrow f_{i-1,j-1,1}\times x_i$

- 若 $p_i'>1$。直接转移即可：$f_{i,j,2}\leftarrow \sum_{v=2}^j f_{i-1,j-v,0}\times x_i^v$

现在要想办法把 $p_i'>1$ 做到 $O(1)$ 或是 $O(\log n)$ 转移。

注意到对于 $(i,j-1,2)$，其转移是 $f_{i,j-1,2}\leftarrow\sum_{v=2}^{j-1}f_{i-1,j-1-v,0}\times x_i^v$，我们把 $(i,j,2)$ 的转移换成 $\sum_{v=1}^{j-1}f_{i-1,j-1-v,0}\times x_i^{v+1}$。

容易发现 $(\sum_{v=2}^{j-1}f_{i-1,j-1-v}\times x_i^v)\times x_i+f_{i-1,j-2,0}\times x_i^2=\sum_{v=1}^{j-1}f_{i-1,j-1-v,0}\times x_i^{v+1}$。于是可以做到 $O(1)$ 转移：

$$
f_{i,j,2}\leftarrow f_{i,j-1,2}\times x_i+f_{i-1,j-2,0}\times x_i^2
$$

时间复杂度 $O(n^2)$，空间滚一下是 $O(n)$ 的。

:::success[AC code]
```cpp
const int N=8008;
const int p=1e9+7;
int n;
ll x[N];
ll f[2][N][3];
int main()
{
	read(n);
	rep(i,1,n) read(x[i]);
	f[0][0][0]=1;
	rep(i,1,n) {
		rep(j,0,n) rep(k,0,2) f[i&1][j][k]=0;
		rep(j,0,n) {
			f[i&1][j][0]=(f[(i-1)&1][j][0]+
						  f[(i-1)&1][j][1]+f[(i-1)&1][j][2])%p;
			if(j>=1) {
				f[i&1][j][1]=f[(i-1)&1][j-1][0]*x[i]%p;
				if(i==j) f[i&1][j][1]=
					(f[i&1][j][1]+f[(i-1)&1][j-1][1]*x[i]%p)%p;
				if(j>=2) f[i&1][j][2]=
					(f[i&1][(j-1)][2]*x[i]%p+f[(i-1)&1][j-2][0]*x[i]%p*x[i]%p)%p;
			}
		}
	}
	print((f[n&1][n][0]+f[n&1][n][1]+f[n&1][n][2])%p);
	return 0;
}
```
:::
