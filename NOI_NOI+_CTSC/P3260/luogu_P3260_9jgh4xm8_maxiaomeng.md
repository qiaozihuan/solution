前置知识：网络流、高中数学知识。
# 做法
注意到光源的位置和角度随便，所以相当于光像声音一样四面八方无孔不入，因此只要通道左右两端连通，光线就能通过。

而通道左右两端连通等同于上下边界不能通过图形连通。删除最少的图形使上下边界不连通，是经典的最小割问题，可以转换成最大流用 Dinic 算法解决。

由于最小割的建边其它题解已经说得很清楚，这里不再赘述。因此这里主要说如何判断图形是否相交。

首先注意到重合和包含关系的边是没有用的，因此这里的相交是指图形的边界相交但不重合。

接下来发现矩形可以拆成四条线段，因此转化为判断以下三类图形是否相交：
* 线段和线段。
* 线段和圆。
* 圆和圆。
## 线段和线段
这种情况最为简单，按照两个线段是平行（共线）还是垂直分类讨论：
* 平行（共线）时要求共线且两线段区间有交。
* 垂直则令两线段方程为 $x=a$ 和 $y=b$，判断唯一可能交点 $(a,b)$ 是否在两线段上即可。
## 线段和圆
不妨设线段是水平的（垂直的类似），联立线段和圆的方程：
$$\begin{equation*}
    \begin{cases}
        y = d \\
        (x-a)^2+(y-b)^2=c^2
    \end{cases}
\end{equation*}$$
代入消 $y$ 得：
$$(x-a)^2+(d-b)^2=c^2$$
配方：
$$(x-a)^2=c^2-(d-b)^2$$
然后如果 $c^2-(d-b)^2<0$ 则无解，否则：
$$x_{1,2}=a\pm\sqrt{c^2-(d-b)^2}$$
判断是否至少一个点在线段上即可。
## 圆和圆
这类情况最为复杂，还是先联立方程：
$$\begin{equation*}
    \begin{cases}
        (x-a)^2+(y-b)^2=c^2 \\
        (x-d)^2+(y-e)^2=f^2
    \end{cases}
\end{equation*}$$
化简得：
$$\begin{equation*}
    \begin{cases}
        x^2+y^2-2ax-2by+a^2+b^2-c^2=0 \\
        x^2+y^2-2dx-2ey+d^2+e^2-f^2=0
    \end{cases}
\end{equation*}$$
上减下消去二次项，得到一元一次方程：
$$2(d-a)x+2(e-b)y+a^2+b^2-c^2-d^2-e^2+f^2=0$$

不妨假设 $b-e\ne 0$。因为如果 $b-e=0$，则可将 $x,y$ 互换。如果 $a-d$ 也等于 $0$，则 $f^2-c^2=0$，两个圆完全重合，无需考虑。

