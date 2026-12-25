#### 题意：给定三个点集 $S,D,T$，有两条线段 $m,n$，其中 $m$ 的两端点分别属于 $D$ 和 $S$。$n$ 的两端点不相同且属于 $T$。求 $m,n$ 相交的方案数。

#### 知识点：计算几何

首先可以想到枚举 $S$ 和 $D$ 里面的点，此时形成了一条线将空间分成了左右两部分。那么必然在左右两部分中分别有一个 $T$ 中的点。

假设左边的点 $T_1,S,D$ 已经确定，那么右边的点即为 $T_1$ 与 $S$ 的连线、$S$ 与 $D$ 的连线以及 X 坐标轴之间围成的区域的所有点。

像这样。

![](https://cdn.luogu.com.cn/upload/image_hosting/eem4r84t.png)

图中灰色区域即为右端点的可选区域。

然后我们考虑每个点的极角，就可以发现满足条件的右端点都是与 X 轴夹角大于等于 $T_1$ 与 X 轴夹角的点。因此我们可以排一遍序，分别扫一遍。

但这样复杂度是 $O( n^3 \log n)$，因此我们可以在最外层枚举 $S$，分别将每个 $T$ 作为左边的点和右边的点的情况存起来，然后内层枚举时判断合不合法即可。

复杂度 $O(n^3)$，跑得比较慢但是比较好理解，有不明白的可以看代码。

注意卡一下常就好。

```CPP
#include<bits/stdc++.h>
using namespace std;

struct point{
	double x,y;
};

inline point operator - (point a,point b){ return point{a.x-b.x,a.y-b.y}; }
inline double cro(point a,point b){ return a.x*b.y-a.y*b.x; }

point d[810],s[810],t[810];
int nd,ns,nt;
point ea,eb;

struct NUM{
	double si;
	point a;
	bool lr;
}num[1610];

bool cmp(NUM x,NUM y){
	return x.si>y.si;
}

int main(){
	ea.x=1.0,ea.y=0.0;
	eb.x=-1.0,eb.y=0.0;
	scanf("%d",&nd);
	for(register int i=1;i<=nd;++i) scanf("%lf%lf",&d[i].x,&d[i].y);
	scanf("%d",&ns);
	for(register int i=1;i<=ns;++i) scanf("%lf%lf",&s[i].x,&s[i].y);
	scanf("%d",&nt);
	for(register int i=1;i<=nt;++i) scanf("%lf%lf",&t[i].x,&t[i].y);
	long long ans=0;
	for(register int i=1;i<=ns;++i){ //枚举发射源 
		for(register int j=1;j<=nt;++j){ //枚举激光塔 
			point f=s[i]-t[j],g=t[j]-s[i];
			num[(j<<1)-1].si=atan2(f.y,f.x); //同时存入该点在左边和右边的情况 
			num[(j<<1)-1].lr=0;
			num[(j<<1)-1].a=t[j];
			num[j<<1].si=atan2(g.y,g.x);
			num[j<<1].lr=1;
			num[j<<1].a=t[j];
		}
		sort(num+1,num+2*nt+1,cmp); //按极角排序 
		for(register int j=1;j<=nd;++j){ //枚举敌人 
			long long all=0;
			for(register int p=1;p<=2*nt;++p){
				bool lr=(cro(d[j]-s[i],num[p].a-s[i])>=0)?0:1;
				if(lr!=num[p].lr) continue; //如果该点当前所处左右位置与存入时不一样，直接跳过 
				if(lr) all++; //右边的点，累加答案 
				else ans+=all; //左边的点，更新答案 
			}
		}
	}
	printf("%lld",ans);
	return 0;
}
```
