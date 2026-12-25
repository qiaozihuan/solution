## 题目大意

有 $n$ 个区间，每个区间带权,在每个单位段时间可以得到一个覆盖其的区间的权值，但每个区间只能被选择一次，求获得最大权值。

## 题目分析

显然，把区间和时间段当成点，然后由区间向其包含的时间段连边，这就成了二分图最大带权匹配的裸题。但边数高达 $O(n^2)$，无法接受。注意到每次连边都是时间段的一段连续区间，可以用线段树优化建边，边数复杂度降为 $O(n\log n)$。跑费用流即可。

```cpp
#include<bits/stdc++.h>
#define ll long long
#define L (x<<1)
#define R (x<<1|1)
#define mid (l+r>>1)
#define lc L,l,mid
#define rc R,mid+1,r
#define Root 1,1,n
#define OK l>=Ll&&r<=Rr
#define rep(x,y,z) for(int x=(y);x<=(z);x++)
#define per(x,y,z) for(int x=(y);x>=(z);x--)
#define pb push_back
#define ull unsigned ll
#define e(x) for(int i=h[x],y=to[i];i;i=nxt[i],y=to[i])
#define E(x) for(auto y:p[x])
#define Pi pair<int,int>
#define ui unsigned ll
inline int read(){int s=0,w=1;char c=getchar();while(c<48||c>57) {if(c=='-') w=-1;c=getchar();}while(c>=48&&c<=57)s=(s<<1)+(s<<3)+c-48,c=getchar();return s*w;}
inline void pf(int x){if(x<0) putchar('-'),x=-x;if(x>9)pf(x/10);putchar(x%10+48);}
const int N =6e4+5,M=1e7+5,inf=(1LL<<31)-1;
const ll llf=1e18,mod=1e9+7,bas=131;
const ui base=13331;
const double eps=1e-9;
using namespace std;
int m,n,cst,s,t,h[N],nxt[M],to[M],d[N],cnt=1,pre[N],c[M],w[M],dis[N],ans;
bool vis[N];
inline void add(int a,int b,int C,int cost){
	to[++cnt]=b,nxt[cnt]=h[a],h[a]=cnt,w[cnt]=C,c[cnt]=cost;
	to[++cnt]=a,nxt[cnt]=h[b],h[b]=cnt,w[cnt]=0,c[cnt]=-cost;
}
inline bool spfa(){
	for(int i=0;i<=t;i++)dis[i]=1000000000,vis[i]=0;
	dis[t]=0,vis[t]=1;
	deque<int>q;
	q.push_back(t);
	while(!q.empty()){
		int x=q.front();q.pop_front();
		for(int i=h[x];i;i=nxt[i]){
			int y=to[i];
			if(w[i^1]&&dis[y]>dis[x]-c[i]){
				dis[y]=dis[x]-c[i];
				if(!vis[y]){
					vis[y]=1;
					if(!q.empty()&&dis[y]<dis[q.front()])q.push_front(y);else q.push_back(y);
				}
			}
		}
		vis[x]=0;
	}
	return dis[s]^1000000000;
}
inline int dfs(int x,int lim){
	vis[x]=1;
	if(x==t)return lim;
	int k,tmp=0;
	for(int i=h[x];i;i=nxt[i]){
		int y=to[i];
		if(!vis[y]&&w[i]&&dis[x]-c[i]==dis[y]){
			k=dfs(y,min(w[i],lim-tmp));
			if(k)cst+=k*c[i],w[i]-=k,w[i^1]+=k,tmp+=k;
			if(tmp==lim)break;
		}
	}
	return tmp;
}
inline void build(int x,int l,int r){
	if(l==r)return add(x,t,1,0),void();
	build(lc),build(rc),add(x,L,inf,0),add(x,R,inf,0);
}
inline void modify(int x,int l,int r,int Ll,int Rr,int fr){
	if(OK)return add(fr,x,1,0),void();
	if(Ll<=mid&&Rr>=l)modify(lc,Ll,Rr,fr);
	if(Ll<=r&&Rr>mid)modify(rc,Ll,Rr,fr);
}
int tot,sum;
int main(){
	n=read(),s=0,t=25000+1,tot=20000;
	for(int i=1,l,r,k;i<=n;i++)l=read(),r=read()-1,k=read(),tot++,modify(1,1,5000,l,r,tot),add(s,tot,1,-k);
	build(1,1,5000);
	while(spfa())ans+=dfs(s,inf);
	pf(-cst);
	return 0;
}
```
