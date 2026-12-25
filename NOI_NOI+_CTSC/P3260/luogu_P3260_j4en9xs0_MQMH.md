6h，整整 6h 啊，终于调出来了（哭泣）

回归正题。

# 分析

看到题面就知道是一道十分（十分十分）恶心的题。

在解决本题之前有个命题要知道：**水能过的地方光线就能通过**。

也就是说，本题的目标为，**拿走最少的仪器，使通道内有哪怕一丁点空隙**。

在思考发现，我们可以把通道的上边与下边看作**汇点（下称 $t$）** 与 **源点（下称 $s$）**

把每个仪器当点，如果两个仪器之间有交接，就连边，然后拆点跑最小割。

为什么这样做？

其实很好理解。我们把连在仪器的仪器连边，如果与通道上下有交接就连边，当 $s$ 能到达 $t$ 时，就相当于有连在一起的仪器完全堵住了通道，割掉最少的点就等于取走最少的仪器使通道左右连通。

但是，接下来才是最恶心的地方。

# 判断图形相交（情绪激动

这一点我弄了很久（5h），在尝试了多种办法后发现还是分类讨论比较正确且好理解。

## 1.两个都是圆形

特别简单，我们只要求出两圆心的距离并判断两个圆的半径和是否大于等于两圆心距离就行（这个不懂还是先学好课内数学吧）

## 2.两个都是矩形

这个也是简单的分类讨论，大概就是枚举这两个矩形的每一条边，看他们相不相交，我写的比较长，事实上可以很短。

## 3.一圆一方

这个可以分三种讨论：

### 1.矩形的某点在圆内

我们可以把一个顶点看作半径为 $0$ 的圆，然后同上求圆相交的方法做。 

### 2.圆与矩形的某边相交

这个也简单，我们可以枚举矩形每条边，然后再判断圆与矩形的位置（自己想想，简单的很），不理解看图：

