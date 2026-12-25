7k 邀您来爽（放到 loj 格式化一下变 11k 了）。猪国杀也才 6k 啊。

可能是因为我的实现比较垃圾的原因吧。我看到很多实现都是 4k 左右的。

首先对于第一问，我们考虑使用两个 `multiset` 维护坐标和颜色两维，对于一次询问，我们考虑直接在上面二分然后找到它对应方向上的第一个点，我们就能判断它们的颜色是否相同了。

难点主要在第二问。

我们称能消除两个相同颜色的坐标为关键点。

```
x o o
o o o
o o x
```
`x` 表示棋子，其他表示空位。此时的关键点就是 $(1,3)$ 与 $(3,1)$。

这个时候你可能认为关键点必然存在“一对”。但是有这样的情况：

```
x o o o x
```

这个时候，中间的一段区间都是关键点。

我们考虑把关键点分成三类，第一类是形如“一对”出现的，第二类是形如在同一行的区间的，第三类是形如在同一列的区间的。

对于第二类和第三类的维护其实很简单，怎么维护都可以。主要是考虑第一类要怎么维护。

我们考虑一个拓扑的拓展顺序。我们先拿关键点以及关键点到颜色相同的点的路径没有其他棋子的点放到队列里，然后按照拓扑排序的顺序拓展即可。

考虑我们是如何拓扑的。我们考虑把要删除的点放到队列里，然后考虑删除一个点会产生什么影响。

删除一个点，会使得它左边的关键点往右拓展，右边往左，上面往下，下面往上。这种结构我们显然可以想到，我们对于从左向右，从上到下分别维护一个链表，然后每次只要把有影响的点重新算一遍是否能被消除即可。

洛谷上是不用记方案的，但是记方案也很简单，在删点的时候顺便记一下就好了。

