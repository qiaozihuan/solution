### 题目解析

这题要我们求一个类似最短路的东西。我们发现一条路径应该是一个类似上凸壳的东西，所以最短的上凸壳就是从下面往上看，看到的那条上凸壳，也就是最靠下的那条（可以用类似松弛的思想感性理解一下）

所以我们可以用半平面交来计算这个上凸壳，记得加上一条从终点到起点的边让它变得封闭。

问题来了，这样会有 $n^2$ 条边，非常恐怖。所以我们要寻找一些没用的边删掉。容易发现，同样起点，指向更靠近 1 号点的边更不优，所以我们每个点出的边中只需要找到最远的一条边加进半平面交里即可，用 vector 维护，注意初始化即可。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=2e5+10;
const long double eps=1e-7;

struct point{
	long double x,y;
	friend point operator +(point a,point b){
		return {a.x+b.x,a.y+b.y};
	} 
	friend point operator -(point a,point b){
		return {a.x-b.x,a.y-b.y};
	}
	friend point operator *(point a,long double b){
		return {a.x*b,a.y*b};
	}
	friend point operator /(point a,long double b){
		return {a.x/b,a.y/b};
	}
};

struct edge{
	point s,t;
	long double ang;
};

inline long double dis(point a,point b){
	return sqrt((a.x-b.x)*(a.x-b.x)+(a.y-b.y)*(a.y-b.y));
}

inline long double cross(point a,point b){
	return a.x*b.y-a.y*b.x;
}
inline long double cross(point a,point b,point c){
	return cross(b-a,c-a);
}

inline long double dot(point a,point b){
	return a.x*b.x+a.y*b.y;
}

point getnode(edge a,edge b){//点向法计算线段交点，注意开 long double
	point va=a.s-a.t;
	point vb=b.s-b.t;
	long double S1=cross(a.s-b.s,vb);
	long double S2=cross(vb,va);
	return va*S1/S2+a.s;
}

bool check(edge a,edge b,edge c){
	point tmp=getnode(b,c);
	return cross(tmp,a.s,a.t)>=0;
}

point a[N],ins[N];
edge q[N];
edge e[N]; int cnt;
vector<int>be[N];
int vis[N];

void fake_main(){
	int n,m; cin>>n>>m;
	for(int i=1;i<=n;i++){
		cin>>a[i].x>>a[i].y;
	}
	for(int i=1;i<=m;i++){
		int u,v; cin>>u>>v;
		be[u].push_back(v);
		be[v].push_back(u);
	}
	for(int i=1;i<=n;i++){
		for(auto j:be[i]){
			vis[j]=1;
		}
		for(int j=n;j>i;j--){//找到最远的边
			if(!vis[j]){
				e[++cnt].s=a[i]; e[cnt].t=a[j];
				e[cnt].ang=atan2(a[j].y-a[i].y,a[j].x-a[i].x);
				break;
			}
		}
		for(auto j:be[i]){
			vis[j]=0;
		}
	}
	e[++cnt].s=a[n]; e[cnt].t=a[1]; e[cnt].ang=atan2(a[1].y-a[n].y,a[1].x-a[n].x);
	sort(e+1,e+cnt+1,[](edge a,edge b){//按照极坐标排序
		if(fabs(a.ang-b.ang)<=eps) return cross(a.s,b.s,b.t)<0;
		return a.ang<b.ang;
	});
	int tot=1;
	for(int i=2;i<=cnt;i++){
		if(fabs(e[i].ang-e[i-1].ang)>eps) e[++tot]=e[i];
	}
	int hd=2,bk=1;
	q[1]=e[1]; q[2]=e[2];
	for(int i=3;i<=tot;i++){//双端队列维护半平面交
		while(bk<hd&&check(e[i],q[hd],q[hd-1])) hd--;
		while(bk<hd&&check(e[i],q[bk],q[bk+1])) bk++;
		q[++hd]=e[i];
	}
	while(bk<hd&&check(q[bk],q[hd-1],q[hd])) hd--;
	while(bk<hd&&check(q[hd],q[bk],q[bk+1])) bk++;
	for(int i=bk;i<hd;i++){//找出每个交点
		ins[i-bk+1]=getnode(q[i],q[i+1]);
	}
	if(hd-bk>1) ins[hd-bk+1]=getnode(q[hd],q[bk]); long double ans=0;
	for(int i=1;i<=hd-bk+1;i++){//求边长
		ans+=dis(ins[i],ins[i%(hd-bk+1)+1]);
	}
	ans-=dis(a[1],a[n]);
	cout<<fixed<<setprecision(6)<<ans<<"\n";
}

signed main(){
	ios::sync_with_stdio(false);
	fake_main();
}
```
