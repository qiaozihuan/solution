半平面交是个阴间的东西，每个题目的一些性质可以导致一般的半平面交减少大量分类讨论。

本题的性质为所有向量排序后，**任意相邻向量的极角差 $<180^\circ$，且最大极角减最小极角 $>180^\circ$**。

扫了一眼题解区，大量东西，尤其是本题不存在的情况，很多人甚至 OI-wiki 都没有提到。

### [任意半平面交 *可能* 的 hack](/problem/U675924)

前置知识：

:::info[判断有向三角形顺时针或逆时针]
$\triangle ABC$ 中 $\overrightarrow{AB},\overrightarrow{BC},\overrightarrow{CA}$ 逆时针转等价于 $\overrightarrow{AB}\times\overrightarrow{BC}>0$。

![](https://cdn.luogu.com.cn/upload/image_hosting/kesthcuo.png?x-oss-process=image/resize,m_lfit,h_170,w_225)
:::
:::info[判断向量是否在点左侧]
考虑这两个有向三角形，左侧为逆时针，右侧为顺时针。

![](https://cdn.luogu.com.cn/upload/image_hosting/4ll9938q.png?x-oss-process=image/resize,m_lfit,h_170,w_225)
:::
:::info[求两个向量的交点]
![](https://cdn.luogu.com.cn/upload/image_hosting/lr2nqmsc.png)

令 $S_1=\overrightarrow{AC}\times\overrightarrow{AB}$，$S_2=\overrightarrow{AB}\times\overrightarrow{AD}$。

$\displaystyle\overrightarrow{OE}=\frac{S_2\overrightarrow{OC}+S_1\overrightarrow{OD}}{S_1+S_2}$，其中 $O(0,0)$。
:::

# 算法介绍

## 半平面交的定义

半平面：一条直线将平面分成两部分，其中一部分为一个半平面。本题解约定考虑**开**半平面交，即两部分均**不包含**这条直线。

半平面交：若干个半平面的交（在所有半平面中的区域）。

本题解约定向量的半平面指向量**左侧**的半平面。

如图，绿色围成的区域为三条黑色向量的半平面交。

![](https://cdn.luogu.com.cn/upload/image_hosting/u9ehu1ms.png)

**开**半平面交可能是：

- 空集（需特判）
- 封闭凸包
- 不封闭凸包，长这样：

![](https://cdn.luogu.com.cn/upload/image_hosting/zgsw0edw.png)

其中绿、蓝色边无限长，且它们对应的向量极角差 $θ\le180^\circ$。

还有一种可能其实是：

- 两平行线之间的部分

可以证明这种情况不可能成为本题的中间过程。

## 转化本题

将每个凸多边形的每一条边按逆时针是为一个向量，求这些向量的半平面交。

## 预处理

将所有的向量按照极角 $a_i$ 从小到大排序。

可以视为按照 `atan2(y,x)` 从小到大排序。

:::warning[`atan2(y,x)` 可不是极角！]
![](https://cdn.luogu.com.cn/upload/image_hosting/tbk3a2og.png)

所以这个按极角排序不是严格按照极角，而是翻转 $180^\circ$ 后的，不过不影响。
:::

**极角相同的只保留最左侧向量**。否则开局一堆平行向量就废了。

## 本题解定义

共 $n$ 个向量；当加入第 $i$ 个向量（以下简称 $\overrightarrow{i}$）时，定义**原图**为向量 $\overrightarrow{1},\overrightarrow{2},...,\overrightarrow{i-1}$ 的半平面交，**新图**为向量 $\overrightarrow{1},\overrightarrow{2},...,\overrightarrow{i}$ 的半平面交。

**打括号的分类是本题不考虑，但一般情况需考虑的。**

## 感性想法

维护从 $a_1$ 开始的构成原图的向量，按照极角顺序。

加入红色向量 $\overrightarrow{i}$。标号表示向量是第几个。

![](https://cdn.luogu.com.cn/upload/image_hosting/i3c2t8ss.png?x-oss-process=image/resize,m_lfit,h_170,w_225)

定义**删尾**：如果 $\overrightarrow{i}$ 在最后两个向量交点上（防止出现长为 $0$ 的边）或左侧，删除最后一个向量。重复执行。

原图还有可能会封闭。

![](https://cdn.luogu.com.cn/upload/image_hosting/9yywlar5.png?x-oss-process=image/resize,m_lfit,h_170,w_225)

定义**删头**：如果 $\overrightarrow{i}$ 在最开始两个向量交点左侧，删除最开始的一个向量。重复执行。

然后插入当前向量。

## 具体做法

使用**双端队列**维护；队列**严格按照极角顺序**维护。

（比如极角顺序为 $330^\circ,0^\circ,30^\circ$ 不合法）。

按极角顺序依次加入向量。**先加入第一条向量。**

判断原图封不封闭：判断队尾极角减队首极角和 $180^\circ$ 的关系等方法。

### 一，原图是封闭凸包

分类讨论。

![](https://cdn.luogu.com.cn/upload/image_hosting/sjy38q6x.png)

1. $\overrightarrow{i}$ 在 $\overrightarrow{1}$ 和 $\overrightarrow{i-1}$ 的交点上或右侧：**不插入** $\overrightarrow{i}$。（最后在队尾判断掉这种向量也是正确的）

2. $\overrightarrow{i}$ 在 $\overrightarrow{1}$ 和 $\overrightarrow{i-1}$ 的交点左侧：删头且删尾，顺序随便，然后  $\overrightarrow{i}$ 插入队尾。

3. 在 2. 的操作中将所有点全删了：最终答案为空集。

### 二，原图是不封闭凸包

如图，考虑从红色点出发的 $\overrightarrow{i}$ 落在那个区域。（相同颜色向量为平移得到）

![](https://cdn.luogu.com.cn/upload/image_hosting/bqn8iyp9.png)

若落在区域 $1,2$ 或 $2,3$ 边界算 $1$ 或 $3$。

由极角顺序和连续性推出：不可能落在区域 $0$。

#### 1. 不曾存在向量落在区域 $3$（含边界）

区域 $1$ 图：

![](https://cdn.luogu.com.cn/upload/image_hosting/i3c2t8ss.png?x-oss-process=image/resize,m_lfit,h_170,w_225)

区域 $2$ 图：

![](https://cdn.luogu.com.cn/upload/image_hosting/9yywlar5.png?x-oss-process=image/resize,m_lfit,h_170,w_225)

先删尾，再删头。插入队尾。

如果在区域 $2$（**含边界**）则**判断无解**。**这个边界是本题最大 hack。**

（边界情况平行向量无交点导致最后统一判断的算法很可能假，建议中途判掉。）

#### 2.（曾存在向量落在区域 $3$（含边界））

**本题不考虑该情况。**

##### 第一个落在区域 $3$（含边界）的向量 $\overrightarrow{i}$

![](https://cdn.luogu.com.cn/upload/image_hosting/qrvzoxki.png?x-oss-process=image/resize,m_lfit,h_170,w_225)

按照 $i,i+1,...,n,1,...,i-1$ 的顺序再跑一次规避这种情况。

如果题目有其他限制也可以预先规避。

:::info[废稿：标记法]
感觉不如重新做。
此时队列为 $2,3,4$，**在原右无限向量和当前向量之间打标记。**

标记的意义为：**删头或删尾不能跨过这条线**。否则 hack 一大堆。

对于所有 $\overrightarrow{i}$ 即之后的向量，发现本质和封闭凸包情况相同。此时队头队尾极角差也超过 $180^\circ$，满足封闭凸包的判定条件。唯一区别就是**有标记**。

但还要特判 $i=2$ 且在边界。反证不如规避法。
:::

#### 3.（$i=2$ 且 $a_i=180^\circ$）

**本题不考虑该情况。**

首先可能直接空集。下面**默认非空**。

若 $n=2$，最终结果为两条平行向量之间的区域。

若 $n>2$，按照 $2,3,...,n,1$ 的顺序再跑一次规避这种情况。

##### 

### 总结：本题做法

排序。极角相同的只保留最左侧向量。

先插入第一条向量（前两条也行），极角顺序依次考虑其它向量。

先删尾，后删头。

判断是否插入队列（封闭凸包，或相同极角）

如果只剩两条边且 $a_i-a_1\textcolor{red}\ge180^\circ$，空集。

# 正确性证明

## 时间复杂度

显然 $O(k\log_2k)$，$k$ 为向量个数，本题 $k=O(nm)$。

## 一般半平面交

定义绿色向量为左无限向量，蓝色向量为右无限向量。

- 必须插入队尾。

保证严格极角顺序。

- 先删头，后删尾。

区域 $2$ 中如果全删了就是空集；否则顺序随便。

区域 $1$ 可能全删了，所以先删尾。

### 一，若新图是封闭凸包

- 删除队头队尾。

![](https://cdn.luogu.com.cn/upload/image_hosting/4a7gnqs0.png?x-oss-process=image/resize,m_lfit,h_170,w_225)

存在 $\overrightarrow{i}$ 的平行线切于 $\overrightarrow{1}$ 和 $\overrightarrow{i-1}$ 的交点（$\overrightarrow{i}$ 在灰色角范围内）。

### 二，若新图不是封闭凸包

- 等价于区域 $1$（含边界）。

不封闭凸包和 $a_i-a_1\le180^\circ$ 等价。

- $\overrightarrow{i}$ 是右无限向量。

根据图像证明。因为不存在相同极角，一定和原图有交点。

![](https://cdn.luogu.com.cn/upload/image_hosting/zv5l7fb9.png?x-oss-process=image/resize,m_lfit,h_170,w_225)

- 规避法正确

考虑视 $\overrightarrow{i}$ 极角为 $0$，所有的极角 $\le180^\circ$，那么全部落在区域 $1$。

## 本题半平面交

- 本题的性质为所有向量排序后，任意相邻向量的极角差 $<180^\circ$，且最大极角减最小极角 $>180^\circ$。

对于一个多边形，原条件等价于外角 $<180^\circ$。

对于多个多边形，显然相邻极角差只会更小。

- 前两个向量极角差 $<180^\circ$。

上一个结论推论。

- 区域 $3$ 或 $2,3$ 边界处不用考虑。

反证：考虑第一个落在该区域的向量 。

右无限向量为 $\overrightarrow{i-1}$。

$\overrightarrow{i-1},\overrightarrow{i}$的极角差 $\ge180^\circ$，矛盾。

## 其他结论

- 不考虑题目本身，若只满足上述本题性质，也能推出最终结果为空集或封闭凸包。

反证：根据上一个结论，左无限向量为 $\overrightarrow{1}$，右无限向量为 $\overrightarrow{n}$，最大极角减最小极角 $\le180^\circ$，矛盾。

- 若最终结果为封闭凸包，则具有本题性质。

反证：若不满足，存在一条向量使得若视该向量极角为 $0$ 时最大极角 $\le180^\circ$，规避法，剩下的全在区域 $1$，不封闭凸包，矛盾。

# 代码实现
写的是**本题**情况。
:::success[本题情况]
```cpp
#include<bits/stdc++.h>
#define C const
using namespace std;
typedef long long ll;
typedef long double ld;
const ll M=55,N=510;
struct D{
    ld x,y;
    ld f()C{return atan2(y,x);};
    D operator+(D o){return{x+o.x,y+o.y};}
    D operator-(D o)C{return{x-o.x,y-o.y};}
    D operator*(ld o){return{x*o,y*o};}//数乘 
    ld operator^(D o){return x*o.y-y*o.x;}//叉乘 
}b[M]; ll k,m,c,n;
struct E{
    D s,t;//起点 s 终点 t 
    D f()C{return t-s;}
    ld operator*(D o)C{return f()^o-s;}//点和直线位置关系 
    bool operator<(C E &o)C
	{return f().f()<o.f().f();}
    D operator+(E o){//交点 
    	ld a=o.f()^s-o.s,b=t-o.s^o.f();
    	D T=s*b+t*a;
    	return (s*b+t*a)*(1/(a+b));
	}
}a[N],q[N];
ld hp(){
	sort(q+1,q+c+1);
	for(ll i=1;i<=c;i++){//相同极角取最左侧 
		if(!n||a[n].f().f()<q[i].f().f())
		a[++n]=q[i];
		else if(q[i]*a[n].s<0) a[n]=q[i];
	}
	ll l=1,r=0; ld s=0;
	for(ll i=1;i<=n;i++){
		if((q[l].f()^q[r].f())<0&&a[i]*(q[l]+q[r])>=0)
		continue;//不入队，不能取等 
		while(l<r&&a[i]*(q[r-1]+q[r])<=0) r--;
		while(l<r&&a[i]*(q[l]+q[l+1])<=0) l++;
		q[++r]=a[i];
		if(r-l==1&&(q[l].f()^q[r].f())<=0) return 0;//空集，必须取等 
	}
	q[r+1]=q[l],q[l-1]=q[r];
	for(ll i=l;i<=r;i++) s+=q[i-1]+q[i]^q[i]+q[i+1];//面积 
	return s/2;
}
int main(){
	scanf("%lld",&k);
	while(k--){
		scanf("%lld",&m);
		for(ll i=0;i<m;i++)
		scanf("%Lf%Lf",&b[i].x,&b[i].y);
		for(ll i=0;i<m;i++)
		q[++c]={b[i],b[(i+1)%m]};
	}
	printf("%.3Lf",hp());
    return 0;
}
:::
:::success[一般情况]
因为求面积没有意义，参照[这个题](/problem/U675924)写的。
```cpp
#include<bits/stdc++.h>
#define lr (q[l].f()^q[r].f())
#define C const
using namespace std;
typedef long long ll;
typedef long double ld;
const ll N=1e6+10; ld I=1e-10;
struct D{
    ld x,y;
    ld f()C{return atan2(y+I,x);}
    ld g(){return x*x+y*y;}
    D operator+(D o){return{x+o.x,y+o.y};}
    D operator-(D o)C{return{x-o.x,y-o.y};}
    D operator*(ld o){return{x*o,y*o};}
    ld operator^(D o){return x*o.y-y*o.x;}
}; ll c,n;
struct E{
    D s,t;
    D f()C{return t-s;}
    ld operator*(D o)C{return f()^o-s;}
    bool operator<(C E &o)C
	{return f().f()<o.f().f();}
    D operator+(E o){
    	ld a=o.f()^s-o.s,b=t-o.s^o.f();
    	D T=s*b+t*a;
    	return (s*b+t*a)*(1/(a+b));
	}
}a[N],b[N],q[N];
ld hp(bool f){
	ll l=1,r=1; ld s=0; q[1]=a[1];
	for(ll i=2;i<=n;i++){
	    if((q[r].f()^a[i].f())<I){
            if(f) return a[1]*a[2].s>I?-2:-1;
            memcpy(b,a,sizeof(a)),c=0;
            for(ll j=i;j<=n;j++) a[++c]=b[j];
            for(ll j=1;j<i;j++) a[++c]=b[j];
            return hp(1);
	    }
		if(lr<-I&&a[i]*(q[l]+q[r])>-I)
		continue;
		while(l<r&&a[i]*(q[r-1]+q[r])<I) r--;
		while(l<r&&a[i]*(q[l]+q[l+1])<I) l++;
		q[++r]=a[i];
		if(r-l<2&&lr<I) return -1;
	}
	q[r+1]=q[l],q[l-1]=q[r];
	if(lr>-I) l++,r--;
	for(ll i=l;i<=r;i++)
    s+=((q[i-1]+q[i])-(q[i]+q[i+1])).g();
	return s;
}
int main(){
	scanf("%lld",&c);
	for(ll i=1;i<=c;i++) scanf("%Lf%Lf%Lf%Lf",
    &q[i].s.x,&q[i].s.y,&q[i].t.x,&q[i].t.y);
    sort(q+1,q+c+1);
	for(ll i=1;i<=c;i++){
		if(!n||q[i].f().f()-a[n].f().f()>I)
		a[++n]=q[i];
		else if(q[i]*a[n].s<-I) a[n]=q[i];
	}
	printf("%.0Lf",hp(0));
    return 0;
}

:::