![](https://cdn.luogu.com.cn/upload/image_hosting/4xw0oblb.png)

当圆心与某边垂直距离不超过半径且圆心坐标在矩形坐标范围内，则圆方相交。

### 3.圆心在矩形内

这个直接判断就行了，简单

接下来......

# 巨恶心的细节

1.完全在通道外的图形没有用，把它扔掉（挂两发）

2.如果你 WA 6，7 记得把所有变量初始成 $0$（从第一发挂到 AC）

3.开 **long double** （没挂，但有人会挂）

4.把算式写对（调不死我）

看看代码：


```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define ld long double
void write(ll x) {static ll sta[35];ll top = 0;do {sta[top++] = x % 10, x /= 10;} while (x);while (top) putchar(sta[--top] + 48);}
ll read() {ll x = 0, w = 1;char ch = 0;while (ch < '0' || ch > '9') {  if (ch == '-') w = -1;ch = getchar();}while (ch >= '0' && ch <= '9') {x = x * 10 + (ch - '0'); ch = getchar(); }return x * w; }
const ll N=5e3+10,M=2e6+10,inf=0x3f3f3f3f;
ll to[M<<1],nxt[M<<1],w[M<<1],bh[N],tot=1;
ll head[N],st[N];
bool vis[N];
inline void add(ll u,ll v,ll z){
	to[++tot]=v;
	nxt[tot]=bh[u];
	w[tot]=z;
	bh[u]=tot;
//	cout<<u<<" "<<v<<" "<<z<<'\n';
	to[++tot]=u;
	nxt[tot]=bh[v];
	w[tot]=0;
	bh[v]=tot;
}
ll s,t;
inline bool bfs(){
	for(ll i=s;i<=t;i++){
		head[i]=bh[i];
		vis[i]=0;
		st[i]=0;
	}
	queue<ll>q;
	q.push(s);
	st[s]=0;vis[s]=1;
	while(q.size()){
		ll u=q.front();q.pop();
//		cout<<u<<'\n';
		vis[u]=0;
		for(ll i=bh[u];i;i=nxt[i]){
			ll v=to[i];
			if(w[i]&&!st[v]&&v!=s){
				st[v]=st[u]+1;
				if(!vis[v]){
					vis[v]=1;
					q.push(v);
				}
			}
		}
	}
	return st[t];
}
ll mxf=0;
ll dic(ll u,ll flow){
//	cout<<u<<" "<<flow<<'\n';
	vis[u]=1;
	if(u==t){
		mxf+=flow;return flow;
	}
	ll zy=0;
	for(ll i=head[u];i&&flow;i=nxt[i]){
		ll v=to[i];head[u]=i;
		if(w[i]&&(!vis[v]||v==t)&&st[v]==st[u]+1){
			ll jb=dic(v,min(w[i],flow));
			w[i]-=jb,w[i^1]+=jb;
			zy+=jb;flow-=jb;
			if(!flow)break;
		}
	}
	vis[u]=0;
	return zy;
}
//以上本人优质dinic板子 
struct zb{
	ld x,y;
	void csh(){
		x=y=0;
	}
};
zb getzb(zb u1,zb u2,zb v1,zb v2){//交点坐标公式 
	ld a1,a2,a3,b1,b2,b3;
	ld t;
	zb ans;ans.csh();
	a1=v2.y-v1.y;
	a2=v1.y-u1.y;
	a3=u2.y-u1.y;
	b1=v2.x-v1.x;
	b2=v1.x-u1.x;
	b3=u2.x-u1.x;
	t=(a3*b2-a2*b3)/(a1*b3-a3*b1);
	ans.x=(v2.x-v1.x) * t + v1.x;
	ans.y=(v2.y-v1.y) * t + v1.y;
	return ans;
}
ld len(zb u,zb v){//两点长度公式 
	return sqrtl((u.x-v.x)*(u.x-v.x)+(u.y-v.y)*(u.y-v.y));
}
//ld abs(ld jb){
//	if(jb>0)return jb;
//	else return -jb;
//}
struct yj{
	ll zt;ld x1,y1,x2,y2;ld x,y,r;
	void csh(){
		zt=x1=y1=x2=y2=0;
		x=y=r=0;
	}
}jjbb[N];
ld cx,cy;ll n;
zb A,B,C,D;
bool checkf(yj u,yj v){//方 
	zb jd;
	// u左v上 
	jd=getzb((zb){u.x1,u.y1},(zb){u.x1,u.y2},(zb){v.x2,v.y2},(zb){v.x1,v.y2});
	if(u.y1<=jd.y&&jd.y<=u.y2&&v.x1<=jd.x&&jd.x<=v.x2)return 1;
	//u左v下 
	jd=getzb((zb){u.x1,u.y1},(zb){u.x1,u.y2},(zb){v.x1,v.y1},(zb){v.x2,v.y1});
	if(u.y1<=jd.y&&jd.y<=u.y2&&v.x1<=jd.x&&jd.x<=v.x2)return 1;
	//u右v上
	jd=getzb((zb){u.x2,u.y1},(zb){u.x2,u.y2},(zb){v.x2,v.y2},(zb){v.x1,v.y2});
	if(u.y1<=jd.y&&jd.y<=u.y2&&v.x1<=jd.x&&jd.x<=v.x2)return 1;
	//u右v下
	jd=getzb((zb){u.x2,u.y1},(zb){u.x2,u.y2},(zb){v.x1,v.y1},(zb){v.x2,v.y1});
	if(u.y1<=jd.y&&jd.y<=u.y2&&v.x1<=jd.x&&jd.x<=v.x2)return 1; 
	
	//u上v左
	jd=getzb((zb){u.x1,u.y2},(zb){u.x2,u.y2},(zb){v.x1,v.y2},(zb){v.x1,v.y1});
	if(u.x1<=jd.x&&jd.x<=u.x2&&v.y1<=jd.y&&jd.y<=v.y2)return 1;
	//u上v右
	jd=getzb((zb){u.x1,u.y2},(zb){u.x2,u.y2},(zb){v.x2,v.y2},(zb){v.x2,v.y1});
	if(u.x1<=jd.x&&jd.x<=u.x2&&v.y1<=jd.y&&jd.y<=v.y2)return 1;
	//u下v左
	jd=getzb((zb){u.x1,u.y1},(zb){u.x2,u.y1},(zb){v.x1,v.y2},(zb){v.x1,v.y1});
	if(u.x1<=jd.x&&jd.x<=u.x2&&v.y1<=jd.y&&jd.y<=v.y2)return 1;
	//u下v右
	jd=getzb((zb){u.x1,u.y1},(zb){u.x2,u.y1},(zb){v.x2,v.y2},(zb){v.x2,v.y1});
	if(u.x1<=jd.x&&jd.x<=u.x2&&v.y1<=jd.y&&jd.y<=v.y2)return 1;
	return 0;
}
bool checky(yj u,yj v){//圆 
	return len((zb){u.x,u.y},(zb){v.x,v.y})<=u.r+v.r;
}
bool checkyf(yj u,yj v){//圆方 
	//点 
	yj dian;dian.csh();
	//左下 
	dian.x=v.x1;dian.y=v.y1;
	if(checky(u,dian))return 1;
	//左上
	dian.x=v.x1;dian.y=v.y2;
	if(checky(u,dian))return 1;
	//右下 
	dian.x=v.x2;dian.y=v.y1;
	if(checky(u,dian))return 1;
	//右上
	dian.x=v.x2;dian.y=v.y2;
	if(checky(u,dian))return 1;
	
	//左边 
	if(abs(v.x1-u.x)<=u.r&&v.y1<=u.y&&u.y<=v.y2)return 1;
	//右边 
	if(abs(v.x2-u.x)<=u.r&&v.y1<=u.y&&u.y<=v.y2)return 1;
	//上边 
	if(abs(v.y2-u.y)<=u.r&&v.x1<=u.x&&u.x<=v.x2)return 1;
	//下边 
	if(abs(v.y1-u.y)<=u.r&&v.x1<=u.x&&u.x<=v.x2)return 1;
	
	//圆心
	if(v.x1<=u.x&&u.x<=v.x2&&v.y1<=u.y&&u.y<=v.y2)return 1;
	return 0; 
}
inline bool pand(yj u,yj v){//判断相交 
	if(!u.zt||!v.zt)return 0;
	if(u.zt==v.zt){
		if(u.zt==1){
			return checky(u,v);
		}else{
			return checkf(u,v);
		}
	}else{
		if(u.zt==1){
			return checkyf(u,v);
		}else return checkyf(v,u);
	}
	//分讨 
} 
//zuoxia x1,y1 zuoshang x1,y2
//youxia x2,y1 youshang x2,y2
int main(){
	cx=read();cy=read();n=read();
	s=0;t=n*2+1;
	for(ll i=1;i<=n;i++){
		ll zt=read();
		jjbb[i].zt=zt;
		ll ui=i,uo=i+n;
		add(ui,uo,1);
		if(zt==1){
			jjbb[i].x=read(),jjbb[i].y=read(),jjbb[i].r=read();
			if((ld)abs(cy-jjbb[i].y)<=jjbb[i].r)add(uo,t,inf);
			if((ld)abs(jjbb[i].y)<=jjbb[i].r)add(s,ui,inf);
		}else{
			jjbb[i].x1=read();jjbb[i].y1=read();jjbb[i].x2=read();jjbb[i].y2=read();
			if(jjbb[i].y1<=0&&jjbb[i].y2>=0)add(s,ui,inf);
			if(jjbb[i].y1<=cy&&jjbb[i].y2>=cy)add(uo,t,inf);
		}
		//判断与上面或下面相交 
		if((jjbb[i].x1>cx&&)){
			jjbb[i].csh();
			
		}//没用的东西~ 
	}
	for(ll i=1;i<=n;i++){
		for(ll j=1;j<=n;j++){
			if(i==j)continue;
			ll uo=i+n,vi=j;
			bool flag=pand(jjbb[i],jjbb[j]);
//			cout<<i<<' '<<j<<' '<<flag<<'\n';
			if(!flag)continue;
			add(uo,vi,inf);
		}
	}//判断相交，记住是双向边 
	while(bfs()){
		vis[t]=1;
		while(vis[t]){
			memset(vis,0,sizeof vis);
			dic(s,inf);
		}
	}
	cout<<mxf;
}
//PURE MEMORY 
```

本人第一黑题解，也是第一道独立完成的黑，thankyou for your reading。
