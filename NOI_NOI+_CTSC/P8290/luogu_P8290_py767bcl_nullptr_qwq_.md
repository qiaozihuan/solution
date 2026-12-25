对于极差 $\leq k$ 的限制，而每个点都限定了权值的取值范围，所以我们考虑枚举区间的最小值 $l$，此时最大值为 $l+k$。如果直接去计算最小值**恰好等于**的情况，情况过多，时间复杂度也可能退化。我们可以用类似 Dirichlet 差分的思想，转化为每个数都 $\ge l$ 的方案数去减去每个数 $>l$ 的方案数，就是容斥掉不存在最小值为 $l$ 的方案。

下称原来 $i$ 的区间是输入给定的 $[l_i,r_i]$。

先考虑子问题每个数都在 $[l,r]$ 内怎么解决。每个点有一个权值的选取范围 $[l_{1,i},r_{1,i}]$（由给定区间与原来 $i$ 的区间取交集），要选取一个链（上面所有），第一问要计算：所有赋权值的方案，选合法链的方案数，第二问要计算：所有赋权值的方案，所有合法链的和。

第一问，相当于每个点可选的数量为 $r_{1,i}-l_{1,i}+1$，第二问相当于每个点的贡献是 $\dfrac{(l_{1,i}+r_{1,i})(r_{1,i}-l_{1,i}+1)}{2}$。原因是等差数列求和，然后所有的和是加算。

这种牵扯到树上算总数，总贡献的问题，自然想到 dp。钦定一个根 $rt$，跑 $n$ 次，就可以令 $f_{u,0/1}$ 表示以 $u$ 为根的子树两问分别的答案。此时**单次**复杂度为 $O(n^2)$，换根一下可以做到 $O(n)$。

