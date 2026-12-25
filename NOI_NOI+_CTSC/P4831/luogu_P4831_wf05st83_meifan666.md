鲜有人知的绝世好题。

对于网格放棋的问题，我们的一个想法就是建出二分图。将 $x$ 坐标和 $y$ 坐标视为左右部点，若把棋子放在 $(i,j)$，视作连边左 $i$ 到右 $j$。这个操作是构成双射的，所以可以直接转化为图论问题。你发现题目的要求相当于在左边 $n$ 个点，右边 $m$ 个点的二分图上，连 $2\times n$ 条边，要求没有重边，使得每个点的度数 $\le 2$。

由于左部点只有 $n$ 个，所以她们每个点恰好连出两条边。右部点可能连出两条、一条、或没有边。设这右部点中这三类的数量分别为 $c_2,c_1,c_0$，那么有
$$
\left\{
\begin{align*}
&c_0+c_1+c_2=m\\
&c_1+2c_2=2n
\end{align*}
\right.
$$
枚举 $c_2=i$，则 $c_1=2n-2i$，这部分的系数为 $\dbinom{m}{i}\dbinom{m-i}{2n-2i}$，现在我们只要对固定 $c_2=i$ 的连边计数即可。

还是有点麻烦，因为二度点不好算，考虑把她拆成两个一度点，设为 $a_i$ 和 $b_i$。如此，我们转化为一度点的计数，即完美匹配。

但是你发现这个双射有点问题。

首先，你发现 $(a_i,x),(b_i,y)$ 和 $(a_i,y),(b_i,x)$ 两种连边方案本质相同，每次会多乘个 $2$，故要在结果乘上一个 $\frac1{2^{n+k}}$。

其次，你发现连边 $(a_i,a_j),(b_i,b_j)$ 是个重边，直接不合法。考虑容斥，枚举有 $j$ 个重边，先从左右拿出这 $j$ 对重边，系数为 $\dbinom{n}{j}\dbinom{i}{j}$。其次她们做完美匹配，系数为 $j!$。然后拆开这 $j$ 个二度点后的算重贡献，系数为 $2^j$，最后是左边剩下 $2n-2j$ 个点的随意匹配，系数为 $(2n-2j)!$。

总结一下，设右部有 $i$ 个二度点的方案数为 $f_i$，有
$$f_i=\frac1{2^{n+i}}\sum\limits_{j=0}(-1)^j\dbinom{n}{j}\dbinom{i}{j}j!2^j(2n-2j)!$$
显然能用 NTT 优化。

然后计算答案时枚举 $i$，就是
$$\sum\limits_{i=0}\dbinom{m}{i}\dbinom{m-i}{2n-2i}f_i$$

贴代码。
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=400100,mod=998244353,g=3;
int n,m,jc[N],jcinv[N],F[N],G[N],res[N],bit[N],ans;
void add(int &x,int y){x+=y,(x>=mod)&&(x-=mod);}
int ksm(int x,int k){
	int ans=1;
	while(k){
		if(k&1)ans=ans*x%mod;
		x=x*x%mod,k>>=1;
	}
	return ans;
}
namespace poly{
	int x[N],rev[N],y[N];
	void NTT(int f[],int siz,int opt){
		for(int i=0;i<siz;i++){
			if(i&1)rev[i]=rev[i^1]|(siz>>1);
			else rev[i]=rev[i>>1]>>1;
		}
		for(int i=0;i<siz;i++)if(rev[i]<i)swap(f[rev[i]],f[i]);
		for(int i=1;i<siz;i<<=1){
			int w=ksm(g,(mod-1)/(i<<1));
			if(opt==-1)w=ksm(w,mod-2);
			for(int j=0;j<siz;j+=(i<<1)){
				int w0=1;
				for(int k=0;k<i;k++){
					int u=f[j+k],v=f[i+j+k]*w0%mod;
					f[j+k]=(u+v)%mod,f[i+j+k]=(u-v+mod)%mod;
					w0=w0*w%mod;
				}
			}
		}
		if(opt==-1){
			int inv=ksm(siz,mod-2);
			for(int i=0;i<siz;i++)
				f[i]=f[i]*inv%mod;
		}
	}
	void mul(int ans[],int siz,int f[],int g[]){
		for(int i=0;i<siz<<1;i++)
			x[i]=(i<siz?f[i]:0),y[i]=(i<siz?g[i]:0);
		NTT(x,siz<<1,1),NTT(y,siz<<1,1);
		for(int i=0;i<siz<<1;i++)ans[i]=x[i]*y[i]%mod;
		NTT(ans,siz<<1,-1);
	}
}
using namespace poly;
int C(int x,int y){
	if(x<y||x<0||y<0)return 0;
	return jc[x]*jcinv[x-y]%mod*jcinv[y]%mod;
}
signed main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>n>>m;
	jc[0]=jc[1]=jcinv[0]=jcinv[1]=bit[0]=1;
	for(int i=1;i<N;i++)bit[i]=bit[i-1]*2%mod;
	for(int i=2;i<N;i++)jc[i]=jc[i-1]*i%mod,jcinv[i]=(mod-mod/i)*jcinv[mod%i]%mod;
	for(int i=2;i<N;i++)jcinv[i]=jcinv[i-1]*jcinv[i]%mod;
	for(int i=0;i<=n;i++){
		F[i]=jcinv[i];
		if(i&1)G[i]=mod-bit[i]%mod*jcinv[i]%mod*jcinv[n-i]%mod*jc[2*n-2*i]%mod;
		else G[i]=bit[i]%mod*jcinv[i]%mod*jcinv[n-i]%mod*jc[2*n-2*i]%mod;
	}
	int siz=1;while(siz<n+1)siz<<=1;
	mul(res,siz,F,G);
	for(int i=0;i<=n;i++)res[i]=res[i]*jc[n]%mod*jc[i]%mod*ksm(bit[n+i],mod-2)%mod;
	for(int i=0;i<=n;i++)add(ans,C(m,i)*C(m-i,2*n-2*i)%mod*res[i]%mod);
	cout<<ans;
	return 0;
}
```
