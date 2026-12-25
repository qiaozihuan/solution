先考虑 $m=2\times n$ 的情况：由于 $a_i>1$，所以我们先选一个攻击牌的最大值 $b_i$，在选出所有的强化牌，这样伤害就会变为 $\ge2\times b_i$，一定比选择另一张攻击牌后变成 $b_i+b_j$ 优。如果选完所有强化牌后还可以选，再去选择前几大的攻击牌。

考虑拆贡献。设计 $f_{i,j,0/1}$ 表示前 $i$ 张强化牌打出了 $j$ 张强化牌，$i$ 打出/不打出的乘积和。转移是简单的：

$$f_{i,j,0}=f_{i-1,j,0}+f_{i-1,j,1} \\ f_{i,j,1}=(f_{i-1,j-1,0}+f_{i-1,j-1,1})\times a_i$$

同理，设计 $g_{i,j,0/1}$ 表示前 $i$ 张打出了 $j$ 张攻击牌，$i$ 打出/不打出的总和：

$$g_{i,j,0}=g_{i-1,j,0}+g_{i-1,j,1} \\ g_{i,j,1}=f_{i-1,j-1,0}+f_{i-1,j-1,1}+\binom{i-1}{j-1}b_i$$

~~（为啥这个组合字体这么大）~~

接下来我们计算答案。我们枚举强化牌打出的数量 $x$ 并对它进行分类讨论：

- $x<k-1$：此时我们拥有的强化牌数量就是 $x$，且全部打出，因此强化牌贡献为 $f_{n,x,0}+f_{n,x,1}$；而拥有的攻击牌为 $m-x$ 张，要打出 $k-x$ 张。由于总是选大的，所以我们枚举打出的最小的攻击牌 $j$，那么攻击牌的贡献就是 $g_{j,k-x,1}$；而剩下 $m-k$ 张攻击牌在 $n-j$ 中挑选，于是有：
$$ans\Leftarrow\sum_i\sum_j(f_{n,i,0}+f_{n,i,1})\times g_{j,k-i,1}\times\binom{n-j}{m-k}$$

- $x=k-1$：此时我们拥有的强化牌数量大于等于 $x$ 张，考虑枚举打出的最小的强化牌 $i$ 以及打出的唯一攻击牌 $j$，强化牌的贡献就是 $f_{i,k-1,1}$，攻击牌的贡献就是 $b_j$，剩下 $m-k$ 张牌在 $(n-i)+(n-j)$ 张牌选出，所以：

$$ans\Leftarrow\sum_i\sum_jf_{i,k-1,1}\times b_j\times\binom{2\times n-i-j}{m-k}$$

注意 $k=1$ 时特判。时间复杂度 $O(\sum n^2)$。

:::success[AC code] 
```cpp
const int N=3008;
const int mod=998244353;
int fac[N],ifac[N],inv[N];
void init()
{
	inv[0]=0;inv[1]=1;
	fac[0]=1,fac[1]=1;
	ifac[0]=1,ifac[1]=1;
	for(int i=2;i<=3000+1;i++) 
	{
		fac[i]=fac[i-1]*i%mod;
		inv[i]=mod-(mod/i*inv[mod%i]%mod)%mod;
		ifac[i]=ifac[i-1]*inv[i]%mod;
	}
}
int C(int x,int y) {
	if(x<y||x<0||y<0) return 0;
	return fac[x]*ifac[y]%mod*ifac[x-y]%mod;
}
int n,m,k;
int a[N],b[N];
int f[N][N][2];
int g[N][N][2];
void solve() {
	n=read();
	m=read();
	k=read();
	rep(i,1,n) a[i]=read();
	rep(i,1,n) b[i]=read();
	sort(a+1,a+n+1,greater<int>());
	sort(b+1,b+n+1,greater<int>());	
	if(k==1) {
		int ans=0;
		rep(j,1,n) {
			ans+=b[j]%mod*C(2*n-j, m-1)%mod;
			ans%=mod;
		}
		write(ans);
		putchar('\n');
		return ;
	}
	f[0][0][0]=1;
	rep(i,1,n) {
		f[i][0][0]=1;
		rep(j,1,i) {
			f[i][j][0]=(f[i-1][j][0]+f[i-1][j][1])%mod;
			f[i][j][1]=(f[i-1][j-1][0]+f[i-1][j-1][1])%mod;
			f[i][j][1]*=a[i];f[i][j][1]%=mod;
		}
	} 
	rep(i,1,n) rep(j,1,i) {
		g[i][j][0]=(g[i-1][j][0]+g[i-1][j][1])%mod;
		g[i][j][1]=(g[i-1][j-1][0]+g[i-1][j-1][1])%mod;
		g[i][j][1]+=b[i]*C(i-1,j-1)%mod;g[i][j][1]%=mod;
	}
	int ans=0;
	rep(i,0,k-2) rep(j,1,n) { 
		ans+=(f[n][i][0]+f[n][i][1])%mod*g[j][k-i][1]%mod*C(n-j,m-k)%mod;
		ans%=mod;
	}
	rep(i,k-1,n) rep(j,1,n) {
		ans+=f[i][k-1][1]*b[j]%mod*C(2*n-i-j,m-k)%mod;
		ans%=mod;
	}
	write(ans);
	putchar('\n');
}
signed main()
{
	init();
	int T=read();
	while(T--)
		solve();
	return 0;
}
```
:::
