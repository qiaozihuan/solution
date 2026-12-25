# P15098 题解

前置知识：Kruskal 重构树、带修莫队（或者任何能过带修莫队模板题的东西）

先考虑对于一个询问可达的范围是怎样的，先将点权转成边权（形如 $val_{x\to y}=\max(v_x,v_y)$），涉及“只经过权不大于阈值的边”这样的问题，考虑套路地使用 Kruskal 重构树。

由重构树性质可知可达的点在重构树上是一棵子树的所有叶子，此时问题相当于子树数颜色带单点修改，再使用 dfs 序拍平成序列问题；单点修改区间数颜色是典题，使用能过带修莫队板子的东西维护即可。此处使用 CDQ 分治，时间复杂度 $O(q \log^2 q)$，空间复杂度 $O(q)$。

本题中 CDQ 的操作次数最大为 $7\times 10^5$ 左右，注意开大数组，另外孩子们不要乱用连续赋值。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int maxn=1e5+5,maxm=7e5+5;
int h,w,q,n,op,x,y,z,fa[maxn],m,v[maxn],b[maxn],val[maxn],c[maxn],idx,f[25][maxn],ls[maxn],rs[maxn],l[maxn],r[maxn],ord[maxn],dfn,cnt,ans[maxm];
set <int> st[maxn];
bool vis[maxn];
struct edge{int x,y,z;}e[maxn];
struct node{int tm,x,y,cnt,ans,typ,id;}a[maxm];
int id(int x,int y){return (x-1)*w+y;}
bool cmp(edge u,edge v){return u.z<v.z;}
bool cmpx(node a,node b){
	if(a.x!=b.x) return a.x<b.x;
	else return a.y<b.y;
}bool cmpt(node a,node b){return a.tm<b.tm;}
int gf(int x){return (fa[x]==x ? x : fa[x]=gf(fa[x]));}
void dfs(int now){
	l[now]=++dfn,ord[dfn]=now;
	if(ls[now]) dfs(ls[now]);
	if(rs[now]) dfs(rs[now]);
	r[now]=dfn;
}int lowbit(int x){return x & (-x);}
void add(int x,int y){for(;x<=n+5;x+=lowbit(x)) c[x]+=y;}
long long ask(int x){
	long long ret=0;
	for(;x;x-=lowbit(x)) ret+=c[x];
	return ret;
}void cdq(int l,int r){
	if(l==r) return ;
	int mid=(l+r)/2;
	cdq(l,mid);
	cdq(mid+1,r);
	sort(a+l,a+mid+1,cmpx);
	sort(a+mid+1,a+r+1,cmpx);
	int i=l,j=mid+1;
	while(j<=r){
		while(i<=mid && a[i].x<=a[j].x){
			if(a[i].typ==0) add(a[i].y,a[i].cnt);
			i++;
		}if(a[j].typ==1) a[j].ans+=ask(a[j].y);
		j++;
	}while(i>l){
		i--;
		if(a[i].typ==0) add(a[i].y,-a[i].cnt);
	}
}signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin >> h >> w >> q ;
	n=h*w;
	for(int i=0;i<=5e4;i++) st[i].insert(0);
	for(int i=1;i<=n;i++) cin >> v[i] ;
	for(int i=1;i<=n;i++) cin >> b[i] ;
	for(int i=1;i<=2*n;i++) fa[i]=i;
	for(int i=1;i<=h;i++){
		for(int j=1;j<=w;j++){
			if(i!=1) e[++m]={id(i,j),id(i-1,j),max(v[id(i,j)],v[id(i-1,j)])};//转化边权
			if(j!=1) e[++m]={id(i,j),id(i,j-1),max(v[id(i,j)],v[id(i,j-1)])};
		}
	}sort(e+1,e+m+1,cmp);
	for(int i=1;i<=m;i++) if(gf(e[i].x)!=gf(e[i].y)) ++n,val[n]=e[i].z,ls[n]=gf(e[i].x),rs[n]=gf(e[i].y),f[0][ls[n]]=f[0][rs[n]]=fa[ls[n]]=fa[rs[n]]=n;//建树
	dfs(n);
	for(int i=1;i<=20;i++) for(int j=1;j<=n;j++) f[i][j]=f[i-1][f[i-1][j]];
	for(int i=1;i<=n;i++) ++cnt,a[cnt]={cnt,i,*--st[b[ord[i]]].end()+1,1,0,0,0},st[b[ord[i]]].insert(i);
	memset(ans,-1,sizeof(ans));
	for(int i=1;i<=q;i++){//以下为 P1903 【模板】带修莫队
		cin >> op >> y >> x >> z ;
		idx=id(x,y);
		if(op==2){
			if(z<v[idx]){
				ans[i]=0;
				continue;
			}for(int i=20;i>=0;i--) if(f[i][idx] && val[f[i][idx]]<=z) idx=f[i][idx];
			if(idx<=n/2+1) vis[i]=1;
			x=l[idx],y=r[idx];
			++cnt,a[cnt]={cnt,y,x,0,0,1,i};
			++cnt,a[cnt]={cnt,x-1,x,0,0,1,i};
		}else{
			x=l[idx],y=z;
			++cnt,a[cnt]={cnt,x,*--st[b[idx]].lower_bound(x)+1,-1,0,0,0},++cnt,a[cnt]={cnt,x,*--st[y].lower_bound(x)+1,1,0,0,0};
			if(st[b[idx]].upper_bound(x)!=st[b[idx]].end()) ++cnt,a[cnt]={cnt,*st[b[idx]].upper_bound(x),x+1,-1,0,0,0},++cnt,a[cnt]={cnt,*st[b[idx]].upper_bound(x),*--st[b[idx]].lower_bound(x)+1,1,0,0,0};
			if(st[y].upper_bound(x)!=st[y].end()) ++cnt,a[cnt]={cnt,*st[y].upper_bound(x),x+1,1,0,0,0},++cnt,a[cnt]={cnt,*st[y].upper_bound(x),*--st[y].lower_bound(x)+1,-1,0,0,0};
			st[b[idx]].erase(x),st[y].insert(x),b[idx]=y;
		}
	}cdq(1,cnt);
	sort(a+1,a+cnt+1,cmpt);
	for(int i=1;i<=cnt;i++) if(a[i].typ==1) ans[a[i].id]=a[i].ans-a[i+1].ans-1,i++;
	for(int i=1;i<=q;i++) if(ans[i]!=-1) cout << ans[i]+vis[i] << "\n" ;
	return 0;
}
```
