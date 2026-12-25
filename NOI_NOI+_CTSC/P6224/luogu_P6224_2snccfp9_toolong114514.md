## 解题思路
求点 $(x,y)$ 到当前点集的最大曼哈顿距离是简单的，可以通过曼哈顿距离转切比雪夫距离的方法处理，只需维护转换后最大 / 小的横 / 纵坐标即可。

具体过程如下：
 
$$(x,y)\Rightarrow(x+y,x-y)$$
令 $x'=x+y,y'=x-y$。
$$\max\{|x-x_i|+|y-y_i|\}=\max_{i=1}\max\{|x'-x_i'|,|y'-y_i'|\}$$

最大可以这么求，是 $\max$ 运算之间具备分配率的结果，$\min,\max$ 之间则不然。

所以，求最小得用另外的方法。

接下来只需考虑添加点和查询单点到点集中的最小曼哈顿距离两个操作。

绝对值很烦，先拆个绝对值：

$$|x-x_i|+|y-y_i|=\begin{cases}
x+y-(x_i+y_i)&x\ge x_i,y\ge y_i\\
x-y-(x_i-y_i)&x\ge x_i,y\le y_i\\
-x-y-(-x_i-y_i)&x\le x_i,y\le y_i\\
y-x-(y_i-x_i)&x\le x_i y\ge y_i
\end{cases}$$

不带修，就是一个二维偏序，处理是简单的。

有修改，就给这些点（添加或查询）加一个修改时间戳的维度，原问题就是一个三维偏序，跑 cdq 分治即可。

第一维横坐标排序，第二维纵坐标归并，第三维时间戳树状数组维护最大值，

时间复杂度 $O(n\log^2{n})$，带 $4$ 倍常数，可以通过本题。
## 参考代码
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int INF=0x3f3f3f3f3f3f3f3f;
const int N=1e6+10;
int n,q,cnt,qcnt,tmr=1,maxx=-INF,minx=INF,maxy=-INF,miny=INF;
int ans[N];
struct ccf{int x,y,t,id;bool op;}xld[N<<1],ztl[N<<1];
bool cmp1(ccf pre,ccf nxt){
	if(pre.x==nxt.x) return pre.op<nxt.op; 
	return pre.x<nxt.x;
}
bool cmp2(ccf pre,ccf nxt){
	if(pre.y==nxt.y) return pre.op<nxt.op;
	return pre.y<nxt.y;
}
int lowbit(int x){return x&-x;}
int maxn[N];
void upd(int x,int y){
	while(x<=tmr){
		maxn[x]=max(maxn[x],y);
		x+=lowbit(x);
	}
}
void clr(int x){
	while(x<=tmr){
		maxn[x]=-INF;
		x+=lowbit(x);
	}
}
int ask(int x){
	int res=-INF;
	while(x>0){
		res=max(res,maxn[x]);
		x-=lowbit(x);
	}
	return res;
}
void sol(int l,int r){
	if(l==r) return;
	int mid=(l+r)/2;
	sol(l,mid),sol(mid+1,r);
	int tmp=0;
	for(int i=l;i<=mid;i++) if(!xld[i].op) ztl[++tmp]=xld[i];
	for(int i=mid+1;i<=r;i++) if(xld[i].op) ztl[++tmp]=xld[i];
	sort(ztl+1,ztl+tmp+1,cmp2);
	for(int i=1;i<=tmp;i++){//xi>=xj,yi>=yj
		if(ztl[i].op) ans[ztl[i].id]=min(ans[ztl[i].id],ztl[i].x+ztl[i].y-ask(ztl[i].t));
		else upd(ztl[i].t,ztl[i].x+ztl[i].y);
	}
	for(int i=1;i<=tmp;i++) if(!ztl[i].op) clr(ztl[i].t);
	for(int i=tmp;i>0;i--){//xi>=xj,yi<=yj
		if(ztl[i].op) ans[ztl[i].id]=min(ans[ztl[i].id],ztl[i].x-ztl[i].y-ask(ztl[i].t));
		else upd(ztl[i].t,ztl[i].x-ztl[i].y);
	}
	for(int i=1;i<=tmp;i++) if(!ztl[i].op) clr(ztl[i].t);	
	tmp=0;
	for(int i=l;i<=mid;i++) if(xld[i].op) ztl[++tmp]=xld[i];
	for(int i=mid+1;i<=r;i++) if(!xld[i].op) ztl[++tmp]=xld[i];
	sort(ztl+1,ztl+tmp+1,cmp2);
	for(int i=tmp;i>0;i--){//xi<=xj,yi<=yj
		if(ztl[i].op) ans[ztl[i].id]=min(ans[ztl[i].id],-ztl[i].x-ztl[i].y-ask(ztl[i].t));
		else upd(ztl[i].t,-ztl[i].x-ztl[i].y);
	}
	for(int i=1;i<=tmp;i++) if(!ztl[i].op) clr(ztl[i].t);
	for(int i=1;i<=tmp;i++){//xi<=xj yi>=yj
		if(ztl[i].op) ans[ztl[i].id]=min(ans[ztl[i].id],ztl[i].y-ztl[i].x-ask(ztl[i].t));
		else upd(ztl[i].t,ztl[i].y-ztl[i].x);		
	}
	for(int i=1;i<=tmp;i++) if(!ztl[i].op) clr(ztl[i].t);
}
signed main(){
	memset(ans,0x3f,sizeof(ans));
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;i++){
		cin>>xld[i].x>>xld[i].y;
		maxx=max(maxx,xld[i].x+xld[i].y);
		minx=min(minx,xld[i].x+xld[i].y);
		maxy=max(maxy,xld[i].x-xld[i].y);
		miny=min(miny,xld[i].x-xld[i].y);
		xld[i].t=1;
	}
	cnt=n;
	cin>>q;
	while(q--){
		int op,xx,yy;
		cin>>op>>xx>>yy;
		if(op){
			qcnt++;
			if(op==1) xld[++cnt]={xx,yy,tmr,qcnt,1};
			else ans[qcnt]=max(max(maxx-xx-yy,xx+yy-minx),max(maxy-xx+yy,xx-yy-miny));
		}else{
			maxx=max(maxx,xx+yy),minx=min(minx,xx+yy);
			maxy=max(maxy,xx-yy),miny=min(miny,xx-yy);
			xld[++cnt]={xx,yy,++tmr,0,0};
		}
	}
	for(int i=1;i<=tmr;i++) maxn[i]=-INF;
	sort(xld+1,xld+cnt+1,cmp1);
	sol(1,cnt);
	for(int i=1;i<=qcnt;i++) cout<<ans[i]<<'\n';
	return 0;
}
```
[AC record](/record/247954871)

written by [toolong114514](/user/477821) on 2025/11/18.
