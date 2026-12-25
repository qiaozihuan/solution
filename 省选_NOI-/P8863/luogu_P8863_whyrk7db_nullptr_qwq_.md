独立写出来了。/hsh

直接去对每个球去考虑是没有救的，考虑从维护操作序列的角度来做。

记 $S=\dfrac{\sum_{i=1}^n b_i}{2}$，考虑将问题转换成有 $S$ 个不同的盒子，颜色为 $i$ 的球有 $b_i$ 个，要求每个盒子中恰好有两个颜色不同的球，求放球的方案数。

考虑前 $i$ 个盒子，放一个颜色需要考虑往当前有 $0/1$ 个球的位置中放，然后往这些盒子中各放一个。显然我们只需要维护有 $j$ 个盒子中只有一个球的方案数，记作 $f_{i,j}$。这样做可以直接推出来有 $k=\dfrac{pre_i-j}{2}$ 个盒子中有两个球。

转移就是枚举第 $i$ 个颜色，放在了 $t\le j$ 个已经有且仅有 $1$ 个球的盒子中，乘个组合数就行了。

考虑每次转移会访问 $S\times a_i$ 个位置，而转移是 $O(1)$ 的，求和可以得出总复杂度为 $O(S^2)$，常数较小可以通过本题。

```cpp
int qpow(int x,int y){
	int rt=1;
	for(;y;y>>=1,x=1ll*x*x%mod) if(y&1) rt=1ll*rt*x%mod;
	return rt;
}
void inc(int &x,int y){ x=(x+y>=mod)?(x+y-mod):(x+y); }
void dec(int &x,int y){ x=(x>=y)?(x-y):(x+mod-y); }
void mul(int &x,int y){ x=1ll*x*y%mod; }
int add(int x,int y){ return (x+y>=mod)?(x+y-mod):(x+y); }
int sub(int x,int y){ return (x>=y)?(x-y):(x+mod-y); }
int prod(int x,int y){ return 1ll*x*y%mod; }
void chkmax(int &x,int y){ x=max(x,y); }
void chkmin(int &x,int y){ x=min(x,y); }
int n,a[maxn],sum,f[30005],g[30005],pre[maxn],inv[maxn],fac[maxn];
int C(int n,int m){ return (m>n||n<0||m<0)?0:1ll*fac[n]*inv[m]%mod*inv[n-m]%mod; }
signed main(){
	n=read();
	F(i,1,n) a[i]=read(),sum+=a[i];
	F(i,1,n) pre[i]=pre[i-1]+a[i];
	if(sum&1) return printf("0"),0;
	int S=sum>>1;
	fac[0]=inv[0]=1;
	F(i,1,sum) fac[i]=1ll*fac[i-1]*i%mod;
	inv[sum]=qpow(fac[sum],mod-2);
	dF(i,sum-1,1) inv[i]=1ll*inv[i+1]*(i+1)%mod;
	if(sum==n){
		int ans=fac[n];
		printf("%d",prod(ans,qpow(qpow(2,sum>>1),mod-2)));
		return 0;
	}
	f[0]=1;
	F(i,0,n-1){
		F(j,0,S) if((j&1)==(pre[i+1]&1)) g[j]=0;
		F(j,0,min(pre[i],S)) if((j&1)==(pre[i]&1)){
			int k=(pre[i]-j)>>1;
			if(!f[j]) continue;
			F(t,0,min(a[i+1],j)) {
				int tmp=f[j],T=a[i+1]+j-(t<<1);
				if(T<0) break;
				inc(g[T],1ll*tmp*C(j,t)%mod*C(S-j-k,a[i+1]-t)%mod);			
			}
		}
		F(j,0,S) if((j&1)==(pre[i+1]&1)) f[j]=g[j];
	}
	cout<<f[0];
}
```
