## 亿内内数学知识

先来复习一下有关矩形的知识：

~~初中数学都会吧~~

> 1. 两条对角线相等；
> 
> 2. 两条对角线互相平分；
> 
> 3. 两组对边分别平行；
> 
> 4. 两组对边分别相等；
> 
> 5. 四个角都是直角；

考虑我们能通过一个直观的数据——长度反映的性质：

> 1. 两条对角线相等；
> 
> 2. 两条对角线互相平分（中点一致）；
> 
> 3. 两组对边分别相等；

提取出其中有共性的部分：

> 1. **两条对角线**相等；
> 
> 2. **两条对角线**互相平分（中点一致）；

我们突然发现对角线是很容易求的，而整道题最多有 $(n \times (n-1))\div 2\ (n\leq1500)$ 条边，事情似乎变得简单起来……

我们判断所有两两一组的边是否满足上述两个条件，若满足，则它们就是一个矩形的两根对角线，至于剩下的求矩形面积……

$$S=\mid(x1 \times y2+x2 \times y3+x3 \times y1-x2 \times y1-x3 \times y2-x1 \times y3)  \div 2\mid$$

这是一个求坐标轴内任意三角形的公式，然后就……你懂的

~~你以为这就结束了？~~

> "我们判断**所有**两两一组的边是否满足上述两个条件"

兄啊，这不 TLE 啊（恼）：最坏情况一共有 $(1500 \times (1500-1)) \div 2=1124250$ 条边，而你要两两枚举他们……

考虑一些怪异的优化：

 我们的复杂度很大部分来源于是否为矩形那一长串的判断，那么我们最好让这个判断少进行几次；
 
 
 考虑匹配过程：我们的边是零散的，所以对一条边需要枚举所有其他边；
 
 
 那么有没有什么办法让它们不零散呢……
 
 
 答曰：排序；
 
 
 让中点一样，长度一样的边放在一起，当有边失配时，其后所有的边都不可能匹配，直接跳出即可；
 
 
 ~~啊？你问菊花图怎么办？~~
 
 
 ~~你在网格图上画几个圆逝逝？有几个边与格点的重合部分……~~
 
 

至于精度问题，你为啥要去开方或者做除法呢？对于作比较来说，运算前和运算后不是一样的吗……

AC code：

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
typedef double db;
const int N=1501;
int n,cnt;
ll ans,tmp;
ll loc[N][2];
struct node{
	ll sum,xx,yy;
	ll xf,yf,xs,ys;
}lin[N*N];
inline bool cmp(node a,node b){
	if(a.sum<b.sum) return 1;
	if(a.sum==b.sum){
		if(a.xx<b.xx) return 1;
		else if(a.xx==b.xx&&a.yy<b.yy) return 1;
	}
	return 0;
}
int main(){
	scanf("%d",&n);
	for(int i=1;i<=n;++i) scanf("%lld%lld",&loc[i][0],&loc[i][1]);
	for(int i=1;i<n;++i){
		for(int j=i+1;j<=n;++j){
			lin[++cnt].sum=(loc[i][0]-loc[j][0])*(loc[i][0]-loc[j][0])+(loc[i][1]-loc[j][1])*(loc[i][1]-loc[j][1]);
			lin[cnt].xx=loc[i][0]+loc[j][0];
			lin[cnt].yy=loc[i][1]+loc[j][1];
			lin[cnt].xf=loc[i][0];lin[cnt].xs=loc[j][0];
			lin[cnt].yf=loc[i][1];lin[cnt].ys=loc[j][1];
		}
	}
	sort(lin+1,lin+cnt+1,cmp);
	for(int i=1;i<cnt;++i){
		for(int j=i+1;j<=cnt;++j){
			if(lin[i].sum==lin[j].sum&&lin[i].xx==lin[j].xx&&lin[i].yy==lin[j].yy){
					tmp=lin[i].xf*lin[i].ys+lin[i].xs*lin[j].yf+lin[j].xf*lin[i].yf-lin[i].xs*lin[i].yf-lin[j].xf*lin[i].ys-lin[i].xf*lin[j].yf;
					tmp=tmp>0?tmp:-tmp;
					ans=max(ans,tmp);
			}else break;
		}
	}
	printf("%lld",ans);
	return 0;
}
```
