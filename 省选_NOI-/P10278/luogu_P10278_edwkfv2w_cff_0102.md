调了好久，这码量真的是绿吗。

思路：首先把所有点按 $x$ 排序一次，再按 $y$ 排序一次。将排序后第 $1,2$，第 $3,4$，……，第 $p-1,p$ 个点分别连起来，就能分别得到所有横向和纵向的栅栏，下面的代码中分别用 `udline`（上到下的栅栏）和 `lrline`（左到右的栅栏）来表示。

什么，需要证明？按坐标排序后，先看第一个点，没有 $x$ 或 $y$ 坐标比它小的点，所以它要连出栅栏的话必须向上、右连出两条，碰到第一个柱子再拐弯。这个柱子显然就是排序后的第二个点。后面也以此类推，即可证明：只需要连接排序后连续的两个点就能得到最后的多边形。

把这些栅栏的所有信息，包括两个端点的 $x,y$ 坐标及其最开始在输入中的编号后，就可以从最左下角（$x,y$ 最小）的点开始，一直沿着栅栏走，给所有栅栏在定一个逆时针的顺序。

具体的，在代码中实现了 `findud` 和 `findlr` 两个函数，可以找到 $(x,y)$ 在哪个垂直或水平的栅栏上（如果有的话，没有就返回 $-1$）。实现不难，因为之前已经排序后两两连线组成栅栏，所以现在的栅栏也是排好序的，因此可以使用二分在 $O(\log p)$ 的时间内快速找到。

在把所有栅栏按顺序连起来的同时，还需要按顺序记录下每个经过的点，及其到最初始的 $0$ 号点的距离，也就是代码中的 `dis0`。

好了，以上就是代码的初始化部分。

---

接下来考虑如何处理 $n$ 个奶牛。每次会输入两个点，可以用先前提到的 `findlr` 和 `findud` 快速找到它在哪个栅栏上。首先需要计算出按先前处理顺序走的话，它们之间的距离，因为这样才能知道要走的路径是 $i\to j$ 还是 $i\to0\to(p-1)\to j$。这里可以找到对应的栅栏的起始点（具体方法：先前记录下栅栏编号，对应到点的编号即可），然后计算它们之间的距离 $dis$（即 `dis0[y]-dis0[x]`，如果 $y$ 在 $x$ 前面则需要交换这两个点），再分别计算这两个点到起始点的距离 $dis_1,dis_2$，距离就是 $dis-dis_1+dis_2$。这里有一点需要特判的，就是两个点在同一个栅栏上（且不在柱子的位置）的情况，此时需要判断 $dis$ 是否为 $0$，且 $dis_1,dis_2$ 是否都不为 $0$。如果该条件满足，这个奶牛就可以直接跳过，它不会碰到任何柱子。

接下来考虑剩下的情况，现在当前这个奶牛会选择一条路径从 $i$ 点走到 $j$ 点，有一条路径长度是 $dis-dis_1+dis_2$，还有一条路径长度是 $dis0_n-(dis-dis_1+dis_2)$。它会选择更短的那条路径，此时仍然需要分类讨论。设 $i$ 所在栅栏的前一个点是 $x$，$j$ 所在栅栏的前一个点是 $y$，那么有下面两种情况：
1. 奶牛选择的路径是 $i\to j$，那么在 $x+1$ 到 $y$ 的所有柱子的触碰次数都要加一。还有一个特殊情况，如果 $i=x$，则第 $x$ 个的触碰次数也需要加一。
2. 奶牛选择的路径是 $i\to0\to(p-1)\to j$，那么在 $0$ 到 $x$ 和 $y+1$ 到 $p-1$ 的柱子触碰次数都要加一，特殊情况为当 $j=y$ 时 $y$ 的触碰次数也要加一。这里联系代码更好理解。

现在问题只需要快速让一个区间的数全部加一即可，差分数组就能做到。

最后计算出来记得按输入的点的顺序输出，这也是刚开始需要计算每个点的初始编号的原因~~也是我讨厌这道题的最后一个点~~。

下面是我在学校比赛时写的代码，去掉了一堆调试输出，剩下了一些有用的注释。长度有 $181$ 行。

此题代码细节极多，强烈建议升蓝。

