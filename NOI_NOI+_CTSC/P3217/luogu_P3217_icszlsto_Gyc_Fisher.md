# P3217 [HNOI2011] 数矩形 题解

题目传送门：[P3217 数矩形](https://www.luogu.com.cn/problem/P3217)

读完题就要意识到一个事情：

![](https://cdn.luogu.com.cn/upload/image_hosting/5tjnxn8n.png?x-oss-process=image/resize,m_lfit,h_170,w_225)

在坐标轴上，上图的两个矩形均是合法的（不然样例都过不了）。

再看数据范围：

1、$N≤500$

2、$N≤1500$

两个数据范围分别对应了 $O(n^3)$ 和 $O(n^2)$ 的解法。$O(n^3)$ 的算法这里我就不多赘述（~~因为我打挂了~~），这里主要讲解 $O(n^2)$ 的解法

首先，回顾一下初中的数学知识：[矩形的性质以及判定](https://zhuanlan.zhihu.com/p/33201561)

从中我们发现一些比较好想的判定方法：

1、确定三个角是直角

2、首先让两条边中点重合（构成平行四边行），再让这两条边长度相等，此时两条边的所有端点连线就是一个矩形。

先来看判定 $1$：很明显要求斜率，不仅难求（如果你是 dalao 当我没说），还有精度上的损失，不是很优。

再来看判定 $2$：只需要求两点间的距离，外加求个中点，比较好求，而且只要全程不开根号，不除 $2$，就不会存在精度上的损失，具体说明一下：

这是两点距离公式：
$$
dis=\sqrt{(x_1-x_2)^2+(y_1-y_2)^2}
$$
我们将两边同时平方就有：
$$
dis^2=(x_1-x_2)^2+(y_1-y_2)^2
$$
此时整个式子不存在开根号的操作，所以不存在精度上的损失。但在最后求矩形的面积时，

再来看一下求线段中点，我们发现所有求中点的过程中，都会有除 $2$ 的操作，然后会去判断两个坐标是否相等，如果不去除 $2$ 其实也就是相当于在等式两边同时乘上 $2$，并不影响最后比较的结果。不涉及到除法，也就没有了精度上的损失。

综上，我们选择了第二种判定方法。

接下来，我们可以枚举每两个点，求出他们的距离，和他们之间的中点坐标，这里是个 $O(n^2)$ 的枚举。

那这个时候，就可以开始枚举两条边，然后进行匹配，看是否存在两条边长度相同，中点重合（一定是存在的，因为题目保证了有解）。

好，直接码出来，然后直接 TLE。

怎么回事呢？

我们发现最坏有 $1 \times 10^6$ 数量级的边，然后直接两两枚举，如果神姬按桶打了肾上腺素兴许可以过，但一般情况是过不了的。

OK 啊，考虑一手小小的优化。

发现主要的复杂度来自两两枚举的过程，由于边的分布是混乱的，导致两条长度相同的边之间隔得很远，所以复杂度上来了，那么我们考虑将边长度相同尽可能放在一起，这样可以减少两条长度相同的边之间的在数组中的最远距离，从而有效降低复杂度。

也就是说，我们可以把下图的情况：



![](https://cdn.luogu.com.cn/upload/image_hosting/xx4sideo.png?x-oss-process=image/resize,m_lfit,h_170,w_225)

转化为：

![](https://cdn.luogu.com.cn/upload/image_hosting/vj5faxbz.png?x-oss-process=image/resize,m_lfit,h_170,w_225)

这样，在枚举 $5$ 的时候，只要枚举 $1$ 个数，而不这么操作的话就需要枚举 $n-2$ 个数。

怎么实现？排序呗。

排完之后，就可以和原来一样跑。

**但是注意**，并不是对角线越长的构成的矩形面积一定最大（~~你猜猜我最开始怎么写的~~），很容易就举出反例。

精度上就只有最后需要求矩形面积时开根，其他情况都没有必要，这在上文也稍微讲了一下。

附上代码：

```cpp
#include <bits/stdc++.h>
#define MAXN 3005
#define int long long
using namespace std;
int n;
int city[MAXN][2],ans;
struct Node{
	long double len;
	int ax,bx,ay,by;
	long double x,y;
}li[MAXN*MAXN];
int team[MAXN*MAXN];
int tot;
bool operator <(Node a,Node b){
	if(a.len==b.len){
		if(a.x==b.x) return a.y<b.y;
		return a.x<b.x;
	}
	return a.len>b.len;
}
signed main(){
	scanf("%lld",&n);
	for(int i=1;i<=n;i++){
		scanf("%lld%lld",&city[i][0],&city[i][1]);
	}
	for(int i=1;i<=n;i++){
		for(int j=i+1;j<=n;j++){
			long double x=((city[i][0]-city[j][0])*(city[i][0]-city[j][0])+(city[i][1]-city[j][1])*(city[i][1]-city[j][1]));
			long double xx=(city[i][0]+city[j][0]);
			long double yy=(city[i][1]+city[j][1]);
			Node a;
			a.ax=city[i][0];
			a.ay=city[i][1];
			a.bx=city[j][0];
			a.by=city[j][1];
			a.x=xx;
			a.y=yy;
			a.len=x;
			li[++tot]=a;
		}
	}
	sort(li+1,li+1+tot);
	int cnt=0;
	int i=1;
	while(i<=tot){
		while(li[i].len==li[i+1].len&&li[i].x==li[i+1].x&&li[i].y==li[i+1].y){
			team[++cnt]=i;
			i++;
		}
		team[++cnt]=i;
		for(int j=1;j<=cnt;j++){
			for(int h=j+1;h<=cnt;h++){
				int xa=li[team[j]].ax;
				int xb=li[team[j]].bx;
				int ya=li[team[j]].ay;
				int yb=li[team[j]].by;
				int xm=li[team[h]].ax;
				int ym=li[team[h]].ay;
				long double x=((xm-xa)*(xm-xa)+(ym-ya)*(ym-ya));
				long double y=((xm-xb)*(xm-xb)+(ym-yb)*(ym-yb));
				int s=sqrt(x*y)+0.5;//四舍五入
				ans=max(ans,s);
			}
		}
		cnt=0;
		i++;
	}
	printf("%lld",ans);
	return 0;
}
```

代码写的比较丑，见谅。
