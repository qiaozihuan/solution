~~闲话：死磕我那玄学方法然后推出了正解。~~

---
约定：

1. 因为注意到 $C$ 车站在图上就是个左括号，$D$ 就是个右括号，所以下面的图统一用括号表示两种车站（也挺形象的）；
2. 为方便，以 $dist(i,j)$ 代指 `getDistance(i,j)`。

---
注意力题。

首先啊可以发现，从 $0$ 点只能往右，最先到达的一定是一个 $D$ 点。此时就可以确定出“一对括号”，也就是 $0$ 和离 $0$ 最近的 $D$ 点（以下记为 $d$），然后将剩余的点分为三类：

1. 在 $0$ 左边的；
2. 在两点中间的；
3. 在 $d$ 右边的。

在两点中间的肯定是 $C$ 点，不然就会出现离 $0$ 更近的 $D$，就矛盾了。现在考虑如何分类。先画个图：

![](https://cdn.luogu.com.cn/upload/image_hosting/hnu8d39v.png)

（蓝色是第一种，绿色是第二种，橙色是第三种）

仔细观察这个图，发现左边的两类都是到了 $d$ 再拐个弯往左走的，所以就相当于先从 $0$ 走到 $d$，再从 $d$ 走到某个点；而在 $d$ 右边的点则没有这个性质。同时在左边的两类中，绿色的拐弯后走的距离不超过 $dist(0,d)$，蓝色的超过了。所以可以据此进行分类：

```
//i是当前点，d0[i]=dist(0,i)，d1[i]=dist(1,i)，len=dist(0,d)
//ll是左侧的点，rr是右侧的点
if(len+d1[i]==d0[i]){
	if(d1[i]<len) posi(i,first+len*2-d0[i],1);
  //first+len*2-d0[i]=first+len-(dist(0,i)-len)=location[d]-(dist(0,i)-len)，结合图容易理解
	else ll.push_back(i);
}
else rr.push_back(i);
```

---
分完类后，就要考虑一类和三类的点。因为它们是对称的（相当于把整个路轨旋转 $180$ 度），所以只考虑一侧即可。这里只考虑第三类，也就是右侧。

首先将所有点按照 $dist(0,x)$ 升序排序，然后依次扫过去，接下来主要的问题就在于如何判断某个点是 $C$ 还是 $D$。

依旧先画图（记当前点为 $x$，上一个经过的 $D$ 点为 $y$，黑色点在下面的过程中记为 $bl$，具体为什么下面说）：

![](https://cdn.luogu.com.cn/upload/image_hosting/jq4teo0c.png)

（上一行是 $C$ 点的情况，黑点为从 $0$ 到 $x$ 的转折点；下一行是 $D$ 点的情况，黑点为从 $y$ 到 $x$ 的转折点）

这样看好像看不出什么，于是我们可以把已知条件标注上去，看看能不能加加减减推出些式子来……于是再放一张图（为看着直观一点把标注省掉了，根据颜色来看吧）：

![](https://cdn.luogu.com.cn/upload/image_hosting/bf2g19y8.png)

（其中，红色线表示 $dist(0,x)$，橙色线表示 $dist(x,y)$，绿色线表示 $dist(0,y)$）

发现所有的距离计算都要用到黑点，考虑如何得出黑点的信息。

接下来就是发挥人类智慧的时候：注意到红色和橙色中总有重叠的部分，于是想怎么抵消掉；而上一行重复的是红色，下一行是橙色，所以也不能减去这两种颜色的长度；所以要想抵消只能减去绿色，就发现了这样一个式子：

$$\frac{\text{红}+\text{橙}-\text{绿}}{2}=\text{黑、黄括号间距离}$$

也就是

$$\frac{dist(0,x)+dist(x,y)-dist(0,y)}{2}=|location[x]-location[bl]|$$

这样就有了一个可以表示出黑点的式子。但是式子里还是有一个未知的 $location[x]$，考虑如何把它转化为可以用 $y$ 表示的式子。把这段长度在图上标出（新图就不放了），我们就可以发现：

$$\text{橙}-\text{黑、黄括号间距离}=\text{黑、绿括号间距离}$$
即

$$dist(x,y)-\frac{dist(0,x)+dist(x,y)-dist(0,y)}{2}=location[y]-location[bl]$$

于是得到了一个可以表示 $location[bl]$ 的式子。因为 $y$ 是 $D$ 类点，所以 $location[y]=first+dist(0,y)$，带回原来的式子，化简一下就可以得到

$$location[bl]=first+\frac{dist(0,x)+dist(0,y)-dist(x,y)}{2}$$

知道了黑点的位置，我们就可以判断一下这个位置上的点是 $C$ 还是 $D$，而由图可知黑点和 $x$ 的类型总是相反的，就可以得到当前点的类型，然后具体位置也就不难算出来了。

::::success[Code]
```
#include <bits/stdc++.h>
using namespace std;
const int N=5003;
int d0[N],d1[N],p[1000003];//到0的距离；到d的距离；这个位置上的点的类型
#define dist getDistance //简写一下
extern "C"{
	void findLocation(int n,int first,int location[],int stype[]);
	int getDistance(int i,int j);
}
void findLocation(int n,int first,int location[],int stype[]){
	auto posi=[&](int x,int l,int s)->void{ 
  //lambda 函数，主要是不想传参就写里面了
		location[x]=l,stype[x]=s,p[l]=s;
	};
	posi(0,first,1); //0是知道的
	if(n==1) return;
	for(int i=1;i<n;i++) d0[i]=dist(0,i);
	int d=1;
	for(int i=2;i<n;i++)if(d0[i]<d0[d])d=i; //找离0最近的点，就是d
	for(int i=0;i<n;i++)if(i^d)d1[i]=dist(d,i);
	int len=d0[d];
	posi(d,first+len,2);
	int pd=location[d];
	vector<int>ll,rr;
	for(int i=1;i<n;i++){ //此段注释见上
		if(i==d) continue;
		if(len+d1[i]==d0[i]){
			if(d1[i]<len) posi(i,first+len*2-d0[i],1);
			else ll.push_back(i);
		}
		else rr.push_back(i);
	}
	sort(ll.begin(),ll.end(),[&](int x,int y){ return d1[x]<d1[y]; });
	sort(rr.begin(),rr.end(),[&](int x,int y){ return d0[x]<d0[y]; });
  //lambda 排序
	int y=d;
	for(auto x:rr){
		int t=dist(x,y);
		if(p[first+(d0[x]+d0[y]-t)/2]==2) posi(x,first+d0[y]-t,1);
		else posi(x,first+d0[x],2),y=x; //记录这个D点
    //这里的两个式子可以自己推出来的，对着图看也挺直观
	}
  //处理左侧和右侧的部分出奇相似，大概就是+变成-，0变成d，C、D互换（令强迫症感到非常舒适……）
	y=0;
	for(auto x:ll){
		int t=dist(x,y);
		if(p[pd-(d1[x]+d1[y]-t)/2]==1) posi(x,pd-(d1[y]-t),2);
		else posi(x,pd-d1[x],1),y=x;
	}
}
```
::::

---
查询次数：

1. 预处理 $dist(0,i)$：$n-1$ 次；
2. 预处理 $dist(d,i)$：$n-1$ 次；
3. 处理两侧点：最多一共 $n-2$ 个点，每个点需查询一次 $dist(x,y)$，总共 $n-2$ 次。

总次数最多 $3n-4$ 次，可以通过。