```cpp
#include<set>
#include<map>
#include<vector>
#include<cstdio>
#include<iostream>
#include<algorithm>
#define pb push_back
using namespace std;
const int maxn=5e5+5;
int r,c,n,m,cnt;
char s1[5],s2[5];
struct sortx{
	int x,y,col;
	friend bool operator < (sortx x,sortx y){
		return x.x<y.x;
	}
	sortx(){}
	sortx(int _x,int _y,int _col):
		x(_x),y(_y),col(_col){}
};
struct sorty{
	int x,y,col;
	friend bool operator < (sorty x,sorty y){
		return x.y<y.y;
	}
	sorty(){}
	sorty(int _x,int _y,int _col):
		x(_x),y(_y),col(_col){}
};
struct node{
	int x,y,col;
	node(){}
	node(int _x,int _y,int _col):
		x(_x),y(_y),col(_col){}
};

struct wi{
	int x,y;
	friend bool operator < (wi x,wi y){
		return x.x==y.x?x.y<y.y:x.x<y.x;
	}
	wi(){}
	wi(int _x,int _y):
		x(_x),y(_y){};
};
struct upinfo{
	int type,myid;
	int H,S;
	int l,r,id;
	int x,y,uidH,uidS;
}a[maxn*2];
int lstH[maxn],nxtH[maxn],lstS[maxn],nxtS[maxn],tot=1,TS[maxn],TH[maxn],qq[maxn*5],ans[maxn][2],q[maxn*5],cmt;
char ree[maxn][2];
map<wi,int> G,r1,r2;
map<int,wi> P;
bool vis[maxn*2],viss[maxn*2];
vector<sortx>a1[maxn];
vector<sorty>a2[maxn];

multiset<sortx>sx[maxn];
multiset<sorty>sy[maxn];
node Lfind(int x,int y){
	sorty k(x,y,0);
	auto r=sy[x].lower_bound(k);
	if(r->y>y)r--;
	node p;
	if(r->y==y)p=(node){0,0,0};
	else p=(node){r->x,r->y,r->col};
	return p;
} 
node Rfind(int x,int y){
	sorty k(x,y,0);
	auto r=sy[x].lower_bound(k);
	if(r->y<y)r--;
	node p;
	if(r->y==y)p=(node){0,0,0};
	else p=(node){r->x,r->y,r->col};
	return p;
} 
node Ufind(int x,int y){
	sortx k(x,y,0);
	auto r=sx[y].lower_bound(k);
	if(r->x>x)r--;
	node p;
	if(r->x==x)p=(node){0,0,0};
	else p=(node){r->x,r->y,r->col};
	return p;
} 
node Dfind(int x,int y){
	sortx k(x,y,0);
	auto r=sx[y].lower_bound(k);
	if(r->x<x)r--;
	node p;
	if(r->x==x)p=(node){0,0,0};
	else p=(node){r->x,r->y,r->col};
	return p;
}
void del(node x){
	sortx x1(x.x,x.y,x.col);
	sorty x2(x.x,x.y,x.col);
	sx[x.y].erase(x1);sy[x.x].erase(x2);
}
int h=1,t=0;
void add(int tt){
	for(int p=1;p<=tt;p++){
		int i=qq[p];
		if(a[i].type==1){
			if((a[i].H>a[lstH[i]].y&&a[i].H<a[i].y)||((a[i].H<a[nxtH[i]].y||!nxtH[i])&&a[i].y<a[i].H))TH[a[i].uidH]=1;
			if((a[i].S>a[lstS[i]].x&&a[i].S<a[i].x)||((a[i].S<a[nxtS[i]].x||!nxtS[i])&&a[i].x<a[i].S))TS[a[i].uidS]=1;
			if(((TH[a[i].uidH]&&TS[a[i].uidH])||(TH[a[i].uidS]&&TS[a[i].uidS]))&&!viss[a[i].uidH]&&!viss[a[i].uidS]){
				viss[a[i].uidH]=viss[a[i].uidS]=1;
				if((TH[a[i].uidH]&&TS[a[i].uidH])){
					ans[++cmt][0]=P[a[i].uidH].x;
					ans[cmt][1]=P[a[i].uidH].y;
					ree[cmt][0]=P[a[i].uidH].y<a[i].y?'R':'L';
					ree[cmt][1]=P[a[i].uidH].x<a[i^1].x?'D':'U';
				}
				else{
					ans[++cmt][0]=P[a[i].uidS].x;
					ans[cmt][1]=P[a[i].uidS].y;
					ree[cmt][0]=P[a[i].uidS].x<a[i].x?'D':'U';
					ree[cmt][1]=P[a[i].uidS].y<a[i^1].y?'R':'L';				
				}
				if(!vis[i])q[++t]=i,vis[i]=1;
				if(!vis[i^1])q[++t]=i^1,vis[i^1]=1;
			}
		}
		if(a[i].type==2){
			if(a[i].l>a[i].r||a[i].l>r)continue;
			if(a[nxtS[i]].x>a[i].r&&a[lstS[i]].x<a[i].l&&!r1[(wi){a[i].l,a[i].y}]){
				r1[(wi){a[i].l,a[i].y}]=1;
				ans[++cmt][0]=a[i].l;
				ans[cmt][1]=a[i].y;
				ree[cmt][0]='U',ree[cmt][1]='D';
				if(!vis[i])q[++t]=i,vis[i]=1;
				if(!vis[i^1])q[++t]=i^1,vis[i^1]=1;
				
			}
		}
		if(a[i].type==3){
			if(a[i].l>a[i].r||a[i].l>c)continue;
			if(a[nxtH[i]].y>a[i].r&&a[lstH[i]].y<a[i].l&&!r2[(wi){a[i].x,a[i].l}]){
				r2[(wi){a[i].x,a[i].l}]=1;
				ans[++cmt][0]=a[i].x;
				ans[cmt][1]=a[i].l;
				ree[cmt][0]='L',ree[cmt][1]='R';
				if(!vis[i])q[++t]=i,vis[i]=1;
				if(!vis[i^1])q[++t]=i^1,vis[i^1]=1;
			}			
		}
	}
}
int main(){
//	freopen("eliminate.in","r",stdin);
//	freopen("eliminate.out","w",stdout);
	scanf("%d%d%d",&r,&c,&n);
	sortx infx1(-1000000000,-1000000000,0),infx2(1000000000,1000000000,0);
	sorty infy1(-1000000000,-1000000000,0),infy2(1000000000,1000000000,0);
	for(int i=1;i<=r;i++)sy[i].insert(infy1),sy[i].insert(infy2);
	for(int i=1;i<=c;i++)sx[i].insert(infx1),sx[i].insert(infx2);
	for(int px1,px2,py1,py2,i=1;i<=n;i++){
		scanf("%d%d%d%d",&px1,&py1,&px2,&py2);
		wi p1(px1,py1),p2(px2,py2);
		G[p1]=2*i,G[p2]=2*i+1;
		a[2*i].x=px1,a[2*i].y=py1;
		a[2*i+1].x=px2,a[2*i+1].y=py2;
		if(px1==px2){
			a[2*i].type=3,a[2*i].l=min(py1,py2)+1,a[2*i].r=max(py1,py2)-1;
			a[2*i+1].type=3,a[2*i+1].l=min(py1,py2)+1,a[2*i+1].r=max(py1,py2)-1;
		}
		else if(py1==py2){
			a[2*i].type=2,a[2*i].l=min(px1,px2)+1,a[2*i].r=max(px1,px2)-1;
			a[2*i+1].type=2,a[2*i+1].l=min(px1,px2)+1,a[2*i+1].r=max(px1,px2)-1;
		}
		else{
			wi nx1(px1,py2),nx2(px2,py1);
			++tot;P[tot]=nx1;
			a[2*i].type=1,a[2*i].H=py2,a[2*i].S=px2,a[2*i].uidH=tot,a[2*i].uidS=tot+1;
			++tot;P[tot]=nx2;
			a[2*i+1].type=1,a[2*i+1].H=py1,a[2*i+1].S=px1,a[2*i+1].uidH=tot,a[2*i+1].uidS=tot-1;			
		}
		sortx nx1(px1,py1,i);
		sortx nx2(px2,py2,i);
		sorty nx3(px1,py1,i);
		sorty nx4(px2,py2,i);
		a1[py1].pb(nx1),a1[py2].pb(nx2),a2[px1].pb(nx3),a2[px2].pb(nx4);
		sx[py1].insert(nx1),sx[py2].insert(nx2);
		sy[px1].insert(nx3),sy[px2].insert(nx4);
	}
	for(int i=1;i<=r;i++){
		sort(a2[i].begin(),a2[i].end());
		if(a2[i].empty())continue;
		for(int j=0;j<a2[i].size()-1;j++){
			wi nx1(a2[i][j].x,a2[i][j].y),nx2(a2[i][j+1].x,a2[i][j+1].y);
			nxtH[G[nx1]]=G[nx2];
		}
		for(int j=1;j<a2[i].size();j++){
			wi nx1(a2[i][j].x,a2[i][j].y),nx2(a2[i][j-1].x,a2[i][j-1].y);
			lstH[G[nx1]]=G[nx2];
		}			
	}
	for(int i=1;i<=c;i++){
		sort(a1[i].begin(),a1[i].end());
		if(a1[i].empty())continue;
		for(int j=0;j<a1[i].size()-1;j++){
			wi nx1(a1[i][j].x,a1[i][j].y),nx2(a1[i][j+1].x,a1[i][j+1].y);
			nxtS[G[nx1]]=G[nx2];
		}
		for(int j=1;j<a1[i].size();j++){
			wi nx1(a1[i][j].x,a1[i][j].y),nx2(a1[i][j-1].x,a1[i][j-1].y);
			lstS[G[nx1]]=G[nx2];
		}			
	}
	scanf("%d",&m);
	while(m--){
		int x,y;
		scanf("%d%d",&x,&y);
		scanf("%s%s",s1,s2);
		node tx1,tx2;
		if(s1[0]=='L')tx1=Lfind(x,y);
		if(s1[0]=='R')tx1=Rfind(x,y);
		if(s1[0]=='U')tx1=Ufind(x,y);
		if(s1[0]=='D')tx1=Dfind(x,y);
		if(s2[0]=='L')tx2=Lfind(x,y);
		if(s2[0]=='R')tx2=Rfind(x,y);
		if(s2[0]=='U')tx2=Ufind(x,y);
		if(s2[0]=='D')tx2=Dfind(x,y);
		if(tx1.col==tx2.col&&tx1.col)del(tx1),del(tx2),cnt++;
	}
	printf("%d ",cnt);
	int t1=0;
	for(int i=2;i<=2*n+1;i++)qq[++t1]=i;
	add(t1);
	while(h<=t){
		int u=q[h++];
		t1=0;
		nxtH[lstH[u]]=nxtH[u];
		nxtS[lstS[u]]=nxtS[u];
		lstH[nxtH[u]]=lstH[u];
		lstS[nxtS[u]]=lstS[u];
		if(nxtH[u])qq[++t1]=nxtH[u];
		if(nxtS[u])qq[++t1]=nxtS[u];
		if(lstH[u])qq[++t1]=lstH[u];
		if(lstS[u])qq[++t1]=lstS[u];
		add(t1);
	}
	printf("%d\n",cmt);
	for(int i=1;i<=cmt;i++)
//		printf("%d %d %c %c\n",ans[i][0],ans[i][1],ree[i][0],ree[i][1]);	
	return 0;
}
```
