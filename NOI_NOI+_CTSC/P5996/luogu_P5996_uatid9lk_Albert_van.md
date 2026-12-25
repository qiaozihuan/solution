这个最大权闭合子图的模型可以参照[原题](https://www.luogu.com.cn/problem/P2762)，推销[这篇](https://www.luogu.com.cn/article/uk0mkh37) [博客](https://www.cnblogs.com/vanspace/p/network_flow.html)。本题认为警卫 $j$ 即仪器，手办 $i$ 即实验，连边 $S\xrightarrow{v_i}i,i\xrightarrow{\infty}j,j\xrightarrow{v_j}T$，求最小割后令所有手办价值和与其作差。

首先要解决的问题是 $i\to j$ 的边有 $\mathcal O(n^2)$ 条，考虑对连边条件简化。要求：

$$|x_i-x_j|\le \frac wh(y_j-y_i)$$

拆成两个不等式：

$$\begin{cases}(x_i-x_j)h\le(y_j-y_i)w\\(x_j-x_i)h\le(y_j-y_i)w\end{cases}$$

将 $i$ 与 $j$ 相关项移到同一侧：

$$\begin{cases}x_ih+y_iw\le x_jh+y_jw\\x_jh-y_jw\le x_ih-y_iw\end{cases}$$

于是令 $X_i=x_ih+y_iw,Y_i=x_ih-y_iw$ 则条件转化为

$$\begin{cases}X_i\le X_j\\Y_i\ge Y_j\end{cases}$$

两维偏序就不好模拟最小割了。考虑最小割 $=$ 最大流模拟网络流，从大到小扫 $X$，数据结构维护 $Y$。

具体地，引一 `std::multiset` 维护 $X_j$ 大于当前 $X$ 值的所有警卫，内部按照 $Y$ 从大到小排序。对于一个 $X$，先插入警卫，再考虑每个手办。`lower_bound` 找出与这个手办有连边的警卫中，$Y$ 值最大的一个，以他为起点，按 $Y$ 从大到小枚举警卫，扣除对应的流量，若满流则将其从 `multiset` 中删除。

因为要求 $Y_j\le Y_i$，所以优先流 $Y$ 最大的警卫不劣。每个警卫每次被枚举到时，要么满流被删除，要么因为手办剩余流量不足而被保留。两种情况分别总计发生 $\mathcal O(m),\mathcal O(n)$ 次，因此总复杂度 $\mathcal O((n+m)\log m)$。

根据这个贪心的最优性，无需考虑退流。注意值域达到 $2\times 10^{18}$。

```cpp
#include <cstdio>
#include <algorithm>
#include <set>
#define ll long long

using namespace std;

const int N=414514;

enum typ{obj,plc};
struct xzr{ll x,y;int w;typ t;}a[N];

struct pol{ll y;mutable int r;bool operator<(const pol &t)const{return y>t.y;}};
multiset<pol> s;

int main()
{
	int n,m,x,y,v;ll w,h,ans=0;scanf("%d%d%lld%lld",&n,&m,&w,&h);
	for(int i=1;i<=n;++i) scanf("%d%d%d",&x,&y,&v),ans+=v,a[i]=(xzr){x*h+y*w,x*h-y*w,v,obj};
	for(int i=1;i<=m;++i) scanf("%d%d%d",&x,&y,&v),a[i+n]=(xzr){x*h+y*w,x*h-y*w,v,plc};
	n+=m;sort(a+1,a+n+1,[](xzr u,xzr t){return u.x==t.x?u.t>t.t:u.x>t.x;});
	for(int i=1;i<=n;++i) switch(a[i].t){
		case obj:{
			auto p=s.lower_bound((pol){a[i].y,0});
			for(int r=a[i].w,d;r&&p!=s.end();){
				d=min(r,p->r);r-=d;p->r-=d;ans-=d;++p;
				if(!prev(p)->r) s.erase(prev(p));
			}break;
		}
		case plc:s.insert((pol){a[i].y,a[i].w});break;
	}
	printf("%lld",ans);
}
