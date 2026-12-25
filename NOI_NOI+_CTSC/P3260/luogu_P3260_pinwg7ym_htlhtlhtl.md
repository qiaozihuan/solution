## 前言
~~看过我题解的人都知道，我的解析是保姆级的~~\
首 A 黑题，发篇题解纪念一下。
## 正片开始
### 有关于光能否通过的物理结论
首先是一个大家都在说~~但没人知道为啥~~的结论：**水/空气能通过的地方，光就能通过。**\
我知道不少人对该结论有所质疑，题解区也确实存在很多伪证。~~证明我反正是不会证~~这里主要回应一下我周围某些人提出的**彭罗斯房间**：
- 彭罗斯房间是点光源，本题可以认为是线光源
- 彭罗斯房间说的是完全照亮，和能否通过好像是两回事
- 构造彭罗斯房间用到了凹面的椭圆（理论上你可以用无限个圆形摆成一个凹面椭圆，但本题中只有 $300$ 个，而且坐标和半径都是整数）））

反正暂且认为该结论是正确的，毕竟这也不是考察 OI 能力的重点。实在不行你把题目当成水流通道就完事儿了。

### 网络最小割

综上，要保证元件之间有空隙。什么叫作有空隙呢？\
就是不存在如下情况：通道的顶面通过依次相连的若干个元件后，连上了通道底面。\
Like this:

