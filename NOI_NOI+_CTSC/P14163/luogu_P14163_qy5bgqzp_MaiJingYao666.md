## $\texttt{Solution of P14163 [ICPC 2022 Nanjing R] 堆里的 NaN}$

先考虑每一个合法的序列的形式，是一颗 $n$ 完全二叉树，记值为 NaN 的节点编号为 $u$，$T_u$ 为以 $u$ 为根的子树，则要求 $T_u$ 中每个父节点严格小于子节点，$\complement_{T_1} T_u$ 也有同样的要求。

考虑假设钦定 $u$ 的位置怎样快速求，由于值互不相同，所以两部分单独来看。一个结论就是一个大小为 $n$ 值互不相同的树满足堆的要求的方案是 $\frac{n!}{\prod_{x=1}^n siz_x}$，$siz_{x}$ 指以 $x$ 为根的子树的大小。证明是用独立性看每一颗子树，都有 $\frac{1}{siz_x}$ 的概率。

那么就是

$$
\sum_{u=1}^n\frac{siz_u!}{\prod_{x\in T_u} siz_x}\cdot\frac{(n-siz_u)!}{\prod_{x\notin T_u} siz'_x}\cdot\binom{n-1}{siz_u-1}\cdot\frac{1}{n!}=\sum_{u=1}^n\frac{siz_u}{n(\prod_{x\in T_u} siz_x)(\prod_{x\notin T_u} siz'_x)}
$$

，$siz'_x$ 是因为剥掉了 $T_u$ 后一些点子树大小会变。

但这样太慢了，考虑完全二叉树的构型，将 $n$ 到 $1$ 的路径单独分离出来是 $\log n$ 个点，发现其它点的子树都是一颗满二叉树，则我们只关心它们的深度和高度，有大量冗余重复计算。

分类讨论一下：如果 $u$ 是分离出来的点，那么我们花费时间处理一下它的子树子树大小积，同时 $siz$ 有影响的只有它上面分离出来的点，暴力除掉即可。

如果 $u$ 不是，则枚举它的高度，以及其最小的祖先 $p$ 使得 $T_p$ 仍然是满二叉树，这样的祖先和分离出来的点深度一一对应，可以提前处理出来。则子树内部的贡献是好算的，提前预处理一下即可。在 $u\to p$ 的路径上修改的部分也可以提前预处理出来。再稍微处理一下 $p\to 1$ 的部分就行了，显然这段的点是分离出来的点。

分析一下，就是 $\mathcal{O}(T\log^2n\log V)$ 的，因为还有一个逆元要算。

### AC code

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const ll mod=1e9+7;
int T;
ll n;
ll siz[40],ht[40],pow2[40],invs[40],invf[40];
ll f[40],dj[40],invd[40];
ll outa[40][40],hz[40],hzz[40][40];
inline ll inv(ll a){
	ll b=mod-2,res=1;
	while(b){
		if(b&1) res=res*a%mod;
		b>>=1;
		a=a*a%mod;
	}
	return res;
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin>>T;
	pow2[0]=1;
	for(int i=1;i<=31;i++){
		pow2[i]=(pow2[i-1]<<1);
	}
	f[0]=1;
	dj[0]=1;
	for(int i=1;i<=31;i++){
		dj[i]=dj[i-1]*dj[i-1]%mod*(pow2[i]-1LL)%mod;
		invd[i]=inv(dj[i]);
	}
	for(int j=1;j<=31;j++){
		outa[j][j]=1;
		for(int i=j+1;i<=31;i++){
			outa[i][j]=outa[i-1][j]*dj[i-1]%mod*(pow2[i]-pow2[j])%mod;
		}
		for(int i=j+1;i<=31;i++) outa[i][j]=inv(outa[i][j]);
	}
	while(T--){
		cin>>n;
		int dep=0;
		int x=n;
		while(x){
			dep++;
			siz[dep]=siz[dep-1]+pow2[ht[dep-1]];
			invs[dep]=inv(siz[dep]);
			f[dep]=f[dep-1]*siz[dep]%mod*dj[ht[dep-1]]%mod;
			invf[dep]=inv(f[dep]);
			if(x==1) break;
			if(x&1) ht[dep]=dep;
			else ht[dep]=dep-1;
			x>>=1;
		}
		ll ans=0;
		ll invn=inv(n);
		for(int i=1;i<=dep;i++){
			ll tmp=f[dep];
			for(int j=i+1;j<=dep;j++){
				tmp=tmp*invs[j]%mod*(siz[j]-siz[i])%mod;
			}
			tmp=siz[i]*inv(tmp)%mod*invn%mod;
			ans=(ans+tmp)%mod;
		}
		hz[dep+1]=1;
		for(int j=1;j<=ht[dep-1];j++) hzz[dep+1][j]=1;
		for(int i=dep;i>=1;i--){
			hz[i]=hz[i+1]*siz[i]%mod;
			for(int j=1;j<=ht[i-1];j++){
				hzz[i][j]=hzz[i+1][j]*inv(siz[i]-pow2[j]+1)%mod;
			}
		}
		for(int i=1;i<dep;i++){
			for(int j=1;j<=ht[i];j++){
				ll tmp=(pow2[j]-1)*invn%mod*pow2[ht[i]-j]%mod;
				tmp=tmp*invd[j]%mod;
				tmp=tmp*invf[dep]%mod*dj[ht[i]]%mod*outa[ht[i]][j]%mod*hz[i+1]%mod*hzz[i+1][j]%mod;
				ans=(ans+tmp)%mod;
			}
		}
		cout<<ans<<'\n';
	}
}
```