变形为：
$$y=\frac{-(a^2+b^2-c^2-d^2-e^2+f^2)-2(d-a)x}{2(e-b)}$$
将这东西代入第一条二次方程，得：
$$(x-a)^2+[\frac{-(a^2+b^2-c^2-d^2-e^2+f^2)-2(d-a)x}{2(e-b)}-b]^2=0$$
整理得：
$$\frac{a^2-2ad+b^2-2be+d^2+e^2}{b^2-2be+e^2}x^2+\frac{-a^3+a^2d-ab^2+2abe+ac^2+ad^2-ae^2-af^2-b^2d+2bde-c^2d-d^3-de^2+df^2}{b^2-2be+e^2}x+\frac{a^4+2a^2b^2-4a^2be-2a^2c^2-2a^2d^2+2a^2e^2+2a^2f^2+b^4-4b^3e-2b^2c^2+2b^2d^2+6b^2e^2-2b^2f^2+4bc^2e-4bd^2e-4be^3+4bef^2+c^4+2c^2d^2-2c^2e^2-2c^2f^2+d^4+2d^2e^2-2d^2f^2+e^4-2e^2f^2+f^4}{4b^2-8be+4e^2}=0$$
这是个关于 $x$ 的一元二次方程（由假设不难算出二次项系数非零，此处省略推导过程），判断它是否有解要计算判别式：
$$\Delta=(\frac{-a^3+a^2d-ab^2+2abe+ac^2+ad^2-ae^2-af^2-b^2d+2bde-c^2d-d^3-de^2+df^2}{b^2-2be+e^2})^2-4\frac{a^2-2ad+b^2-2be+d^2+e^2}{b^2-2be+e^2}\cdot \frac{a^4+2a^2b^2-4a^2be-2a^2c^2-2a^2d^2+2a^2e^2+2a^2f^2+b^4-4b^3e-2b^2c^2+2b^2d^2+6b^2e^2-2b^2f^2+4bc^2e-4bd^2e-4be^3+4bef^2+c^4+2c^2d^2-2c^2e^2-2c^2f^2+d^4+2d^2e^2-2d^2f^2+e^4-2e^2f^2+f^4}{4b^2-8be+4e^2}$$
通分得：
$$\Delta=\frac{-4a^4b^4+16a^4b^3e-24a^4b^2e^2+16a^4be^3-4a^4e^4+16a^3b^4d-64a^3b^3de+96a^3b^2de^2-64a^3bde^3+16a^3de^4-8a^2b^6+48a^2b^5e+8a^2b^4c^2-24a^2b^4d^2-120a^2b^4e^2+8a^2b^4f^2-32a^2b^3c^2e+96a^2b^3d^2e+160a^2b^3e^3-32a^2b^3ef^2+48a^2b^2c^2e^2-144a^2b^2d^2e^2-120a^2b^2e^4+48a^2b^2e^2f^2-32a^2bc^2e^3+96a^2bd^2e^3+48a^2be^5-32a^2be^3f^2+8a^2c^2e^4-24a^2d^2e^4-8a^2e^6+8a^2e^4f^2+16ab^6d-96ab^5de-16ab^4c^2d+16ab^4d^3+240ab^4de^2-16ab^4df^2+64ab^3c^2de-64ab^3d^3e-320ab^3de^3+64ab^3def^2-96ab^2c^2de^2+96ab^2d^3e^2+240ab^2de^4-96ab^2de^2f^2+64abc^2de^3-64abd^3e^3-96abde^5+64abde^3f^2-16ac^2de^4+16ad^3e^4+16ade^6-16ade^4f^2-4b^{8}+32b^{7}e+8b^6c^2-8b^6d^2-112b^6e^2+8b^6f^2-48b^5c^2e+48b^5d^2e+224b^5e^3-48b^5ef^2-4b^4c^4+8b^4c^2d^2+120b^4c^2e^2+8b^4c^2f^2-4b^4d^4-120b^4d^2e^2+8b^4d^2f^2-280b^4e^4+120b^4e^2f^2-4b^4f^4+16b^3c^4e-32b^3c^2d^2e-160b^3c^2e^3-32b^3c^2ef^2+16b^3d^4e+160b^3d^2e^3-32b^3d^2ef^2+224b^3e^5-160b^3e^3f^2+16b^3ef^4-24b^2c^4e^2+48b^2c^2d^2e^2+120b^2c^2e^4+48b^2c^2e^2f^2-24b^2d^4e^2-120b^2d^2e^4+48b^2d^2e^2f^2-112b^2e^6+120b^2e^4f^2-24b^2e^2f^4+16bc^4e^3-32bc^2d^2e^3-48bc^2e^5-32bc^2e^3f^2+16bd^4e^3+48bd^2e^5-32bd^2e^3f^2+32be^{7}-48be^5f^2+16be^3f^4-4c^4e^4+8c^2d^2e^4+8c^2e^6+8c^2e^4f^2-4d^4e^4-8d^2e^6+8d^2e^4f^2-4e^{8}+8e^6f^2-4e^4f^4}{(b^2-2be+e^2)^2\cdot(4b^2-8be+4e^2)}$$
解不等式 $\Delta\ge 0$ 需要先对 $\Delta$ 的分子（由假设同样易得分母恒大于零）进行因式分解：
$$-4(b-e)^4(a^2-2ad+b^2-2be-c^2-2cf+d^2+e^2-f^2)(a^2-2ad+b^2-2be-c^2+2cf+d^2+e^2-f^2)$$

根据前面假设，$(b-e)^4>0$，因此只要 $(a^2-2ad+b^2-2be-c^2-2cf+d^2+e^2-f^2)(a^2-2ad+b^2-2be-c^2+2cf+d^2+e^2-f^2)\le0$ 即可。

