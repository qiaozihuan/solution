**这是一篇不需要莫比乌斯反演的题解。**

不妨将题目中要求的式子化简。
$$
\begin{equation}
\begin{split}
\sum\limits_{i=1}^n\sum\limits_{j=1}^i \gcd(j,i\oplus j)^k&= \sum\limits_{j=1}^n\sum\limits_{i=j}^n \gcd(j,i\oplus j)^k\\
&=\sum\limits_{j=1}^n\sum\limits_{x=1}^{\min(2^{18}-1,2n)} \gcd(j,x)^k[j\le x\oplus j \le n] \\

&=\sum\limits_{d=1}^nd^k\sum\limits_{j=1}^ n\sum\limits_{x=1}^{\min(2^{18}-1,2n)} [d\mid j][d\mid x][j\le x\oplus j \le n] \\
\end{split}
\end{equation}
$$
不妨记 $f_d$ 为 $\sum\limits_{j=1}^ n\sum\limits_{x=1}^{\min(2^{18}-1,2n)} [d\mid j][d\mid x][j\le x\oplus j \le n] $，本质上表示合法的 $d\mid \gcd(j,x)$  的数量，记 $g_d$ 为合法的 $d=\gcd(j,x)$ 的数量，有 $g_d=f_d-\sum\limits_{i=1}^n g_i[d\mid i]$。

考虑如何计算 $f_d$ ，有异或操作通常在 Trie 上进行操作，将所有合法的 $x$ 加入 Trie 中，将 $[j\le x\oplus j \le n]$ 差分，只统计 $[x\oplus j \le r]$ 两遍即可，而这是较为容易的，具体见代码。

总复杂度为 $
\mathcal{O}(\sum\limits_{i=1}^n \frac{n}{i}\times \log n)=
\mathcal{O}(n\log^2n)$，可以通过此题。
```
const int mod=1e9+7;
const int N=4e5+10;
const int M=(1<<18)-1;

int n,k,ans,f[N];
int ch[N*2][2],cnt[N*2],tot=1;

void Add(int &x,int y){
	x+=y;if(x>=mod) x-=mod;
}

int qmi(int x,int y){
	int res=1;
	while(y){
		if(y&1) res=1ll*res*x%mod;
		x=1ll*x*x%mod;y>>=1;
	}
	return res;
}

void Main(){
	n=rd,k=rd,tot=1,ans=0;
	for(int i=1;i<=n;i++) f[i]=0;
	for(int i=n;i>=1;i--){
		for(int j=0;j<=min(M,2*n);j+=i){
			int u=1;
			for(int k=17;~k;k--){
				if(!ch[u][j>>k&1]) ch[u][j>>k&1]=++tot;
				u=ch[u][j>>k&1],cnt[u]++;
			}
		}
		for(int j=i;j<=n;j+=i){
			int u=1;
			for(int k=17;(~k)&&u;k--){
				if(n>>k&1) Add(f[i],cnt[ch[u][j>>k&1]]);
				u=ch[u][(j>>k&1)^(n>>k&1)];
			}Add(f[i],cnt[u]);
			u=1;
			for(int k=17;(~k)&&u;k--){
				if((j-1)>>k&1) Add(f[i],mod-cnt[ch[u][j>>k&1]]);
				u=ch[u][((j-1)>>k&1)^(j>>k&1)];
			}Add(f[i],mod-cnt[u]);
		}
		for(int j=i*2;j<=n;j+=i)
			Add(f[i],mod-f[j]);
		Add(ans,1ll*qmi(i,k)*f[i]%mod);
		for(int j=0,u=1;j<=min(M,2*n);j+=i,u=1)
			for(int k=17;~k;k--)
				u=ch[u][j>>k&1],cnt[u]--;
	}
	printf("%d\n",ans);
	for(int i=1;i<=tot;i++) 
		ch[i][0]=ch[i][1]=cnt[i]=0;
}
```