![看到我说明图片崩了](https://cdn.luogu.com.cn/upload/image_hosting/4wj0lgtb.png)

注意到箭头长得和有向图的边差不多。于是乎联想到图论。需要去掉最小数目的元件使上下不联通，很容易想起一个叫最小割（等于最大流）的东西。\
具体而言，将通道顶面视为源点，底面视作汇点（反之亦可），将源点连向与通道顶相交的元件，将与通道底相交的元件连向汇点，相交的元件之间连边，跑一个 dicnic 最大流即可。

注意：
- 最小割算的是边，因此要**拆点**，把每个点拆成入点跟出点，入点到出点连一条容量为 $1$ 的边，其他所有边容量都是 $\infty$（你只能改变一个元件在不在，不能改变元件在这时和其他原件的相交关系这一客观事实）。
- 上图中我的箭头画的是单向的，实际建图时相交的元件应当互相连边。

那么本题的重点肯定不是网络流的模板。

### 元件相交判定

大家都说这玩意儿恶心。其实~~确实~~也还好，至少我只调了一个小时左右。（提交了好几次只是因为数组开小了。。。）

首先，只要判断**元件的边缘相不相交**就完事了，因为两个具有完全包含关系的元件并不需要连边（确切地讲，里面那个元件甚至不会产生任何贡献）。

那么就是三个问题：
#### 圆圆相交
距离小于等于两者半径之和，两圆就相交。这个大家都知道。
#### 矩形和矩形相交
根据前人的经验，应该判断边交不交，而不是点有没有被包含。\
我个人是这样做的，感觉好写：\
最简单的思考方式是，判断两个矩形的四条边两两相不相交。进一步，很显然横边只跟竖边相交，因此有如下几种相交关系：

![图2](https://cdn.luogu.com.cn/upload/image_hosting/lxh43d85.png)

**交换红绿矩形后还要再判断一遍。**\
上图其实画得不全面，导致你可能以为有算重复的情况。事实上这 $4\times 2$ 种判定基本上一个都省不了，否则可以被 Hack。**但本题数据很水，过了不代表你一定判全了（比如我之前就没判全，还是写这篇题解的时候更正的）。**

况且这些判定代码实现并不复杂，只有红顶、红底、绿左、绿右四种边，可以考虑写一个线段相交的判定函数。`swap()` 一下两个矩形就可以复制粘贴了。

#### 圆和矩形相交
乍一看很复杂，其实也非常简单：只需要写一个线段和圆的相交函数，然后看看圆跟矩形的四条边相不相交就可以了。

所以来写线段和圆的相交函数。\
首先看圆心到线段的垂直距离，线段都是水平或竖直的，所以非常简单。\
显然，如果这个距离超过半径了，那两者一定毫不相干。
那这个距离不超过半径，两者就一定相交吗？也不一定，这条线段可以在圆的左边和右边。\
我们可以考虑这样计算：\
**找到圆和这条线段所在的直线的截线，然后看线段与截线有没有重合的部分**。截线和线段 $y$ 坐标相同，所以只需判断 $x$ 坐标的区间有没有交集就行了。

![图3](https://cdn.luogu.com.cn/upload/image_hosting/tlgy8hyh.png)

如何计算截线呢？也很简单（以线段水平为例）：

![图4](https://cdn.luogu.com.cn/upload/image_hosting/hhfjzyah.png)

如图，设圆心坐标为 $(x,y)$，线段为 $(x_1,y_1)\to(x_2,y_2)$，其中 $y_1=y_2$。\
从圆心向截线 $AB$ 作垂线，垂足为 $G$。显然该垂线长度为 $|y_1-y|$，记作 $dy$。\
由勾股定理，易知 $AG=BG=\sqrt{r^2-dy^2}$，该长度记作 $dx$ ~~微积分乱入~~。\
所以 $A(x-dx)$，$B(x+dx)$。\
你发现截线的两端都有了，很容易判断原线段与截线是否相交，而且当截线在圆心下方时，计算没有任何区别。\
线段竖直时同理，复制粘贴后字母 $x$ 都改成 $y$，$y$ 改成 $x$ 即可。\
然后你就做完啦！
## ACcode
记得：数组要开够、变量要 `double`。\
[这个 Hack 能过](https://www.luogu.com.cn/discuss/216570)。
```cpp
#include<bits/stdc++.h>
#define int long long
#define dbl double
using namespace std;
const int inf=3e12;
const int MAXN=1e6+5;//因为数组老是开小，一怒之下...... 不会 MLE 就行 
int n,s,t;//元件数量、源点和汇点
//---------------------------dicnic 网络最大流模板 
int head[MAXN];
struct edge{
	int to,nxt,w;
}e[MAXN];
int o=1;
void add(int u,int v,int w){
	e[++o]={v,head[u],w};head[u]=o;
	swap(u,v);
	e[++o]={v,head[u],0};head[u]=o;
}
int d[MAXN];
bool bfs(){
	queue<int> q;
	for(int i=1;i<=t;++i) d[i]=-1;
	d[s]=0;
	q.push(s);
	while(!q.empty()){
		int k=q.front();
		q.pop();
		for(int i=head[k];i;i=e[i].nxt){
			int v=e[i].to;
			if(d[v]==-1&&e[i].w){
				d[v]=d[k]+1;
				q.push(v);
			}
		}
	}
	return d[t]!=-1;
}
int h[MAXN];
int dfs(int x,int f){
	if(x==t||!f) return f;
	for(int i=h[x];i;i=e[i].nxt){
		int v=e[i].to,k;
		h[x]=i;
		if(d[v]==d[x]+1&&(k=dfs(v,min(f,e[i].w)))){
			e[i].w-=k;
			e[i^1].w+=k;
			return k;
		}
	}
	return 0;
}
//---------------------------------------

//注：不论线段还是矩形，以下全部保证 x1<x2，y1<y2 
dbl dis(dbl x1,dbl y1,dbl x2,dbl y2){ //距离函数，其实只用到一次 
	return sqrt((x1-x2)*(x1-x2)+(y1-y2)*(y1-y2));
}
struct line{						//为线段准备结构体 
	int op;			//表示线段是水平还是竖直，op==0 为横线，op==1 为竖线。 
	dbl x1,y1,x2,y2;//线段的两端 
	bool operator*(const line &that)const{  //重载乘号用来表示相交(有 this 就有 that，很合理吧)
		line a=*this,b=that;				//把线段重新存成 a 和 b，好写 
		if(a.op==1) swap(a,b);				//确保 a 是横线 
		if(a.x2<b.x1||a.x1>b.x1) return false;	//判断是否相交，这个不多说 
		if(b.y2<a.y1||b.y1>a.y1) return false;
		return true;
	}
	bool inrsct_circle(int x,int y,int r){ //圆和线段的相交函数，对照上面的文字来看就行 
		if(op==0){
			dbl dy=abs(y1-y);
			if(dy>r) return false;
			dbl dx=sqrt(r*r-dy*dy);
			if(x1<=x+dx&&x2>=x-dx) return true;  //判断线段和截线是否有重合部分 
			else return false;
		}
		else{
			dbl dx=abs(x1-x);
			if(dx>r) return false;
			dbl dy=sqrt(r*r-dx*dx);
			if(y1<=y+dy&&y2>=y-dy) return true;
			else return false;
		}
	}
}S,T;		//通道顶和通道底也是线段 
struct obj{  //元件 
	int op;		//元件类型，op==1 是圆，op==2 是矩形，跟题目是一样一样的 
	dbl x,y,r;	//圆需要的圆心坐标和半径 
	dbl x1,y1,x2,y2;//矩形的左下角和右上角。 
	void rin(){		//读入 
		cin>>op;
		if(op==1) cin>>x>>y>>r;
		else cin>>x1>>y1>>x2>>y2;//注意输入的是左下角和右上角！！不要搞错了 
	}
	bool operator*(const obj &that)const{  	//用乘号表示两元件是否相交 
		obj a=*this,b=that;					//把元件重新存成 a 和 b，好写 
		if(a.op==1&&b.op==1){			//圆圆相交 
			return dis(a.x,a.y,b.x,b.y)<=a.r+b.r;
		}
		else if(a.op==2&&b.op==2){  	//矩形和矩形相交 
			bool p=false;//别忘了 x1<x2，y1<y2 
			p|=(line){0,a.x1,a.y2,a.x2,a.y2}*(line){1,b.x1,b.y1,b.x1,b.y2};//红顶绿左 
			p|=(line){0,a.x1,a.y1,a.x2,a.y1}*(line){1,b.x1,b.y1,b.x1,b.y2};//红底绿左 
			p|=(line){0,a.x1,a.y2,a.x2,a.y2}*(line){1,b.x2,b.y1,b.x2,b.y2};//红顶绿右 
			p|=(line){0,a.x1,a.y1,a.x2,a.y1}*(line){1,b.x2,b.y1,b.x2,b.y2};//红底绿右 
			swap(a,b);				//交换红绿矩形 
			p|=(line){0,a.x1,a.y2,a.x2,a.y2}*(line){1,b.x1,b.y1,b.x1,b.y2};//复制粘贴， 
			p|=(line){0,a.x1,a.y1,a.x2,a.y1}*(line){1,b.x1,b.y1,b.x1,b.y2};//一点没改 
			p|=(line){0,a.x1,a.y2,a.x2,a.y2}*(line){1,b.x2,b.y1,b.x2,b.y2};
			p|=(line){0,a.x1,a.y1,a.x2,a.y1}*(line){1,b.x2,b.y1,b.x2,b.y2};
			return p;
		}
		else{							//圆和矩形相交 
			if(a.op==2) swap(a,b);		//确保 a 是圆 
			bool p=false;line e;
			e={0,b.x1,b.y1,b.x2,b.y1};	//矩形的顶边 
			p|=e.inrsct_circle(a.x,a.y,a.r);//这几句也是复制粘贴 
			e={0,b.x1,b.y2,b.x2,b.y2};	//矩形的底边 
			p|=e.inrsct_circle(a.x,a.y,a.r);
			e={1,b.x1,b.y2,b.x1,b.y1};	//矩形的左边(左侧的边) 
			p|=e.inrsct_circle(a.x,a.y,a.r);
			e={1,b.x2,b.y2,b.x2,b.y1};	//矩形的右边 
			p|=e.inrsct_circle(a.x,a.y,a.r);
			return p;
		}
	}
}A[MAXN];			//元件数组 
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>S.x2>>S.y2;		//题目中点 C 的坐标就是通道顶的右端点 
	S.x1=0,S.y1=S.y2;
	T.x1=T.y1=T.y2=0,T.x2=S.x2;
	S.op=T.op=0;			//初始化通道顶和通道底的信息 
	cin>>n;
	s=2*n+1;t=s+1;			//注意有 2*n+2 个点，因为元件要拆点。2*i-1 是入点，2*i 是出点。很常见的写法了。 
	for(int i=1;i<=n;++i) A[i].rin();				//读入元件信息 
	for(int i=1;i<=n;++i) add(2*i-1,2*i,1);			//每个元件的入点连向出点 
	for(int i=1;i<=n;++i){							//判断是否与通道顶/底相交 
		if(A[i].op==1){					//圆元件，用线段里的线段和圆的相交函数判断 
			if(S.inrsct_circle(A[i].x,A[i].y,A[i].r)) add(s,2*i-1,inf);
			if(T.inrsct_circle(A[i].x,A[i].y,A[i].r)) add(2*i,t,inf);
		}
		else{							//矩形元件，只要判断任意一条竖边是否与通道顶/底相交就行 
			if(S*(line){1,A[i].x1,A[i].y1,A[i].x1,A[i].y2}) add(s,2*i-1,inf);
			if(T*(line){1,A[i].x1,A[i].y1,A[i].x1,A[i].y2}) add(2*i,t,inf);
		}
	}
	for(int i=1;i<=n;++i){
		for(int j=1;j<i;++j){			//相交的元件之间连边。上面写得麻烦，下面可就好写了 
			if(A[i]*A[j]) add(2*i,2*j-1,inf),add(2*j,2*i-1,inf);//出点连向入点哈，别搞错了 
		}
	}
	//------网络流模板 
	int ans=0;
	while(bfs()){
		for(int i=1;i<=t;++i) h[i]=head[i];
		int k;
		while(k=dfs(s,inf)) ans+=k;
	}
	cout<<ans;
	return 0;
}
//也就 160 多行啦。。。 
```

完结撒...太累了撒不动了。\
放在最后：
> 纸上得来终觉浅，绝知此事要躬行。——陆游
