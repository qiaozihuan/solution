一个目前最优解的权值树状数组做法。

首先发现贡献可以对每个数字分开来考虑。

要求包含一个数字的区间数量，直接容斥成总方案数减去不包含的方案数。

$ans_i=\prod \frac{len \times (len-1)}{2}- \prod w_{i,j}$

其中 $w_{i,j}$ 表示第 $j$ 行不包含第 $i$ 个数字的方案数。

假如第 $j$ 行的第 $k$ 个数字由非数字 $i$ 变为数字 $i$，且 $k$ 前的第一个数字 $i$ 位置为 $u$，$k$ 后的第一个数字 $i$ 位置为 $v$，则有 $w_{i,j} \leftarrow  w_{i,j} -(v-k) \times (k-u)$，删去数字 $i$ 则相反。

于是对于每个 $i$ 执行与数字 $i$ 有关的每一个操作，利用权值树状数组可以简单维护前后为 $i$ 的第一个位置。

写代码时需要对数字和数字出现位置进行两次离散化。

数据可能出现 $w_{i,j}=0$ 的情况，可以维护一个变量表示 $\prod w_{i,j} $ 乘了几次 $0$。

```cpp
#include<bits/stdc++.h>
#define ri register int
#define L(x) lower_bound(A+1,A+1+cn,x)-A
using namespace std;
#define getchar()(p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++)
char buf[1<<21],*p1=buf,*p2=buf;
inline int rd(){
    char c=getchar();int x=0;
    for(;!isdigit(c);c=getchar());
    for(;isdigit(c);c=getchar())x=(x<<1)+(x<<3)+(c^48);
    return x;
}
typedef long long LL;
const int N=300005,p=19260817;
int n,m,x[N],y[N],z[N],cn,cnt,s[N],q[N],tr[N],A[N],f[N];LL w[N],W,WW,nw=1;
struct nd{int x,u,y,z;};pair<int,int>a[N];
vector<nd>g[N];vector<int>vc[N];
inline LL qp(LL x,int y){LL z=1;for(;y;y>>=1,x=x*x%p)if(y&1)z=z*x%p;return z;}
inline void add(int x,int y){for(;x<=cnt;x+=x&-x)tr[x]+=y;}
inline int qr(int x){ri y=0;for(;x;x-=x&-x)y+=tr[x];return y;}
inline int ask(int x){
	ri u=0,v=0,p=0,q=0;
	for(ri i=18;i>=0;--i)
	if((u=p+(1<<i))<=cnt&&(v=q+tr[u])<x)p=u,q=v;
	return p+1;
}
signed main(){
	n=rd();m=rd();
	for(ri i=1;i<=n;++i)s[i]=rd();
	for(ri i=1;i<=n;++i)for(ri j=1;j<=s[i];++j)vc[i].push_back(A[++cn]=rd());
	for(ri i=1;i<=m;++i)x[i]=rd(),y[i]=rd(),A[++cn]=z[i]=rd();
	sort(A+1,A+1+cn);cn=unique(A+1,A+1+cn)-A-1;
	for(ri i=1,x;i<=n;++i)for(ri j=1;j<=s[i];++j)
	{g[L(vc[i][j-1])].push_back((nd){i,j,0,1});}
	for(ri i=1;i<=m;++i)if(vc[x[i]][y[i]-1]!=z[i]){
		g[L(vc[x[i]][y[i]-1])].push_back((nd){x[i],y[i],i,0});
		g[L(z[i])].push_back((nd){x[i],y[i],i,1});
		vc[x[i]][y[i]-1]=z[i];
	}
	for(ri i=1;i<=n;++i)for(ri j=1;j<=s[i];++j)
	g[L(vc[i][j-1])].push_back((nd){i,j,m+1,0});
	for(ri i=1;i<=n;++i)w[i]=1ll*s[i]*(s[i]+1)/2%p,nw=nw*w[i]%p;
	for(ri i=1;i<=cn;++i){
		cnt=0;for(auto j:g[i])a[++cnt]={j.x,j.u};
		sort(a+1,a+1+cnt);cnt=unique(a+1,a+1+cnt)-a-1;
		ri zs=0,ZS=0,X,CN=0;W=nw;
		for(auto j:g[i])if(j.z){
			X=j.x;ri J=lower_bound(a+1,a+1+cnt,make_pair(X,j.u))-a;
			ri A=qr(J),AA=0;if(A)AA=ask(A);
			if(!AA||a[AA].first!=X)AA=0;else AA=a[AA].second;
			ri B=CN,BB=0;if(B!=A)BB=ask(A+1);
			if(!BB||a[BB].first!=X)BB=s[X]+1;else BB=a[BB].second;
			WW=W;zs=ZS;
			if(!w[X])--zs;else WW=WW*qp(w[X],p-2)%p;
			w[X]+=p-(j.u-AA)*(BB-j.u)%p;if(w[X]>=p)w[X]-=p;
			if(!w[X])++zs;else WW=WW*w[X]%p;
			(f[j.y]+=(ZS?0:W)+p-(zs?0:WW))%=p;W=WW;ZS=zs;add(J,1);++CN;
		}else{
			X=j.x;ri J=lower_bound(a+1,a+1+cnt,make_pair(X,j.u))-a;add(J,-1);--CN;
			ri A=qr(J),AA=0;if(A)AA=ask(A);
			if(!AA||a[AA].first!=X)AA=0;else AA=a[AA].second;
			ri B=CN,BB=0;if(B!=A)BB=ask(A+1);
			if(!BB||a[BB].first!=X)BB=s[X]+1;else BB=a[BB].second;
			WW=W;zs=ZS;
			if(!w[X])--zs;else WW=W*qp(w[X],p-2)%p;
			w[X]+=(j.u-AA)*(BB-j.u)%p;if(w[X]>=p)w[X]-=p;
			if(!w[X])++zs;else WW=WW*w[X]%p;
			(f[j.y]+=(ZS?0:W)+p-(zs?0:WW))%=p;W=WW;ZS=zs;
		}
	}
	for(ri i=0;i<=m;++i){
		if(i){f[i]+=f[i-1];if(f[i]>=p)f[i]-=p;}
		printf("%d\n",f[i]);
	}
	return 0;
}
