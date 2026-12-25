Ynoi Easy Round 2022 咋放了两道模板题啊。

***

既然是本质不同逆序对，不难想到 [P7448](https://www.luogu.com.cn/problem/P7448)。相似的，记录每一种数 $x$ 最先和最后出现位置 $l,r$，整个序列的本质不同逆序对数，就是对每个 $x$ 在 $(l,x)$ 上放个点，对 $(r,x-1)$ 做前缀二维数点。

离线带修，于是 CDQ 维护修改。具体的，每个值开个 set 记录位置，若发生最先或最后出现位置变化，就修改二维平面上的对应点。注意删除旧值影响和添加新值影响应设置不同的时间戳，不然可能有问题。

```cpp
/*

		2026.1.10

  * Happy Zenith Noises *

*/
#include<bits/stdc++.h>
#define fi first
#define se second
#define pb push_back
#define RG register
using namespace std;
typedef pair<int,int>P;
typedef pair<int,P>PP;
typedef long long ll;
const int MAXN=100005;
int n,m,a[MAXN],fr[MAXN],ed[MAXN];
ll ans[2*MAXN];
set<int>st[MAXN];
int nb,nc,t;
struct node{
	int x,y,t;bool op,tp;
}b[MAXN*10],c[MAXN*10],d[MAXN*10];
struct BIT{
	int c[MAXN];
	void init(){memset(c,0,sizeof(c));}
	void add(int x,int t){for(;x<MAXN;x+=(x&-x))c[x]+=t;}
	int ask(int x){int ans=0;for(;x;x-=(x&-x))ans+=c[x];return ans;}
}tr;
int gtfr(int x){return (st[x].empty()?n+1:(*st[x].begin()));}
int gted(int x){return (st[x].empty()?0:(*prev(st[x].end())));}
void delf(int x,int y){
	if(y==n+1)return ;
	b[++nb]=node{y,x,t,0,0};
	c[++nc]=node{y,x,t,0,1};
}
void addf(int x,int y){
	if(y==n+1)return ;
	b[++nb]=node{y,x,t,1,0};
	c[++nc]=node{y,x,t,1,1};
}
void deld(int x,int y){
	if(y==0)return ;
	b[++nb]=node{y,x,t,0,1};
	c[++nc]=node{y,x,t,0,0};
}
void addd(int x,int y){
	if(y==0)return ;
	b[++nb]=node{y,x,t,1,1};
	c[++nc]=node{y,x,t,1,0};
}
void add(int x,int y){
	if(a[x]==y)return ;
	int ty=a[x];a[x]=y;
	st[ty].erase(x);st[y].insert(x);
	if(fr[ty]!=gtfr(ty))delf(ty,fr[ty]),addf(ty,gtfr(ty)),fr[ty]=gtfr(ty);
	if(ed[ty]!=gted(ty))deld(ty,ed[ty]),addd(ty,gted(ty)),ed[ty]=gted(ty);
	t++;
	if(fr[y]!=gtfr(y))delf(y,fr[y]),addf(y,gtfr(y)),fr[y]=gtfr(y);
	if(ed[y]!=gted(y))deld(y,ed[y]),addd(y,gted(y)),ed[y]=gted(y);
}
bool cmp(node x,node y){if(x.t!=y.t)return x.t<y.t;return x.tp>y.tp;}
void solveb(int l,int r){
	if(l>=r)return ;
	int mid=(l+r)>>1;
	solveb(l,mid);solveb(mid+1,r);
	int tl=l,tr=mid+1;
	for(int i=l;i<=r;i++){
		if(tr==r+1||tl<=mid&&b[tl].x>=b[tr].x){
			if(b[tl].tp)::tr.add(b[tl].y,(b[tl].op?1:-1));
			d[i]=b[tl];tl++;
		}
		else{
			if(!b[tr].tp)ans[b[tr].t]+=(b[tr].op?1:-1)*::tr.ask(b[tr].y-1);
			d[i]=b[tr];tr++;
		}
	}
	for(int i=l;i<=mid;i++)if(b[i].tp)::tr.add(b[i].y,-(b[i].op?1:-1));
	for(int i=l;i<=r;i++)b[i]=d[i];
}
void solvec(int l,int r){
	if(l>=r)return ;
	int mid=(l+r)>>1;
	solvec(l,mid);solvec(mid+1,r);
	int tl=l,tr=mid+1;
	for(int i=l;i<=r;i++){
		if(tr==r+1||tl<=mid&&c[tl].x<=c[tr].x){
			if(c[tl].tp)::tr.add(c[tl].y,(c[tl].op?1:-1));
			d[i]=c[tl];tl++;
		}
		else{
			if(!c[tr].tp)ans[c[tr].t]+=(c[tr].op?1:-1)*(::tr.ask(MAXN-1)-::tr.ask(c[tr].y));
			d[i]=c[tr];tr++;
		}
	}
	for(int i=l;i<=mid;i++)if(c[i].tp)::tr.add(c[i].y,-(c[i].op?1:-1));
	for(int i=l;i<=r;i++)c[i]=d[i];
}
signed main(){
	ios::sync_with_stdio(0);cin.tie(0),cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;i++)fr[i]=n+1,ed[i]=0;
	for(int i=1;i<=n;i++)cin>>a[i],st[a[i]].insert(i),fr[a[i]]=min(fr[a[i]],i),ed[a[i]]=max(ed[a[i]],i);
	for(int i=1;i<=n;i++)if(ed[i])b[++nb]=node{ed[i],i,0,1,1},c[++nc]=node{fr[i],i,0,1,1};
	for(int i=1;i<=n;i++){
		if(i==fr[a[i]])tr.add(a[i],1);
		if(i==ed[a[i]])ans[0]+=tr.ask(MAXN-1)-tr.ask(a[i]);
	}
	tr.init();
	cin>>m;
	for(int i=1,x,y;i<=m;i++)t=i*2-1,cin>>x>>y,add(x,y);
	sort(b+1,b+1+nb,cmp);sort(c+1,c+1+nc,cmp);
	solveb(1,nb);solvec(1,nc); 
	cout<<ans[0]<<"\n";ll s=ans[0];
	for(int i=1;i<=2*m;i+=2)s+=ans[i]+ans[i+1],cout<<s<<"\n";
	return 0;
}
```
