### 思路

首先一个网格的答案为每一行和每一列的最大值的最小值。

考虑 min-max 容斥，答案为 $\min(S)=\sum\limits_{T\subset S}(-1)^{\left|T\right|-1}\max(T)$，考虑枚举 $T$，设选了 $x$ 行 $y$ 列，一共选择了 $cnt=mx+ny-xy$ 个元素，将序列从小到大排序，设最大值为第 $i$ 个点，方案数为 ${n\choose x}\cdot{m\choose y}\cdot{i-1\choose cnt-1}\cdot cnt!\cdot(nm-cnt)!$，于是有 $\min(S)=\sum\limits_{(x,y)}\sum\limits_{i=cnt}^{nm}(-1)^{x+y-1}\cdot{n\choose x}\cdot{m\choose y}\cdot{i-1\choose cnt-1}\cdot cnt!\cdot(nm-cnt)!\cdot a_i$。

考虑优化，发现 ${i-1\choose cnt-1}\cdot cnt!\cdot a_i=\frac{(i-1)!}{(cnt-1)!(i-cnt)!}\cdot cnt!\cdot a_i=\frac{(i-1)!}{(i-cnt)!}\cdot cnt\cdot a_i$，令 $f_i=(i-1)!\cdot a_i,g_j=\frac{1}{(nm-j)!}$，记 $F_x=\sum\limits_{i+j=x}f_ig_j$，则 ${i-1\choose cnt-1}\cdot cnt!\cdot a_i=F_{nm+cnt}$。

### 代码

```cpp
#include<bits/stdc++.h>
#define int long long
const int mod=998244353,gn=3,gi=332748118;
using namespace std;
#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++)
char buf[1<<23],*p1=buf,*p2=buf;
int read(){int p=0,flg=1;char c=getchar();while(c<'0'||c>'9'){if(c=='-') flg=-1;c=getchar();}while(c>='0'&&c<='9'){p=p*10+c-'0';c=getchar();}return p*flg;}
int T,n,m,a[200010],fac[200010],inv[200010],f[800010],g[800010],lim,rev[800010];
int qpow(int x,int y){int ans=1;for(;y;y>>=1,x=x*x%mod) if(y&1) ans=ans*x%mod;return ans;}
int c(int n,int m){return fac[n]*inv[m]%mod*inv[n-m]%mod;}
void ntt(int *A,int op){
	for(int i=0;i<lim;i++) if(i<rev[i]) swap(A[i],A[rev[i]]);
	for(int i=1;i<lim;i<<=1){
		int wn=qpow(op?gn:gi,(mod-1)/(i<<1));
		for(int j=0,w=1;j<lim;j+=i<<1,w=1) for(int k=0;k<i;k++,(w*=wn)%=mod){
			int x=A[j+k],y=A[i+j+k]*w%mod;
			A[j+k]=(x+y)%mod;A[i+j+k]=(x-y+mod)%mod;
		}
	}if(!op){for(int i=0;i<lim;i++) (A[i]*=qpow(lim,mod-2))%=mod;}
}
void solve(){
	n=read();m=read();for(int i=1;i<=n*m;i++) a[i]=read();sort(a+1,a+1+n*m);
	int len=0;for(lim=1;lim<=(n*m<<1);lim<<=1,len++);for(int i=0;i<lim;i++) rev[i]=(rev[i>>1]>>1)|((i&1)<<len-1);
	memset(f,0,sizeof(f));memset(g,0,sizeof(g));for(int i=1;i<=n*m;i++) f[i]=a[i]*fac[i-1]%mod;for(int i=0;i<=n*m;i++) g[i]=inv[n*m-i];
	ntt(f,1);ntt(g,1);for(int i=0;i<lim;i++) (f[i]*=g[i])%=mod;ntt(f,0);
	int ans=0;for(int i=0;i<=n;i++) for(int j=0;j<=m;j++){
		if(!(i+j)) continue;int cnt=m*i+n*j-i*j;
		(ans+=(i+j&1?1:-1)*c(n,i)*c(m,j)%mod*fac[n*m-cnt]%mod*cnt%mod*f[n*m+cnt]%mod+mod)%=mod;
	}cout<<ans<<'\n';
}
signed main(){
	for(int i=fac[0]=1;i<=2e5;i++) fac[i]=fac[i-1]*i%mod;inv[200000]=qpow(fac[200000],mod-2);for(int i=2e5-1;~i;i--) inv[i]=inv[i+1]*(i+1)%mod;
	T=read();while(T--) solve();
	return 0;
}
```