```cpp
#include<bits/stdc++.h>
#define int long long
#define endl "\n"
using namespace std;
int p;
struct point{
	int x,y;
	int n;
}pts[200005];
bool cmpx(point x,point y){
	if(x.x==y.x)return x.y<y.y;
	return x.x<y.x;
}
bool cmpy(point x,point y){
	if(x.y==y.y)return x.x<y.x;
	return x.y<y.y;
}
struct udline{
	int x;
	int yu,yd;
	int nu,nd;//最开始的编号 
	int n;
}udl[100005];//按x从左到右排的|||||
struct lrline{
	int y;
	int xl,xr;
	int nl,nr;//最开始的编号 
	int n;
}lrl[100005];//按y从下到上排的=====
int findud(int x,int y){
	int l=1,r=p/2;
	while(l<r){
		int mid=(l+r)>>1;
		if(udl[mid].x<x)l=mid+1;
		else if(udl[mid].x>x)r=mid-1;
		else{
			if(udl[mid].yu<y)l=mid+1;
			else if(udl[mid].yd>y)r=mid-1;
			else l=r=mid;
		}
	}
	if(udl[l].x==x&&udl[l].yd<=y&&udl[l].yu>=y)return l;
	else return -1;
}
int findlr(int x,int y){
	int l=1,r=p/2;
	while(l<r){
		int mid=(l+r)>>1;
		if(lrl[mid].y<y)l=mid+1;
		else if(lrl[mid].y>y)r=mid-1;
		else{
			if(lrl[mid].xr<x)l=mid+1;
			else if(lrl[mid].xl>x)r=mid-1;
			else l=r=mid;
		}
	}
	if(lrl[l].y==y&&lrl[l].xl<=x&&lrl[l].xr>=x)return l;
	else return -1;
}
point a[200005];
int cald(int xa,int ya,int xb,int yb){
	return abs(xa-xb+ya-yb);
}
int dis0[200005];
int pa[200005];//chafen cunshuju
int ans[200005];
signed main(){
	ios::sync_with_stdio(0);cin.tie(0);
	int n;cin>>n>>p;
	for(int i=1;i<=p;i++){
		cin>>pts[i].x>>pts[i].y;
		pts[i].n=i;
	}
	sort(pts+1,pts+1+p,cmpx);
	for(int i=1;i<=p;i+=2){
		udl[(i+1)/2].x=pts[i].x;
		udl[(i+1)/2].yu=max(pts[i].y,pts[i+1].y);
		udl[(i+1)/2].yd=min(pts[i].y,pts[i+1].y);
		if(pts[i].y<pts[i+1].y){
			udl[(i+1)/2].nu=pts[i+1].n;
			udl[(i+1)/2].nd=pts[i].n;
		}else{
			udl[(i+1)/2].nu=pts[i].n;
			udl[(i+1)/2].nd=pts[i+1].n;
		}
	}
	sort(pts+1,pts+1+p,cmpy);
	for(int i=1;i<=p;i+=2){
		lrl[(i+1)/2].y=pts[i].y;
		lrl[(i+1)/2].xr=max(pts[i].x,pts[i+1].x);
		lrl[(i+1)/2].xl=min(pts[i].x,pts[i+1].x);
		if(pts[i].x<pts[i+1].x){
			lrl[(i+1)/2].nr=pts[i+1].n;
			lrl[(i+1)/2].nl=pts[i].n;
		}else{
			lrl[(i+1)/2].nr=pts[i].n;
			lrl[(i+1)/2].nl=pts[i+1].n;
		}
	}
	a[0]=pts[1];
	int cnt=0;
	for(int i=1;i<=p/2;i++){
		int lr=findlr(a[cnt].x,a[cnt].y);
		int xl=lrl[lr].xl,xr=lrl[lr].xr,y=lrl[lr].y;
		if(a[cnt].x==xl){
			//右拐的
			a[++cnt]={xr,y,lrl[lr].nr};
		}else{
			a[++cnt]={xl,y,lrl[lr].nl};
		}
		lrl[lr].n=cnt-1; 
		dis0[cnt]=dis0[cnt-1]+cald(xl,y,xr,y);
		int ud=findud(a[cnt].x,a[cnt].y);
		int yu=udl[ud].yu,yd=udl[ud].yd,x=udl[ud].x;
		if(a[cnt].y==yd){
			a[++cnt]={x,yu,udl[ud].nu};
		}else{
			a[++cnt]={x,yd,udl[ud].nd};
		}
		udl[ud].n=cnt-1;
		dis0[cnt]=dis0[cnt-1]+cald(x,yu,x,yd);
	}
	//a 按(从左下开始逆时针)顺序存了所有点
	//dis0 是按照这个顺序到点 0 的距离
	for(int i=1;i<=n;i++){
		int xa,xb,ya,yb;
		cin>>xa>>ya>>xb>>yb;
		int lra=findlr(xa,ya),uda=findud(xa,ya);
		int lrb=findlr(xb,yb),udb=findud(xb,yb);
		int lpa,lpb;
		if(uda==-1){
			//a 在 lr 上
			lpa=lrl[lra].n;
		}else if(lra==-1){
			//a 在 ud 上
			lpa=udl[uda].n;
		}else{
			lpa=max(lrl[lra].n,udl[uda].n);
		}
		if(udb==-1){
			//b 在 lr 上
			lpb=lrl[lrb].n;
		}else if(lrb==-1){
			//b 在 ud 上
			lpb=udl[udb].n;
		}else{
			lpb=max(lrl[lrb].n,udl[udb].n);
		}
		if(lpa>lpb){
			swap(lpa,lpb);
			swap(lra,lrb);
			swap(uda,udb);
			swap(xa,xb);
			swap(ya,yb);
		}
		int dis1=dis0[lpb]-dis0[lpa];
		int disa=cald(xa,ya,a[lpa].x,a[lpa].y);
		int disb=cald(xb,yb,a[lpb].x,a[lpb].y);
		if(dis1==0&&disa&&disb)continue;
		int dis=dis1-disa+disb;
		if(dis<dis0[p]-dis){
			//a 和 b 之间的要 +1
			pa[lpa+1-(disa==0)]++;
			pa[lpb+1]--;
		}else{
			//0-a,b-(p-1) 的要+1
			pa[0]++;
			pa[lpa+1]--;
			pa[lpb+1-(disb==0)]++;
			pa[p]--;
		}
	}
	for(int i=1;i<=p;i++){
		pa[i]+=pa[i-1];
	}
	for(int i=0;i<p;i++){
		ans[a[i].n]=pa[i];
	}
	for(int i=1;i<=p;i++)cout<<ans[i]<<endl;
	return 0;
}
```

几个细节问题：
1. 开 `long long`。
2. 注意把环拆成链后首尾那个点应该按 $0$ 号点算还是 $p$ 号点算（本代码中是 $0$ 号点）。
3. 注意题面中的 $p$ 是总点数，$n$ 是奶牛数，写代码时别手滑打错了。
