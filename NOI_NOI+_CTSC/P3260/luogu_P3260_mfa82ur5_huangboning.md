首先，我们感性理解一下：只要存在一条 AB 到 CD 的路径，那么光就一定能通过。

所以原题变成了移除最少的光学元件，使 AB 与 CD 之间存在路径，这不好做。

不妨换种思路，这也相当于移除最少的光学元件，使 AC 与 BD 不能通过光学元件相连。这就启示我们使用网络流里的最小割。把光学元件抽象成点，把源点 S 设为 BD，把汇点 T 设为 AC。在相交的光学元件之间连一条边，需要删去一些点使 S 与 T 不联通。

这里用到网络流里的一个常用技巧：拆点。我们把一个点拆成一个入点和一个出点，在入点和出点之间连一条边权为 1 的边，表示删去这个点会使答案增加 1。若两个光学元件相交，则将一个的出点连另一个的入点。最后判断每个光学元件是否与 AC 或 BD 相交，分别与 S 和 T 连边即可。其他边的边权设为正无穷，表示不可割。

还有一个问题：如何判断相交？对于光学元件与 AC 和 BD 是否相交，是好做的。只要判断 y 坐标的范围是否与 AC 和 BD 的 y 坐标有交即可。那么光学元件之间的相交怎么判？分类讨论一下。

- 圆形与圆形，只要判断圆心距离是否小于等于半径之和即可。
- 矩形与矩形，只要判断 8 组互相垂直的边是否相交即可。如果有至少一组边相交，则矩形有交。
- 圆形与矩形，想象一个圆绕着一个矩形滚了一圈，那么圆心的轨迹应该是一个圆角矩形。容易发现圆心只要在这个圆角矩形内（包括边缘），那么圆与矩形就是相交的。那如何判断这个？把圆角矩形拆成四角的圆形与两个形成十字的矩形，再分别判断圆心是否在这些图形以内即可。


```cpp
#include<bits/stdc++.h>
#define int long long
#define INF 1e18
using namespace std;
const int N=10010,M=200010;
int s,t,tot;
int val[M],hd[N],to[M],nx[M],w[M];
int d[N],cur[N],incf[N],pre[N];
bool v[N];
struct node{
	int op,a,b,c,d;//为了方便，op=1为圆形，op=2为矩形。 
}a[N];
//以下为网络流模板 
void add(int x,int y,int z){
	to[++tot]=y;val[tot]=z;nx[tot]=hd[x];hd[x]=tot;
    to[++tot]=x;val[tot]=0;nx[tot]=hd[y];hd[y]=tot;
}
bool bfs(){
	queue<int>q;
	for(int i=0;i<=N;i++)d[i]=-1;
	d[s]=0;cur[s]=hd[s];
	q.push(s);
	while(q.size()){
		int x=q.front();q.pop();
		for(int i=hd[x];i;i=nx[i]){
			int y=to[i];
			if(val[i]&&d[y]==-1){
				d[y]=d[x]+1;
				cur[y]=hd[y];
				if(y==t)return 1;
				q.push(y);
			}
		}
	}
	return 0;
}
int find(int u,int limit){
    if(u==t)return limit;
    int flow=0;
    for(int i=cur[u];i&&flow<limit;i=nx[i]){
        cur[u]=i;
        int y=to[i];
        if(d[y]==d[u]+1&&val[i]){
            int t=find(y,min(val[i],limit-flow));
            val[i]-=t,val[i^1]+=t,flow+=t;
        }
        if(flow==limit) break;
    }
    return flow;
}
int dinic(){
    int r=0,flow=0;
    while(bfs())while(flow=find(s,INF))r+=flow;
    return r;
}
void init(){
	memset(hd,0,sizeof(hd));
	tot=1;
}
int xx,yy,n;
bool in_circle(int x,int y,int a,int b,int c){//点是否在圆内 
	return (x-a)*(x-a)+(y-b)*(y-b)<=c*c;
}
bool in_rect(int x,int y,int a,int b,int c,int d){//点是否在矩形内 
	return (a<=x&&x<=c&&b<=y&&y<=d);
}
bool cross(int x,int ya,int yb,int y,int xa,int xb){//垂直两边是否相交 
	return (xa<=x&&x<=xb&&ya<=y&&y<=yb);
}
//两矩形是否相交，第一个矩形取与x轴平行的边，第二个矩形取与y轴平行的边
bool check_cross(int i,int j){
	return 
	cross(a[i].a,a[i].b,a[i].d,a[j].b,a[j].a,a[j].c)||
	cross(a[i].a,a[i].b,a[i].d,a[j].d,a[j].a,a[j].c)||
	cross(a[i].c,a[i].b,a[i].d,a[j].b,a[j].a,a[j].c)||
	cross(a[i].c,a[i].b,a[i].d,a[j].d,a[j].a,a[j].c);
}
bool check(int i,int j){//判光学元件之间相交 
	if(a[i].op==2&&a[j].op==1)return check(j,i);//把圆换到第一个 
	else if(a[i].op==1&&a[j].op==1)//两圆，判圆心间距离 
	return (a[i].a-a[j].a)*(a[i].a-a[j].a)+(a[i].b-a[j].b)*(a[i].b-a[j].b)<=(a[i].c+a[j].c)*(a[i].c+a[j].c);
	else if(a[i].op==1&&a[j].op==2)//圆与矩形，判是否在四个圆或两个长方形内 
	return  in_circle(a[i].a,a[i].b,a[j].a,a[j].b,a[i].c)||
	in_circle(a[i].a,a[i].b,a[j].a,a[j].d,a[i].c)||
	in_circle(a[i].a,a[i].b,a[j].c,a[j].b,a[i].c)||
	in_circle(a[i].a,a[i].b,a[j].c,a[j].d,a[i].c)||
	in_rect(a[i].a,a[i].b,a[j].a,a[j].b-a[i].c,a[j].c,a[j].d+a[i].c)||
	in_rect(a[i].a,a[i].b,a[j].a-a[i].c,a[j].b,a[j].c+a[i].c,a[j].d);
	else return check_cross(i,j)||check_cross(j,i);//两个矩形，记得换位再判一遍。 
}
bool check2(int i,int y){//判光学元件与通道是否相交 
	if(a[i].op==2)return (a[i].b<=y&&y<=a[i].d);
	else return (a[i].b-a[i].c<=y&&y<=a[i].b+a[i].c);
}
signed main()
{
	ios::sync_with_stdio(0);
	init();
	cin>>xx>>yy>>n;s=0;t=n*2+1;
	for(int i=1;i<=n;i++){
		cin>>a[i].op>>a[i].a>>a[i].b>>a[i].c;
		if(a[i].op==2)cin>>a[i].d;
	}
	for(int i=1;i<=n;i++)add(i,i+n,1);//入点连出点 
	for(int i=1;i<=n;i++){
		for(int j=i+1;j<=n;j++){
			if(check(i,j))add(i+n,j,INF),add(j+n,i,INF);//i的出点连j的入点 
		}
	}
	for(int i=1;i<=n;i++){
		if(check2(i,0))add(s,i,INF);//s连i的入点 
		if(check2(i,yy))add(i+n,t,INF);//i连t的出点 
	}
	cout<<dinic();
}
```