你对每个最小值跑一遍这个，那直接就炸了。时间复杂度高达 $O(nW)$，可以拿到 $40$ 分的好成绩。类似于 [[NOIP2023-T4] 天天爱打卡](https://uoj.ac/problem/837)，你发现这个你钦定的区间相差不大时，答案的变化不会太大。

深入思考，你发现根本没有必要对于每个最小值重新跑一遍 dp。钦定极差区间时，对于每个点的取值区间 $[l_{1,i},r_{1,i}]$，记录第一问权值为 $a_i=r_{1,i}-l_{1,i}+1$，第二问权值为 $b_i=\dfrac{(l_{1,i}+r_{1,i})(r_{1,i}-l_{1,i}+1)}{2}$，上文已经叙述原因。滑动这个极差区间的窗口 $[l,l+k]$，分类讨论与原来 $i$ 的区间的相交，包含的情况。会发现，在两个区间的相对关系不变时，你得出来的 $a_i$ 每次只会 $\pm 1$，同理 $b_i$ 变化也不大。

于是，两段区间的相对关系不变时，因为每次加减的量都是 $1$ 或者不变，所以 $a_i$ 可以表示为一次函数，$b_i$ 可以表示为二次函数。发现了什么？对于一个定义域使得所有点的贡献都会表示为一次函数和二次函数时，**答案可以表示为一个 $\textbf{\textit{n} + 1}$ 次多项式。此时可以考虑答案前缀和的多项式。**

于是你再考虑把这堆定义域拆出来，把使得所有点断成不同函数的点摘出来，断点就是使得每个点两个区间相对关系改变的所有 $i$（作为极差区间的起点），为所有的 $l_i,r_i,\max(0,l_i-k),\max(0,r_i-k)$。考虑分段维护多项式，分成的段数是 $O(n)$ 的。

枚举定义域的时候，考虑答案前缀和的 $n+1$ 次多项式。**用拉格朗日插值，可以求出一个变量的函数值**。你可以暴力计算 $n+2$ 个点的值，用 dp 计算答案前缀和。然后再插值求出下一个点的答案前缀和（计算下一组定义域起点 $-1$）。

时间复杂度 $O(n^3)$。

```cpp

// Problem: P8290 [省选联考 2022] 填树
// Contest: Luogu
// URL: https://www.luogu.com.cn/problem/P8290
// Memory Limit: 512 MB
// Time Limit: 2000 ms
// 
// Powered by CP Editor (https://cpeditor.org)

#include<bits/stdc++.h>
#define int long long
#define ll long long
#define pb push_back
#define fi first
#define se second
#define inf 1e9
#define pii pair<int,int>
#define F(i,a,b) for(int i=a;i<=(b);i++)
#define dF(i,a,b) for(int i=a;i>=(b);i--)
#define wh(lzm) while(lzm--)
#define lowbit(x) (x&(-x))
#define HH printf("\n")
#define eb emplace_back
using namespace std;
int read(){
	int x=0,f=1;char c=getchar();
	while(c<'0'||c>'9'){if(c=='-') f=-1;c=getchar();}
	while(c>='0'&&c<='9') x=(x<<3)+(x<<1)+(c^48),c=getchar();
	return x*f;
}
const int mod=1e9+7,maxn=1145;
void fre(){
	freopen("tree.in","r",stdin);
	freopen("tree.out","w",stdout);
}
void add(int &x,int y){
	if(y>=mod) y%=mod;
	x+=y;
	if(x>=mod) x-=mod;
}
void mul(int &x,int y){
	if(y>=mod) y%=mod;
	x*=y;
	if(x>=mod) x%=mod;
}
void sub(int &x,int y){
	if(y>=mod) y%=mod;
	y=mod-y;
	x+=y;
	if(x>=mod) x-=mod;
}
void chkmin(int &x,int y){
	x=min(x,y);
}
void chkmax(int &x,int y){
	x=max(x,y);
}
int qpow(int x,int y){
	int rt=1; if(x>=mod) x%=mod;
	for(;y;y>>=1,x=x*x%mod) if(y&1) rt=rt*x%mod;
	return rt;
}
int lagrange(int n,int *x,int *y,int k){
	int ans=0;
	F(i,0,n){
		int s1=1,s2=1;
		F(j,0,n) if(i^j){
			s1*=(k-x[j]);
			s2*=(x[i]-x[j]);
			s1%=mod; s2%=mod;
		}
		ans+=(y[i]*s1%mod*qpow(s2,mod-2)%mod);
		ans%=mod;
	}
	if(ans<0) ans+=mod;
	return ans;
}
int sum(int l,int r){
	return 1ll*(r-l+1)*(l+r)/2%mod;
}
vector<int>g[maxn];
int a[maxn],b[maxn],n,k,p[maxn],tot,m,ans1,ans2,mx;
int dp[maxn],cnt[maxn],vis[maxn],f[maxn];
void dfs(int u,int fa,int L,int R){//dp 计算极差区间为 [L,R] 的方案数
	int l=max(L,a[u]),r=min(R,b[u]); 
	int tot1=r-l+1,tot2=sum(l,r);
	if(l>r) tot1=tot2=0;
	dp[u]=cnt[u]=tot1;
	vis[u]=f[u]=tot2;
	for(int v:g[u]) if(v^fa){
		dfs(v,u,L,R);
		add(cnt[u],dp[u]*dp[v]);
		add(vis[u],f[u]*dp[v]+dp[u]*f[v]);
		add(dp[u],dp[v]*tot1);
		add(f[u],f[v]*tot1+dp[v]*tot2);
	}
}
int ay[maxn],by[maxn],px[maxn]; 
signed main(){
	//fre();
	n=read(),k=read();
	F(i,1,n) a[i]=read(),b[i]=read(),chkmax(mx,b[i]);
	F(i,1,n-1){
		int u=read(),v=read();
		g[u].push_back(v);
		g[v].push_back(u);
	}
	p[m=1]=mx+1;
	F(i,1,n){
		p[++m]=a[i],p[++m]=b[i];
		p[++m]=max(a[i]-k,0ll),p[++m]=max(b[i]-k,0ll);
	}
	sort(p+1,p+m+1);
	m=unique(p+1,p+m+1)-p-1;
	F(i,1,m-1){
		F(j,0,n+1){
			dfs(1,0,p[i]+j,p[i]+j+k);
			F(i,1,n){
				add(ans1,cnt[i]);
				add(ans2,vis[i]);
			} 
			dfs(1,0,p[i]+j+1,p[i]+j+k);
			F(i,1,n){
				sub(ans1,cnt[i]);
				sub(ans2,vis[i]);	
			} 
			px[j]=p[i]+j;
			ay[j]=ans1;
			by[j]=ans2;
			if(p[i]+j==p[i+1]-1) break;
		}
		if(p[i]+n+2>=p[i+1]) continue;
		ans1=lagrange(n+1,px,ay,p[i+1]-1);
		ans2=lagrange(n+1,px,by,p[i+1]-1);
	}
	printf("%lld\n%lld",ans1,ans2);
}
```
