~~听说可以用拟阵证明下凸性。~~

感性理解一下发现有下凸性，考虑 wqs 二分。

我们将所有 $s$ 的出度 $+\Delta$ （可以为负数），然后跑 kruskal，时间复杂度大致是 $O(m\log m\log V)$ 的，无法接受。

我们发现优化并查集后瓶颈在于排序，我们就将 $s$ 的所有出边在一开始就排序，加上 $\Delta$ 后顺序不变，归并即可，最后减回去即可，记得归并时尽量将 $s$ 出边靠前。

时间复杂度 $O(m\log V)$，可以通过。

注意判掉无解的情况，就是 $\Delta=\infty$ 时选出了 $>k$ 条边或 $\Delta=-\infty$ 时选出了 $<k$ 条。

注意数据可以构造 $\Delta-1$ 时选出 $k+1$ 条边，$\Delta$ 时选出 $k-1$ 条边，这时由于下凸，$k+1$ 条边的方案一定和 $k$ 条边的方案一样，只是差了几条相等的边，直接统计即可，注意不要多减 $\Delta$。

```cpp
#include<bits/stdc++.h>
using namespace std;
// #pragma GCC optimize(1)
// #pragma GCC optimize(2)
// #pragma GCC optimize(3,"Ofast")
#define int long long
#define y0 Y0
#define y1 Y1
#define debug(...) fprintf(stderr,__VA_ARGS__)
#define min(a,b) (a<b?a:b) 
#define max(a,b) (a>b?a:b)
#define P pair<int,int>
#define x first
#define y second
#define modd(x) (((x)%mod+mod)%mod) 
#define rd read()
#define lowbit(x) ((x)&(-x))
#define abs(x) ((x)<0?-(x):(x))
#define submod(x,y,mod) (((x-=y)<0)&&(x+=mod))
#define addmod(x,y,mod) (((x+=y)>=mod)&&(x-=mod))
mt19937 rnd(time(0));
char buf[(1<<21)+10],*p1=buf,*p2=buf,obuf[(1<<21)+10],*O=obuf;
#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++)
#define putchar(x) (O-obuf<(1<<21)?*O++=(x):(fwrite(obuf,1,1<<21,stdout),O=obuf,*O++=(x)))
inline int read(int u=0, char c=getchar(), bool f=false){
	for(;!isdigit(c);c=getchar()) f|=c=='-';
	for(;isdigit(c);c=getchar()) u=(u<<1)+(u<<3)+(c^'0');
	return f?-u:u;
}
inline void wt(int x){
	if(x<0) x=-x,putchar('-');
	if(x>9) wt(x/10);
	putchar((x%10)^'0');
}
inline void wt(int x,char k){wt(x),putchar(k);}
const int inf=~0U>>1,linf=~0ULL>>1;
const int mod=998244353,g=3,gi=332748118;
const int N=5e4+10,M=5e5+10;
int n,m,s,k,cnt1,cnt2,f[N],sz[N];
struct node{
	int u,v,w;
	bool operator<(const node v)const{return w<v.w;}
}a[M<<1],b[M<<1],c[M<<1];
int find(int x){return f[x]==x?x:f[x]=find(f[x]);}
void merge(int x,int y){
	x=find(x),y=find(y);
	if(x==y) return ;
	if(sz[x]<sz[y]) swap(x,y);
	sz[x]+=sz[y],f[y]=x,sz[y]=0;
}
P check(int x){
	for(int i=1;i<=n;i++) f[i]=i,sz[i]=1;
	int tot1=1,tot2=1;
	for(int i=1;i<=m;i++)
		if(c[tot2].w+x<=b[tot1].w) a[i]=c[tot2++],a[i].w+=x;
		else a[i]=b[tot1++];
	int cnt=0,sum=0,ct=0;
	for(int i=1;i<=m;i++){
		if(find(a[i].u)==find(a[i].v)) continue;
		merge(a[i].u,a[i].v);sum+=a[i].w;cnt+=(a[i].u==s||a[i].v==s);
		if(++ct==n-1) break;
	}
	return {cnt,sum};
}
main(){
	//freopen("wind.in","r",stdin);
	//freopen("wind.out","w",stdout);
	n=rd,m=rd,s=rd,k=rd;
	for(int i=1;i<=m;i++){
		int u=rd,v=rd,w=rd;
		if(u==s||v==s) c[++cnt2]={u,v,w};
		else b[++cnt1]={u,v,w};
	}b[cnt1+1].w=c[cnt2+1].w=1e18;
	sort(b+1,b+cnt1+1);sort(c+1,c+cnt2+1);
	int l=-1e9,r=1e9;
	while(l<r-1){
		int mid=l+r>>1;
		if(check(mid).x>=k) l=mid;
		else r=mid;
	}
	if(check(-1e9).x<k||check(1e9).x>k) return puts("Impossible"),0;
	wt(check(l).y-k*l,'\n');
	fwrite(obuf,1,O-obuf,stdout);
	return 0;
}
```
