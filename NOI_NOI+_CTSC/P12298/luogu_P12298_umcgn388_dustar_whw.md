# 题解：P12298 [ICPC 2022/2023 WF] Carl 的假期
## 处理输入
我们先通过已知的信息，计算出金字塔的每一条边和金字塔的顶点。\
![](https://cdn.luogu.com.cn/upload/image_hosting/0qz34dj6.webp)
## 算法分析
我们记两个金字塔的顶点为 $PC$，$QC$。蚂蚁前进的路线与金字塔底边的交点为 $E$，$F$。$dis(A,B)$ 为空间坐标系下，$A$ 到 $B$ 的欧几里得距离。\
则我们可以将答案表示为 $dis(PC,E)+dis(E,F)+dis(F,QC)$。\
此时，我们的问题则转化成了：寻找 $E$，$F$ 两个点的坐标。\
不难发现，$dis(PC,E)$ 为关于 $E$ 坐标的一个单峰函数。$dis(F,QC)$ 也为关于 $F$ 坐标的一个单峰函数。
尝试通过算法算出 $E$，$F$ 数值解。

### 故尝试使用**三分套三分**算法。
可是我们并不知道 $E$，$F$ 分别在金字塔的哪一条底边上。\
我们通过暴力枚举四条边，再分别使用三分查找 $E$，$F$。\
我们在三分 $E$ 点的过程中，通过三分 $F$ 的坐标，算出距离，判断当前的 E 点是否更加优秀来更新 $E$ 的左右端点。
## 代码展示
```cpp
#include<bits/stdc++.h>
using  namespace std;
const double eps=1e-10;
struct Node{
	double x[5];
	double y[5];
	double dx,dy;//delt_x,delt_y
	double cx,cy;//centre_x,centre_y
	double h;//high
}P,Q;
struct point{
	double x,y,z;
}PC,QC;
inline point tern(point a,point b,int T){//求出两个点a,b间的三等分点
	point ans;
	ans.x=a.x+(b.x-a.x)/3.0*T;
	ans.y=a.y+(b.y-a.y)/3.0*T;
	ans.z=a.z+(b.z-a.z)/3.0*T;
	return ans;
}
inline double dis(point a,point b){//算出两点间的欧几里得距离
	double dx=a.x-b.x,dy=a.y-b.y,dz=a.z-b.z;
	return sqrt(dx*dx+dy*dy+dz*dz);
}
double time(point E,point F){//算出答案距离
	return dis(PC,E)+dis(E,F)+dis(F,QC);
}
void read(Node &x){//处理输入
	cin>>x.x[1]>>x.y[1]>>x.x[2]>>x.y[2];
	cin>>x.h;
	x.dx=x.x[2]-x.x[1];
	x.dy=x.y[2]-x.y[1];
	x.x[3]=x.x[2]-x.dy;
	x.y[3]=x.y[2]+x.dx;
	x.x[4]=x.x[1]-x.dy;
	x.y[4]=x.y[1]+x.dx;
	//计算四条边
	x.cx=(x.x[1]+x.x[3])/2;
	x.cy=(x.y[1]+x.y[3])/2;
	//计算金字塔顶点
}
double TS_Q(point E){
	//同下
	double ans=0x3f3f3f3f;
	for(int cur=1,to;cur<=4;cur++){
		to=cur%4+1;
		point left={Q.x[cur],Q.y[cur],0};
		point right={Q.x[to],Q.y[to],0};
		while(dis(left,right)>eps){
			point mid1=tern(left,right,1);
			point mid2=tern(left,right,2);
			if(time(E,mid1)>time(E,mid2)){
				left=mid1;
			}else{
				right=mid2;
			}
		}
		ans=min(ans,time(E,left));
	}
	return ans;
}
double TS_P(){
	double ans=0x3f3f3f3f;
	//在4条边中取最小值
	for(int cur=1,to;cur<=4;cur++){
		to=cur%4+1;
		point left={P.x[cur],P.y[cur],0};
		point right={P.x[to],P.y[to],0};
		//将底边的顶点，设立为三分的两端
		while(dis(left,right)>eps){
			point mid1=tern(left,right,1);
			point mid2=tern(left,right,2);
			if(TS_Q(mid1)>TS_Q(mid2)){
				left=mid1;
			}else{
				right=mid2;
			}
		}
		ans=min(ans,TS_Q(left));
	}
	return ans;
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	char endl='\n';
	//读入并处理P,Q;
	read(P);
	read(Q);
	//处理金字塔的顶点
	PC.x=P.cx;
	PC.y=P.cy;
	PC.z=P.h;
	
	QC.x=Q.cx;
	QC.y=Q.cy;
	QC.z=Q.h;
	//三分E点。
	cout<<fixed<<setprecision(10)<<TS_P();
	return 0;
}
```
## 时间复杂度分析
$O( \log^2 \frac{1}{eps} )$\
本文中，$eps=1e-10$，则 $\log(\frac{1}{eps})$ 是常数（约为 50 次迭代），运行速度极快。
