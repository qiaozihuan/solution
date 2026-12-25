所求即为 $\dfrac{(\sum\limits_{i=l}^{r}a_i)!}{\prod\limits_{i=l}^{r}(a_i!)}$。

然后发现这个修改十分眼熟，是一个套路，直接用并查集维护即可，这样我们就可以 $O(1)$ 对整块进行修改，$O(1)$ 查询块内某数出现次数。

然后记录每个块内的和与快内每个数的阶乘的逆元的积。这是好修改的。只需要预处理 $1$ 至 $10^5$ 每个数的阶乘及其阶乘的逆元的 $0$ 至 $B$ 次方的结果。

查询整块就直接取出答案，散块就暴力。

空间 $O(n(B+\dfrac{n}{B}))$ 勉强开下，时间复杂度 $O(n(B+\dfrac{n}{B}))$。

默认 $n,q,V$ 同阶。

取 $B=O(\sqrt n)$ 最优。

修改记得特判 $x=y$。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e5+10,V=1e5,L=320,T=320,mod=998244353;
int n,q,len,tot,a[N],bl[N],le[T],ri[T],sum[T],f[T],fa[N],siz[T][N],val[N],rt[T][N],invfac[N][L],fc[N][L],fac[10000010];
int qpow(int a,int b,int ret=1){for(;b;a=1ll*a*a%mod,b>>=1)if(b&1)ret=1ll*ret*a%mod;return ret;}
int find(int x){return x==fa[x]?x:fa[x]=find(fa[x]);}
void mrg(int blk,int x,int y){
	if(!rt[blk][y])val[rt[blk][y]=rt[blk][x]]=y;
	else fa[rt[blk][x]]=rt[blk][y];
	siz[blk][y]+=siz[blk][x],rt[blk][x]=siz[blk][x]=0;
}void clr(int blk){
	for(int i=le[blk];i<=ri[blk];i++)a[i]=val[find(i)],siz[blk][a[i]]=rt[blk][a[i]]=0;
	for(int i=le[blk];i<=ri[blk];i++)fa[i]=0;
}void bld(int blk){
	for(int i=le[blk];i<=ri[blk];i++){
		if(!rt[blk][a[i]])rt[blk][a[i]]=i,fa[i]=i,val[i]=a[i];
		else fa[i]=rt[blk][a[i]];
		++siz[blk][a[i]];
	}
}int main(){
	cin>>n>>q,len=sqrt(n),tot=(n-1)/len+1,fac[0]=1;
	for(int i=1;i<=10000000;i++)fac[i]=1ll*fac[i-1]*i%mod;
	for(int i=V;~i;i--){
		invfac[i][0]=1,invfac[i][1]=i==V?qpow(fac[V],mod-2):1ll*invfac[i+1][1]*(i+1)%mod;
		for(int j=2;j<=len;j++)invfac[i][j]=1ll*invfac[i][j-1]*invfac[i][1]%mod;
	}for(int i=0;i<=V;i++){
		fc[i][0]=1;
		for(int j=1;j<=len;j++)fc[i][j]=1ll*fc[i][j-1]*fac[i]%mod;
	}for(int i=1;i<=n;i++)cin>>a[i],bl[i]=(i-1)/len+1;
	for(int i=1;i<=tot;i++){
		le[i]=ri[i-1]+1,ri[i]=i==tot?n:ri[i-1]+len,f[i]=1;
		for(int j=le[i];j<=ri[i];j++)sum[i]+=a[j],f[i]=1ll*invfac[a[j]][1]*f[i]%mod;
		bld(i);
	}for(int op,l,r,x,y;q--;){
		cin>>op>>l>>r;
		if(op==1){
			cin>>x>>y;if(x==y)continue;
			if(bl[l]==bl[r]){
				clr(bl[l]);
				for(int i=l;i<=r;i++)if(a[i]==x)a[i]=y,sum[bl[l]]+=y-x,f[bl[l]]=1ll*f[bl[l]]*fac[x]%mod*invfac[y][1]%mod;
				bld(bl[l]);
			}else{
				clr(bl[l]);
				for(int i=l;i<=ri[bl[l]];i++)if(a[i]==x)a[i]=y,sum[bl[l]]+=y-x,f[bl[l]]=1ll*f[bl[l]]*fac[x]%mod*invfac[y][1]%mod;
				bld(bl[l]);
				clr(bl[r]);
				for(int i=le[bl[r]];i<=r;i++)if(a[i]==x)a[i]=y,sum[bl[r]]+=y-x,f[bl[r]]=1ll*f[bl[r]]*fac[x]%mod*invfac[y][1]%mod;
				bld(bl[r]);
				for(int i=bl[l]+1;i<bl[r];i++)sum[i]+=siz[i][x]*(y-x),f[i]=1ll*f[i]*fc[x][siz[i][x]]%mod*invfac[y][siz[i][x]]%mod,mrg(i,x,y);
			}
		}else{
			int s=0,mul=1;
			if(bl[l]==bl[r])for(int i=l;i<=r;i++)s+=val[find(i)],mul=1ll*mul*invfac[val[find(i)]][1]%mod;
			else{
				for(int i=l;i<=ri[bl[l]];i++)s+=val[find(i)],mul=1ll*mul*invfac[val[find(i)]][1]%mod;
				for(int i=le[bl[r]];i<=r;i++)s+=val[find(i)],mul=1ll*mul*invfac[val[find(i)]][1]%mod;
				for(int i=bl[l]+1;i<bl[r];i++)s+=sum[i],mul=1ll*mul*f[i]%mod;
			}cout<<1ll*fac[s]*mul%mod<<'\n';
		}
	}
	return 0;
}
```
