套路题。

要求的东西很丑，我们来观察一下这个式子，发现每次分子上的 $sum(i-1)!$ 会和分母上 $(sum(i)-a_i)!$ 抵消，稍微化一下就是让我们求 $\frac{sum!}{\prod_{i=l}^r a_i!}$。关键是求 $sum$ 和 $\prod a_i!$。

区间所有 $x$ 赋值为 $y$ 的操作很难搞，考虑分块，对于每个块来说，操作转化为全局 $x\leftarrow y$ 或者前后缀操作。注意到任意时刻任意相同元素完全等价。因为数值时刻变化，因此维护的信息不能忽略时间而建立在数值上，但是下标集合是不断合并的。设 $fa_i$ 为下标为 $i$ 的数此时应与下标为 $fa_i$ 的数相同，这个容易用并查集维护。对于前后缀操作，暴力推平重建，关键在于快速找到每个位置的真实值，也可以利用 $fa$ 并查集找到。实现时需要构造双射集 $val_i$ 和 $it_i$ 表示此刻数值为 $val$ 的代表元下标为 $i$ 以及此刻下标为 $i$ 的真实值。这两个容易确定地 $O(1)$ 维护。

剩下的就简单了，因为操作与块序无关，直接离线下来逐块处理，每次对块的全局操作额外维护 $sz_i$ 即可，离散操作直接推平重构，这些过程中动态维护区间和与区间阶乘积即可。

小问题是撤销和加入块全局阶乘贡献的时候，要算一些阶乘的次幂，可以直接快速幂做单次 $O(\log B)$ 这样空间是线性的，时间大约 $O(3q\sqrt n)$；也可以预处理，对于所有阶乘处理 $[1,\sqrt B]$ 以及 $[k\sqrt B]$ 的值，这样单次查询 $O(1)$，预处理时空复杂度 $O(n\sqrt B)$，总共 $O(q\sqrt n)$。两种实现都很优秀且常数很小，目前都是最优解。

代码放个理论更优的第二种实现吧。

```cpp
#include <cstdio>
#include <cstring>
#include <algorithm>
#define int long long
#define mod 998244353
#define B 400
using namespace std;

int n,V,q;
int a[100005];
int bl[100005];
int lf[100005];
int rt[100005];
int inv[100005];
int infac[100005];
int fac[100000005];
int ans[100005];
int sum[100005];
int mf[100005][21];
int mff[100005][21];
int mg[100005][21];
int mgg[100005][21];
struct node{int op,l,r,x,y;}b[100005];

inline void in(int &n){
	n=0;
	char c=getchar();
	while(c<'0' || c>'9') c=getchar();
	while(c>='0'&&c<='9') n=n*10+c-'0',c=getchar();
	return ;
}

inline int calc1(int x,int k){return mf[x][k%20]*mff[x][k/20]%mod;}

inline int calc2(int x,int k){return mg[x][k%20]*mgg[x][k/20]%mod;}

int it[100005];
int fa[100005];
int vl[100005];
int sz[100005];
inline int Find(int x){return fa[x]==x?x:fa[x]=Find(fa[x]);}

inline void rebuild(int L,int R,int &s,int &c){
	s=0,c=1;
	for(int i=L;i<=R;i++){
		s+=a[i];
		c=c*infac[a[i]]%mod;
		if(vl[a[i]]) fa[i]=vl[a[i]];
		else fa[i]=vl[a[i]]=i,it[i]=a[i];
		sz[Find(i)]++;
	}
	return ;
}

inline void solve(int L,int R){
	int s=0,c=1;
	for(int i=1;i<=V;i++) vl[i]=0;
	for(int i=1;i<=n;i++) sz[i]=fa[i]=it[i]=0;
	rebuild(L,R,s,c);
	for(int i=1;i<=q;i++){
		if(b[i].l>R||b[i].r<L) continue;
		if(b[i].op==1){
			int x=b[i].x,y=b[i].y;
			if(x==y) continue;
			if(b[i].l<=L&&b[i].r>=R){
				if(!vl[x]) continue;
				int u=vl[x];
				s+=(y-x)*sz[u];
				c=c*calc1(x,sz[u])%mod*calc2(y,sz[u])%mod;
				if(vl[y]) fa[vl[x]]=vl[y],sz[vl[y]]+=sz[vl[x]],sz[vl[x]]=0,it[vl[x]]=0;
				else vl[y]=vl[x],it[vl[y]]=y;
				vl[x]=0;
			}
			else{
				int l=max(L,b[i].l),r=min(R,b[i].r);
				for(int j=L;j<=R;j++) a[j]=it[Find(j)];
				for(int j=l;j<=r;j++) if(a[j]==x) a[j]=y;
				for(int j=L;j<=R;j++) vl[it[j]]=0;
				for(int j=L;j<=R;j++) it[j]=fa[j]=sz[j]=0;
				rebuild(L,R,s,c);
			}
		}
		else{
			if(b[i].l<=L&&b[i].r>=R){
				sum[i]+=s;
				ans[i]=ans[i]*c%mod;
				continue;
			}
			else{
				int ss=0,cc=1;
				int l=max(L,b[i].l),r=min(R,b[i].r);
				for(int j=l;j<=r;j++){
					ss+=it[Find(j)];
					cc=cc*infac[it[Find(j)]]%mod;
				}
				sum[i]+=ss;
				ans[i]=ans[i]*cc%mod;
			}
		}
	}
	return ;
}

signed main(){
	in(n),in(q);
	for(int i=1;i<=n;i++) in(a[i]),V=max(V,a[i]);
	for(int i=1;i<=n;i++) bl[i]=(i+B-1)/B;
	for(int i=1;i<=n;i++) rt[bl[i]]=i;
	for(int i=n;i>=1;i--) lf[bl[i]]=i;
	fac[0]=fac[1]=infac[0]=infac[1]=inv[1]=1;
	for(int i=2;i<=10000000;i++) fac[i]=fac[i-1]*i%mod;
	for(int i=2;i<=100000;i++) inv[i]=(mod-mod/i)*inv[mod%i]%mod,infac[i]=infac[i-1]*inv[i]%mod;
	for(int i=0;i<=100000;i++) mf[i][0]=mg[i][0]=mff[i][0]=mgg[i][0]=1;
	for(int i=0;i<=100000;i++){
		for(int j=1;j<=20;j++) mf[i][j]=mf[i][j-1]*fac[i]%mod,mg[i][j]=mg[i][j-1]*infac[i]%mod;
		for(int j=1;j<=20;j++) mff[i][j]=mff[i][j-1]*mf[i][20]%mod,mgg[i][j]=mgg[i][j-1]*mg[i][20]%mod;
	}
	for(int i=1;i<=q;i++){
		in(b[i].op);
		if(b[i].op==1) in(b[i].l),in(b[i].r),in(b[i].x),in(b[i].y);
		else in(b[i].l),in(b[i].r),ans[i]=1;
		V=max({V,b[i].x,b[i].y});
	}
	for(int i=1;i<=bl[n];i++) solve(lf[i],rt[i]);
	for(int i=1;i<=q;i++) if(b[i].op==2) printf("%lld\n",fac[sum[i]]*ans[i]%mod);

	return 0;
}
```
