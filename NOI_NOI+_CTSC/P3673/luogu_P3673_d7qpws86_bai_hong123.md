模拟赛出的加强版，要求 $n\leq 5000$。菜的人（我）只会 $\mathcal{O}(n^5)$。

## 题意   

给你一个序列 $p$ 和一个在 $n^n$ 中情况中随机生成的序列 $x$。   

求存在多少 $x$ 使得存在 $q$ 序列满足 $p_i=q_i\oplus 1\oplus q_{x_i}$。   

## 分析  

首先相当于 $p_i\oplus 1=q_i\oplus q_{x_i}$。这种二元关系限制我们用图来刻画。

那么相当于 $i\to x_i$ 的边，然后对两点值的关系有要求。寻找合法条件。  

这个图想要合法就是不能存在有奇数个 $p_i=0$ 的环，这是一步转化，相当于接下来就是对生成图计数。

:::info[如何一般的解决问题]

对于这个题而言，我会做 $\mathcal{O}(n^5)$ 也就是考虑不合法的奇环，容斥一下。   

那么相当于考虑钦定 $i$ 个奇环，环由 $p_i=0/1$ 组成，那么可以有 DP $f_{i,j,k}$ 表示前 $i$ 个奇环，$j$ 个 $p=0$，$k$ 个 $p=1$ 然后对于一个长度为 $x+y$ 的环，方案数显然是 $(x+y-1)!$。 

最后除掉环的顺序，剩下的随便连，也就是 $n^{n-j-k}$。    

```cpp   
char c[5005]; int n;
LL fac[155],inv[155],C[155][155];
LL f[155][155],g[155][155],ans; 
inline LL kkk(LL a,int b,LL r=1){
	for (;b;b>>=1,a=a*a%mod)
		if (b&1) r=r*a%mod; return r;
}
signed main(){
	scanf("%s",c+1),n=strlen(c+1); int c0=0,c1=0;
	for (int i=1;i<=n;i++) c0+=c[i]=='1',c1+=c[i]=='0';
	f[0][0]=1,C[0][0]=1,fac[0]=inv[0]=1;
	for (int i=1;i<=n;i++) fac[i]=fac[i-1]*i%mod;
	inv[n]=kkk(fac[n],mod-2);
	for (int i=n;i>=2;i--) inv[i-1]=inv[i]*i%mod;
	for (int i=0;i<=n;i++,C[i][0]=1)
	for (int j=1;j<=i;j++) C[i][j]=(C[i-1][j]+C[i-1][j-1])%mod;
	for (int i=1;i<=n;i++){
		for (int j=0;j<=c0;j++)
		for (int k=0;k<=c1;k++){
			if (!f[j][k]) continue;
			for (int x=0;j+x<=c0;x++)
			for (int y=1;k+y<=c1;y+=2)
				(g[j+x][k+y]+=C[c0-j][x]*C[c1-k][y]%mod*fac[x+y-1]%mod*f[j][k])%=mod;
		}
		for (int j=0;j<=c0;j++)
		for (int k=0;k<=c1;k++){
			f[j][k]=g[j][k],g[j][k]=0;
			if (!f[j][k]) continue;
			LL w=f[j][k]*inv[i]%mod*kkk(n,n-j-k)%mod;
			(ans+=(i&1 ? mod-w:w))%=mod;
		}
	}
	printf("%lld",(kkk(n,n)+mod+ans)%mod);
	return 0;
}
```

:::

然后考虑优化，这里采用一种正着计数的方式，即必须为偶环。  

其实刚才求环方案的操作是很亏的，因为 $p=0/1$ 是可以独立看待的，假设先排 $p=0$ 要求必须都是偶环，然后 $p=1$ 的可以随便插入任何一个空隙或者自己开一个环。   

那么先考虑 $p=0$ 发现完全分离，设 $f_i$ 表示有 $i$ 个 $p=0$ 用于造环，因为我们现在已经不关心环的数量了。  

有 $f_i=\sum\limits_{\texttt{j is even}}f_{i-j}\binom{i-1}{j-1}(j-1)!$ 这里从 $i$ 个中选出 $j$ 个成环为了不记重钦定一个数必须在里面。  

然后枚举 $i,j$ 那么 $j$ 插入就有 $(i+1)(i+2)\dots$ 相当于 $\frac{(i+j)!}{i!}$ 然后在从总共的选出来 $\binom{c0}{i}\binom{c1}{j}$。 

现在要考虑树点挂在环上了，考虑借助 prufer 序列，因为一个序列对应一个树的形态，设 $x$ 个环点，$y$ 个树点。  

那么第 $i$ 个点的 $fa$ 完全可以是任何数，但是必须有一个连在环上，所以是 $(x+y)^{y-1}x$。  

然后总复杂度是 $\mathcal{O}(n^2)$。  

```cpp
char c[QWQ]; int n,c0,c1; LL f[QWQ],pw[QWQ];
LL C[QWQ][QWQ],fac[QWQ],inv[QWQ],ans;
inline LL kkk(LL a,int b,LL r=1){
	if (b<0) return 1;
	for (;b;b>>=1,a=a*a%mod)
		if (b&1) r=r*a%mod; return r;
}
signed main(){
	scanf("%s",c+1),n=strlen(c+1);
	for (int i=1;i<=n;i++) c[i]=='0' ? c0++:c1++;
	fac[0]=inv[0]=C[0][0]=f[0]=pw[0]=1;
	for (int i=1;i<=n;i++) pw[i]=pw[i-1]*n%mod;
	for (int i=1;i<=n;i++) fac[i]=fac[i-1]*i%mod;
	inv[n]=kkk(fac[n],mod-2);
	for (int i=n;i>=2;i--) inv[i-1]=inv[i]*i%mod;
	for (int i=0;i<=n;i++,C[i][0]=1)
	for (int j=1;j<=i;j++) C[i][j]=(C[i-1][j]+C[i-1][j-1])%mod;
	for (int i=1;i<=c0;i++)
	for (int j=2;j<=i;j+=2)
		(f[i]+=f[i-j]*C[i-1][j-1]%mod*fac[j-1])%=mod;
	for (int i=0;i<=c0;i+=2)
	for (int j=0;j<=c1;j++)
		(ans+=C[c0][i]*C[c1][j]%mod*f[i]%mod*fac[i+j]%mod*inv[i]%mod*(n==i+j ? 1:pw[n-i-j-1]*(i+j)%mod))%=mod;
	printf("%lld",ans);
	return 0;
}
```