:::success[code]
```cpp
// 1: 源点
// i+i: i入
// i+i+1: i出
// n+n+2: 汇点 
#include<bits/stdc++.h>
#define int long long
#define float long double
#define pr pair<int,int>
#define fi first
#define se second
#define SRC 1
#define DST (n+n+2)
#define IN(i) ((i)+(i))
#define OUT(i) ((i)+(i)+1)
#define endl '\n'
using namespace std;
const int N=300005;
int n,x,y,cnt,head[N],dis[N];
struct object{
	float o,x,y,z,w; // o=0 为线段，o=1 为圆
	object(){
		o=x=y=z=w=0;
	}
	object(float O,float X,float Y,float Z,float W){
		o=O,x=X,y=Y,z=Z,w=W;
	}
};
struct line{
	float o,l,r,x,y; // o=0 为竖线，有 x，o=1 为横线，有 y
	line(){
		o=l=r=x=y=0;
	}
	line(float O,float L,float R,float X,float Y){
		o=O,l=L,r=R,x=X,y=Y;
		if(l>r)swap(l,r);
	}
};
struct node{
	int v,w,nxt,inv;
}g[N];
const double eps=1e-9;
struct point{ // 点
	float x,y;
	point(){
		x=y=0;
	}
	point(float x,float y){
		this->x=x;
		this->y=y;
	}
};
inline void addedge(int u,int x){
	g[x].nxt=head[u];
	head[u]=x;
}
inline void add(int u,int v,int w){
	++cnt;
	g[cnt].v=v;
	g[cnt].w=w;
	g[cnt].inv=cnt+1;
	addedge(u,cnt);
	++cnt;
	g[cnt].v=u;
	g[cnt].w=0;
	g[cnt].inv=cnt-1;
	addedge(v,cnt);
}
queue<int> q;
inline bool bfs(){
	for(int i=SRC;i<=DST;i++) dis[i]=0;
	dis[SRC]=1;
	queue<int>().swap(q);
	q.push(SRC);
	while(!q.empty()){
		int u=q.front();
		q.pop();
		if(u==DST) return 1;
		for(int i=head[u];i;i=g[i].nxt){
			int v=g[i].v,w=g[i].w,inv=g[i].inv;
			if(!dis[v]&&w){
				dis[v]=dis[u]+1;
				q.push(v);
			}
		}
	}
	return 0;
}
int dfs(int X,int Y){
	if(X==DST||!Y) return Y;
	int flow=0;
	for(int i=head[X];i && flow<Y;i=g[i].nxt){
		int v=g[i].v,w=g[i].w,inv=g[i].inv;
		if(w&&dis[v]==dis[X]+1){
			int r=dfs(v,min(Y-flow,w));
			if(r){
				g[i].w-=r;
				g[inv].w+=r;
				flow+=r;
			}
		}
	}
	return flow;
}
inline int dinic(){
	int r=0;
	while(bfs()){
		r+=dfs(SRC,0x3f3f3f3f3f3f3f3f);
	}
	return r;
}
// 以上为 Dinic 模板
inline bool gpl(point p,line l){ // 判断点是否在线段上
	if(l.o)return l.l<=p.x&&p.x<=l.r&&l.y-eps<=p.y&&p.y<=l.y+eps;
	return l.l<=p.y&&p.y<=l.r&&l.x-eps<=p.x&&p.x<=l.x+eps;
}
inline bool gll(line a,line b){ // 判断线是否相交
	if(a.o!=b.o){ // 垂直
		if(a.o>b.o)swap(a,b);
		point p(a.x,b.y);
		return gpl(p,a)&&gpl(p,b); // 还需判断是否在线段上
	}
	bool f=0; // 共线
	if(a.o)f=a.y-b.y>=-eps&&a.y-b.y<=eps;
	else f=a.x-b.x>=-eps&&a.x-b.x<=eps;
	return max(a.l,b.l)<=min(a.r,b.r)&&f;
}
inline bool gcc(object A,object B){ // 判断圆和圆是否相交
	float a=A.x,b=A.y,c=A.z,d=B.x,e=B.y,f=B.z;
	return -(a*a-2*a*d+b*b-2*b*e-c*c-2*c*f+d*d+e*e-f*f)*(a*a-2*a*d+b*b-2*b*e-c*c+2*c*f+d*d+e*e-f*f)>=0; // 直接套用刚才推出的公式
}
inline bool glc(line L,object C){ // 判断线段和圆是否相交
	if(!L.o){ // 竖线
		float a=C.x,b=C.y,c=C.z,d=L.x;
		float delta=c*c-(d-a)*(d-a); // 判别式
		if(delta<0)return 0; // 无解
		return gpl(point(d,b+sqrt(delta)),L)||gpl(point(d,b-sqrt(delta)),L); // 还需判断是否在线段上
	}
	float a=C.x,b=C.y,c=C.z,d=L.y; // 横线，同理
	float delta=c*c-(d-b)*(d-b);
	if(delta<0)return 0;
	return gpl(point(a+sqrt(delta),d),L)||gpl(point(a-sqrt(delta),d),L);
}
inline line edge(object R,int p){ // 获取矩形的某条边
	float w=R.w,x=R.x,y=R.y,z=R.z;
	if(p==0)return line(1,x,z,0,y);
	if(p==1)return line(1,x,z,0,w);
	if(p==2)return line(0,y,w,x,0);
	return line(0,y,w,z,0);
}
inline bool grr(object R1,object R2){ // 判断两矩形是否相交：直接 4*4 枚举两矩形的任一条边
	return gll(edge(R1,0),edge(R2,0))||gll(edge(R1,0),edge(R2,1))||gll(edge(R1,0),edge(R2,2))||gll(edge(R1,0),edge(R2,3))||gll(edge(R1,1),edge(R2,0))||gll(edge(R1,1),edge(R2,1))||gll(edge(R1,1),edge(R2,2))||gll(edge(R1,1),edge(R2,3))||gll(edge(R1,2),edge(R2,0))||gll(edge(R1,2),edge(R2,1))||gll(edge(R1,2),edge(R2,2))||gll(edge(R1,2),edge(R2,3))||gll(edge(R1,3),edge(R2,0))||gll(edge(R1,3),edge(R2,1))||gll(edge(R1,3),edge(R2,2))||gll(edge(R1,3),edge(R2,3));
}
inline bool grc(object R,object C){ // 判断矩形和圆是否相交：枚举矩形的四条边判断与圆是否相交
	return glc(edge(R,0),C)||glc(edge(R,1),C)||glc(edge(R,2),C)||glc(edge(R,3),C);
}
inline bool cross(object O1,object O2){ // 判断两图形是否相交
	if(!O1.o&&!O2.o)return grr(O1,O2);
	if(O1.o&&O2.o)return gcc(O1,O2);
	if(!O1.o&&O2.o)return grc(O1,O2);
	return grc(O2,O1);
}
float cx,cy;
object obj[N];
inline void input(){
	cin>>cx>>cy>>n;
	for(int i=1;i<=n;i++){
		int o;
		float x,y,z,w=0;
		cin>>o>>x>>y>>z;
		if(o&1){
		}else{
			cin>>w;
		}
		obj[i]=object(o&1,x,y,z,w); // 输入图形
	}
	obj[n+1]=object(0,-1e18,cy,cx,1e18); // 上下边界当矩形，注意边界的 x 是有范围的，否则无法通过讨论区的 hack
	obj[n+2]=object(0,-1e18,-1e18,cx,0);
}
inline void buildgraph(){ // 建图
	for(int i=1;i<=n;i++){
		add(IN(i),OUT(i),1); // 入点和出点建立容量为 1 的边
		if(cross(obj[n+1],obj[i])){ // 图形和上下边界相交，建立不可割边
			add(SRC,IN(i),0x3f3f3f3f);
		}
		if(cross(obj[n+2],obj[i])){
			add(OUT(i),DST,0x3f3f3f3f);
		}
		for(int j=1;j<i;j++){
			if(!cross(obj[i],obj[j]))continue;
			add(OUT(i),IN(j),0x3f3f3f3f); // 两个相交的图形间建立不可割边
			add(OUT(j),IN(i),0x3f3f3f3f);
		}
	}
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
	input(); // 输入
	buildgraph(); // 建图
	cout<<dinic(); // 跑 Dinic
    return 0;
}
```
:::
