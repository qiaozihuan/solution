对后面的 $\gcd$ 肯定是要进行反演的，但与其使用莫比乌斯反演，不如直接使用 $\varphi*1=\text{id}$，然后对原式进行改写：
$$
\begin{aligned}&\sum_{T}(\sum_{i}w_{e_i})\times \gcd(w_{e_1},w_{e_2},\cdots,w_{e_{n-1}})\\=&\sum_{T}(\sum_{i}w_{e_i})\sum_{d|w_{e_1},d|w_{e_2},\cdots,d|w_{e_{n-1}}}\varphi(d)\\=&\sum_{d=1}^{V}\varphi(d)\sum_{T}[d|w_{e_1},d|w_{e_2},\cdots,d|w_{e_{n-1}}]\sum_{i}w_{e_i} \end{aligned}
$$
综上，我们只需要求出所有边权都是 $d$ 的倍数的生成树的边权和即可。考虑到矩阵树定理求解的内容是树的边权积的和，因此需要考虑转化。考虑将贡献拆成每一条边在多少个生成树中出现，即贡献为 $w_i$ 成生成树的数量。考虑构造边权 $W=w_ix+1$，然后正常使用矩阵树定理之后求一次项系数即可，正确性是显然的。事实上，因为只用求一次项系数，因此维护的多项式对 $x^2$ 取模即可。考虑求解行列式需要用到的运算：
$$
\left\{\begin{aligned}&(a+bx)+(c+dx)\equiv(a+c)+(b+d)x\\&(a+bx)-(c+dx)\equiv(a-c)+(b-d)x\\&(a+bx)(c+dx)\equiv ac+(bc+ad)x\\&\frac{1}{a+bx}\equiv \frac{1}{a}-\frac{b}{a^2}x \end{aligned}\right.\pmod{x^2}
$$
最后一个运算用待定系数法可以简单得到，然后我们可以在 $O(n^3V)$ 的复杂度内求出答案，这可能比较紧张，但我们可以只对拥有多于 $n-1$ 条边的边权是其倍数的 $d$ 求解，这样复杂度降为 $O(n^3\dfrac{\sum\sigma(w)}{n-1}=n^2\sum\sigma(w))$，可以通过并且上界很松。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define il inline
#define ll long long
#define pii pair<int,int>
#define fi first
#define se second

const int N=35,M=440,K=152505,P=998244353;

il int Add(int x,int y){int v=x+y;return v>=P?v-P:v;}
il int Dec(int x,int y){int v=x-y;return v<0?v+P:v;}
il int Qpow(int a){int res=1;for(int b=P-2;b;b>>=1,a=1ll*a*a%P)if(b&1)res=1ll*res*a%P;return res;}
pii operator +=(pii &a,pii b){return a={Add(a.fi,b.fi),Add(a.se,b.se)};}
pii operator -=(pii &a,pii b){return a={Dec(a.fi,b.fi),Dec(a.se,b.se)};}
pii operator *(pii a,pii b){return {(1ll*a.fi*b.se+1ll*a.se*b.fi)%P,1ll*a.se*b.se%P};}
pii operator *=(pii &a,pii b){return a=a*b;}

int n,m,V,cnt;
int st[M],en[M],dst[M],tot[K],prm[K],phi[K];
pii g[N][N];
bitset<K>isp;

il void Divs(int x){for(int d1=1,d2;d1<=(d2=x/d1);d1++)if(d1*d2==x)tot[d1]++,tot[d2]+=d1!=d2;}
il void Init(){
	phi[1]=1;
	for(int i=2;i<=V;i++){
		if(!isp[i])prm[++cnt]=i,phi[i]=i-1;
		for(int j=1,v;(v=i*prm[j])<=V&&(isp[v]=1);j++){
			if(i%prm[j])phi[v]=phi[i]*(prm[j]-1);
			else{phi[v]=phi[i]*prm[j];break;}
		}
	}
}
il int Gauss(){
	pii res={0,1};
	for(int i=1;i<n;i++){
		for(int j=i;j<n;j++)if(g[j][i].se){
			if(i!=j)swap(g[i],g[j]),res={0,P-res.se};
			break;
		}
		if(!g[i][i].se)return 0;
		int inv=Qpow(g[i][i].se);pii Inv={P-1ll*g[i][i].fi*inv%P*inv%P,inv};
		for(int j=i+1;j<n;j++){
			pii tmp=g[j][i]*Inv;
			for(int k=i;k<n;k++)g[j][k]-=tmp*g[i][k];
		}
	}
	for(int i=1;i<n;i++)res*=g[i][i];
	return res.fi;
}
il int Solve(int d){
	for(int i=0;i<=n;i++)for(int j=0;j<=n;j++)g[i][j]={0,0};
	for(int i=1;i<=m;i++)if(dst[i]%d==0){
		int u=st[i],v=en[i];pii w={dst[i],1};
		g[u][u]+=w,g[v][v]+=w,g[u][v]-=w,g[v][u]-=w;
	}
	return Gauss();
}

int main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>n>>m;
	for(int i=1;i<=m;i++)cin>>st[i]>>en[i]>>dst[i],Divs(dst[i]),V=max(V,dst[i]);
	ll ans=0;Init();
	for(int i=1;i<=V;i++)if(tot[i]>=n-1)ans+=1ll*phi[i]*Solve(i)%P;
	cout<<ans%P;
}
```
