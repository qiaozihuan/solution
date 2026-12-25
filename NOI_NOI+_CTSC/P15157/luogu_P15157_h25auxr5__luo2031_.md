[传送门](https://www.luogu.com.cn/problem/P15157)  
~~最优 & 最短解~~
## 大意
给出 $n$ 个圆，求是否存在被圆完全包围的空间。
## 思路
### part 1: 图论
将所有圆按 $r$ 降序排序，若 $r$ 相等则按 $x,y$ 升序排序。  
跑 `DFS`。  
对每个圆，对返祖边按祖先深度排序。若有两条相邻的返祖边祖先深度差大于 $1$，则：  
![](https://cdn.luogu.com.cn/upload/image_hosting/67vw4ewc.png)  
一定存在！  
若不大于一，则需计算。  
### part 2: 几何
若三圆中两圆的交点距第三个圆心的最短距离不小于第三个圆的半径，则存在所求区域。问题转化为求两圆交点。  
如图：  
![](https://cdn.luogu.com.cn/upload/image_hosting/qgmx942a.png)  
我们列方程来解决。  
$$
\begin{cases}
dt_1+dt_2=\sqrt{(x_1-x_2)^2+(y_1-y_2)^2}~~~(1)\\
dp^2+dt_1^2=r_1^2~~~(2)\\
dp^2+dt_2^2=r_2^2~~~(3)
\end{cases}
$$
$(2)-(3)$ 得  
$$
(dt_1-dt_2)(dt_1+dt_2)=r_1^2-r_2^2~~~(4)
$$
$(4)\div(1)$ 得  
$$
dt_1-dt_2=\frac{r_1^2-r_2^2}{\sqrt{(x_1-x_2)^2+(y_1-y_2)^2}}~~~(5)
$$
由 $(1),(5)$ 可解得  
$$
\begin{cases}
dt_1=\frac{\sqrt{(x_1-x_2)^2+(y_1-y_2)^2}+\frac{r_1^2-r_2^2}{\sqrt{(x_1-x_2)^2+(y_1-y_2)^2}}}{2}\\
dt_2=\frac{\sqrt{(x_1-x_2)^2+(y_1-y_2)^2}-\frac{r_1^2-r_2^2}{\sqrt{(x_1-x_2)^2+(y_1-y_2)^2}}}{2}
\end{cases}
$$
于是可以求出点 $E$ 的坐标及 $dp$  
$$
\begin{cases}
tx=x_1-(x_1-x_2)\times\frac{dt_1}{dt_1+dt_2}\\
ty=y_1-(y_1-y_2)\times\frac{dt_1}{dt_1+dt_2}\\
dp=\sqrt{r_1^2-dt_1^2}
\end{cases}
$$
最后求 $C,D$ 相对 $E$ 的偏移量。  
如图，可知分别以 $dt_2,dp$ 为斜边的两直角三角形相似，显然相似比就是 $\frac{dt_2}{dp}$。  
同理，也可取 $dt_1$ 计算。  
由图可知：  
$$
\begin{cases}
dx=-(x_1-tx)\times\frac{dp}{dt_1}\\
dy=-(y_1-ty)\times\frac{dp}{dt_1}
\end{cases}
$$
由于 $O_1$ 在 $E$ 左边，所以应乘上 $-1$。
最后，$D,C$ 分别为 $(tx+dx,ty+dy),(tx-dx,ty-dy)$。  
求它们相对第三个圆圆心的距离即可判断。  
### part 3:Tips
一、有如下情况 (#24)：  
![](https://cdn.luogu.com.cn/upload/image_hosting/haskchou.png)    
应先判更远的点。  
二、为保证能先判更远的点，按坐标排序。  
三、去掉被包含的点。  
## Code
~~才 87 行~~
```cpp
#include<bits/stdc++.h>
using namespace std;
#define sqr(i) (i)*(i)//平方
struct cir{
	double x,y,r;
	bool cross(const cir& cr){//判相交
		return sqr(r+cr.r)>sqr(x-cr.x)+sqr(y-cr.y);
	}
}crs[251];
int n;
vector<int>vts[251];//建图
bool ok=0;
bool vis[251];//访问标记
int d[251];//深度
bool hl[251];//忽略
pair<pair<double,double>,pair<double,double>>gt(double x1,double y1,double x2,double y2,double r1,double r2){//找交点
	double sr=sqrt(sqr(x1-x2)+sqr(y1-y2));//(1)
	double cr=(sqr(r1)-sqr(r2))/sr;//(5)
	double dt1=(cr+sr)/2;
	double dt2=(sr-cr)/2;
	double dp=sqrt(sqr(r1)-sqr(dt1));
	double tx=x1-(x1-x2)*(dt1/(dt1+dt2));
	double ty=y1-(y1-y2)*(dt1/(dt1+dt2));
	double dx=-dp/dt1*(y1-ty);
	double dy=-dp/dt1*(x1-tx);
	return {{tx+dx,ty+dy},{tx-dx,ty-dy}};//其余步骤已经给出
}
double dis(double x1,double y1,double x2,double y2){
	return sqrt(sqr(x1-x2)+sqr(y1-y2));
}//算距离
void dfs(int p){
	priority_queue<pair<int,int>>pq;//按深度访问
	vis[p]=1;
	for(int t:vts[p])
		if(vis[t]){
			pq.push({d[t],t});
		}
	for(int t:vts[p])
		if(!vis[t]){
			d[t]=d[p]+1;
			dfs(t);
		}
	int lst=0;
	while(!pq.empty()){//保证深度相邻
		int nw=pq.top().second;
		pq.pop();
		if(!lst){
			lst=nw;
			continue;
		}
		if(d[lst]-d[nw]>=2){//case 1
			ok=1;
		}
		else{//case 2
			auto[D1,D2]=gt(crs[p].x,crs[p].y,crs[nw].x,crs[nw].y,crs[p].r,crs[nw].r);//取更远的计算
			auto[X1,Y1]=D1;	
			auto[X2,Y2]=D2;
			if(min(dis(X1,Y1,crs[lst].x,crs[lst].y),\
				   dis(X2,Y2,crs[lst].x,crs[lst].y))-crs[lst].r>1e-9){
				ok=1;//没有同时覆盖某区域
			}
		}
		lst=nw;
	}
}
int main(){
	cin>>n;
	for(int i=1;i<=n;i++)cin>>crs[i].x>>crs[i].y>>crs[i].r;
	sort(crs+1,crs+n+1,[](cir i,cir j){
		if(i.r==j.r&&i.x==j.x)return i.y<j.y;
		if(i.r==j.r)return i.x<j.x;
		return i.r>j.r;
	});//排序
	for(int i=1;i<=n;i++)if(!hl[i]/*保证可忽略*/)for(int j=i+1;j<=n;j++){
		if(dis(crs[i].x,crs[i].y,crs[j].x,crs[j].y)+crs[j].r<=crs[i].r){
			hl[j]=1;//j 被包含，忽略
			continue;
		}
		if(crs[i].cross(crs[j])){//相交，加边
			vts[i].push_back(j);
			vts[j].push_back(i);
		}
	}
	for(int i=1;i<=n;i++)if(!vis[i])dfs(i);//不保证联通
	cout<<ok;
  return 0;//完结撒花
}
```
