首先考虑删点的顺序，如图：

![](https://cdn.luogu.com.cn/upload/image_hosting/n3oqhjtt.png)

(注：节点 $14$ 和 $15$ 画反了)

发现删点的顺序为编号从最大的节点（$15$）开始的后序遍历顺序。

考虑根号分治。

对于 $d_i\ge 2^{15}$ 的部分，可以直接枚举下标，然后判断是哪个节点。

对于 $d_i\lt 2^{15}$ 的部分，记：

- $f_{i,j}$ 表示树高表示树高 $i+1$，从后序遍历 $j$ 开始跳的节点编号之和。
- $g_{i,j}$ 表示树高 $i+1$，从后序遍历 $j$ 开始跳的 $2$ 的位数次幂之和。
- $h_{i,j}$ 表示树高 $i+1$，从后序遍历 $j$ 开始跳的奇数个数之和。
- $o_{i,j}$ 表示树高 $i+1$，从后序遍历 $j$ 开始跳的根节点有没有选。

转移考虑从左子树和右子树转移。

::::info[代码 $1$]
```cpp
for(re int i=1;i<k;i++)
for(re int j=1;j<=D;j++){
	ll m=(1ll<<(i+1))-1;
	if(j>m) break;
	f[i][j]+=f[i-1][j]+g[i-1][j];
	g[i][j]+=(g[i-1][j]<<1);
	h[i][j]+=h[i-1][j]-o[i-1][j];
	ll to=0;
	if(j>(m>>1)) to=j-(m>>1);
	else to=D-((m>>1)-j)%D;
	if(to<=(m>>1)){
		f[i][j]+=f[i-1][to]+(g[i-1][to]<<1);
		g[i][j]+=(g[i-1][to]<<1);
		h[i][j]+=h[i-1][to];
	}
	if((m-j)%D==0){
		f[i][j]+=1,g[i][j]+=1,h[i][j]+=1,o[i][j]=1;
	}
}
```
::::

然后考虑把 $1\to 2^k-1$ 的链拉出来，找到第一个会遍历到的子树，用 dfs 求出这个子树里的答案。

对于第一个子树后的每个子树，有结论：要么不会到这个字数里，要么跳到这个子树里的起点在后序遍历上 $\le d_i$。这部分用之前求出来的方法算即可，具体见代码。

::::info[AC 代码]
```cpp
#include<bits/stdc++.h>
#define ll long long
#define re register
#define fi first
#define se second
#define LL __int128
#define ull unsigned ll
using namespace std;
inline ll read(){
	ll res=0ll,f=1;
	char c;
	for(;(c=getchar())<'0'||c>'9';c=='-'?f=-f:0);
	while(c>='0' && c<='9') res=(res<<1) + (res<<3) + c-'0',c=getchar();
	return res*f;
}
inline ll Max(re ll x,re ll y){return x>y?x:y;}
inline ll Min(re ll x,re ll y){return x<y?x:y;}
inline void cmax(re auto &x,re auto y){x=Max(x,y);}
inline void cmin(re auto &x,re auto y){x=Min(x,y);}
/*-----------------*/
const ll B=(1ll<<15);
int k,q; ll n;
namespace DHx{
	inline ll dfs(re ll u,re ll x,re ll si){
		if(x==si) return u>>1;
		if(x<=(si>>1)) return dfs(u<<1,x,si>>1);
		else return dfs(u<<1|1,x-(si>>1),si>>1);
	}
	inline ll F(re ll A){
		ll x=(1<<(k-1)),u=1;
		// printf("<> %lld\n",A);
		while(x){
			if(A==x) return u<<1|1;
			if(A<x) return dfs(u<<1,A,x-1);
			A-=x; x>>=1,u=u<<1|1;
		}
		return -1;
	}
	inline ll solve(re ll A,re ll D){
		ll ans=0;
		while(A<=n){
			ans+=F(A);
			A+=D;
		}
		return ans;
	}
}
namespace DHy{
	ll f[40][B+10],g[40][B+10],h[40][B+10],o[40][B+10];
	// f[i][j] 表示树高 i+1，从后序遍历 j 开始跳的个数之和。
	// g[i][j] 表示树高 i+1，从后序遍历 j 开始跳的 2 的位数次幂之和。
	// h[i][j] 表示树高 i+1，从后序遍历 j 开始跳的奇数个数之和。
	// o[i][j] 表示树高 i+1，从后序遍历 j 开始跳的根节点有没有选。
	inline ll dfs(re ll u,re ll A,re ll D,re ll H){
		if(H==0) return u>>1;
		ll m=(1ll<<(H+1))-1,ans=0;
		if(A==m) return u>>1;
		if((m-A)%D==0) ans=u>>1;
		if(A<=(m>>1)){
			ans+=dfs(u<<1,A,D,H-1);
			ll to=D-((m>>1)-A)%D;
			if(to<=(m>>1)){
				ll rs=u<<1|1;
				ll sum=f[H-1][to];
				sum+=g[H-1][to]*(rs-1);
				sum-=h[H-1][to];
				ans+=sum/2;
			}
			return ans;
		}
		else return ans+dfs(u<<1|1,A-(m>>1),D,H-1);
	}
	inline ll solve(re ll A,re ll D){
		ll ans=0;
		for(re int i=0;i<k;i++)
		for(re int j=1;j<=D;j++)
			f[i][j]=g[i][j]=h[i][j]=o[i][j]=0;
		f[0][1]=g[0][1]=h[0][1]=o[0][1]=1;
		for(re int i=1;i<k;i++)
		for(re int j=1;j<=D;j++){
			ll m=(1ll<<(i+1))-1;
			if(j>m) break;
			f[i][j]+=f[i-1][j]+g[i-1][j];
			g[i][j]+=(g[i-1][j]<<1);
			h[i][j]+=h[i-1][j]-o[i-1][j];
			ll to=0;
			if(j>(m>>1)) to=j-(m>>1);
			else to=D-((m>>1)-j)%D;
			if(to<=(m>>1)){
				f[i][j]+=f[i-1][to]+(g[i-1][to]<<1);
				g[i][j]+=(g[i-1][to]<<1);
				h[i][j]+=h[i-1][to];
			}
			if((m-j)%D==0){
				f[i][j]+=1,g[i][j]+=1,h[i][j]+=1,o[i][j]=1;
			}
		}
		ll u=1,H=k-1,now=0,nA=A;
		for(re int i=k-1;i>=2;i--){
			now+=(1ll<<i);
			if(now>=A&&(now-A)%D==0) ans+=(u<<1|1);
			u=u<<1|1;
		}
		u=1;
		while(H){
			ll x=(1ll<<H)-1;
			if(nA<=x){
				ans+=dfs(u<<1,nA,D,H-1);
				u=u<<1|1;
				nA=D-(x+1-nA)%D,H--;
				while(H>0){
					x>>=1;
					if(nA<=x){
						ll s=(u<<1);
						ll sum=f[H-1][nA];
						sum+=g[H-1][nA]*(s-1);
						sum-=h[H-1][nA];
						if(o[H-1][nA]) sum++;
						ans+=sum/2;
						nA=D-(x+1-nA)%D;
					}
					else{
						nA-=x+1;
						if(!nA) nA=D;
					}
					H--,u=u<<1|1;
				}
				break;
			}
			nA-=x+1,H--,u=u<<1|1;
			if(!nA) nA=D;
		}
		return ans;
	}
}
inline ll solve(re ll A,re ll D){
	if(A>n) return 0;
	if(D>=B) return DHx::solve(A,D); // D>=B
	else return DHy::solve(A,D);     // D<B
}
int main(){
	k=read();q=read();n=(1ll<<k)-3;
	while(q--){
		ll A,D,M; A=read();D=read();M=read();
		printf("%lld\n",solve(A,D)-solve(A+M*D,D));
	}
	return 0;
}
```
::::
