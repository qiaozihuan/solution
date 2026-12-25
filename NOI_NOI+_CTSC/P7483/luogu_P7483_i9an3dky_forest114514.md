### P7483 50 年后的我们

感觉很不错的题啊。

首先期望的 $k$ 次幂一般有两种常见的处理方式：转下降幂和考虑组合意义，这里我们考虑后者。

组合意义就是选 $k$ 次题每次都选到通过的题的概率，假设不管顺序最后乘上多重集组合数就对了。

首先 $O(n^2k^2)$ 的 DP 是比较显然的，设 $f_{i,j,k}$ 表示考虑到第 $i$ 道题，选了 $j$ 次题，通过的题最远到 $k$ 的权值和，两维可以分开转移，对每个左端点预处理出发的线段最远覆盖到某个位置的概率。

注意到被线段覆盖的点要考虑很多线段，没被覆盖的点只关心所有的经过的线段都没被选，考虑容斥一下，钦定选某些没有被覆盖的点，假设钦定选 $i$ 个有序的没覆盖的点的方案为 $g(i)$ 答案为 $f(k)$，则 $f(k)=\sum\limits_{i=0}^{k}(-1)^{i}n^{k-i}\binom{k}{i}g(i)$。

所以考虑新的 DP 设 $f_{i,j}$ 表示钦定 $i$ 至少选了一个，一个选了 $j$ 个没被覆盖的权值，每次转移先枚举上一次选的位置，可以对每个左端点预处理出发线段最远端点 $\leq r$ 的概率，先转移上一次的位置，再转移这次新的数数量，两维是分开的，可以做到 $O(n^2k+nk^2)$。

```cpp
signed main(){
	
	fac[0]=1;
	rep(i,1,B) fac[i]=1ll*fac[i-1]*i%mod;
	ifac[B]=ksm(fac[B],mod-2);
	per(i,B-1,0) ifac[i]=1ll*ifac[i+1]*(i+1)%mod;
	LL S=0;
	read(n,m,k);
	rep(i,1,n) read(a2[i],w2[i]),id[i]=i,S=(S+w2[i])%mod;
	sort(id+1,id+1+n,[&](int x,int y){return a2[x]<a2[y];});
	rep(i,1,n) a[i]=a2[id[i]],w[i]=w2[id[i]];
	rep(i,1,n) rep(j,i,n) g[i][j]=1;
	rep(i,1,m){
		int l,r,p;read(l,r,p);
		int cl=lower_bound(a+1,a+1+n,l)-a;
		int cr=upper_bound(a+1,a+1+n,r)-a-1;
		if(cl<=cr)g[cl][cr]=1ll*(mod+1-p)*g[cl][cr]%mod;
	}
	rep(i,1,n) per(j,n-1,i) g[i][j]=1ll*g[i][j]*g[i][j+1]%mod;
	f[0][0]=1;
	rep(i,1,n){
		LL P=g[i][i];
		per(j,i-1,0){
			rep(t,0,k) f[i][t]=(f[i][t]+1ll*f[j][t]*P%mod)%mod;
			P=P*g[j][i]%mod;
		}
		per(j,k,0){
			LL W=1;
			f[i][j]=0;
			rep(t,1,j){
				W=W*w[i]%mod;
				f[i][j]=(f[i][j]+1ll*f[i][j-t]*W%mod*ifac[t]%mod)%mod;
			}
		}
	}
	rep(t,0,k){
		per(i,n-1,0) f[n][t]=(f[n][t]+f[i][t])%mod;
	}
	LL ans=0;
	rep(i,0,k) ans=(ans+ksm(mod-1,i)*ksm(S,k-i)%mod*fac[k]%mod*ifac[k-i]%mod*f[n][i]%mod)%mod;
	write(ans,'\n');
	fprintf(stderr,"%.4lf s\n",1.0*clock()/CLOCKS_PER_SEC);
	return 0;
}
```
