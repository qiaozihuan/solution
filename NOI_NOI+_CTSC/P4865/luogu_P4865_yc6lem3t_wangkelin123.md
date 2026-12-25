这题目也真是搞不懂，~~这么多加粗~~。
### 题目大意
一个有边权无向图，每次询问输入 $tim,K$，每次删掉编号为 $K$ 的边和边权小于等于 $tim$ 的边，问剩下的边有多少种遍历方式（可以只遍历一个点，也可以通过现有的边跳转 $1$ 次，$2$ 次……）？
### 解法
这是一道很老的题，用那时候的编译器 $O(T\times N)$ 肯定是超时了的。现在这种复杂度虽然能过（吧！），但我们不必铤而走险，还是想最优解吧！

数据范围的倒数第二行，“数据保证不同的 $K_i$ 最多只有 $10^3$ 个”格外显眼。很明显，我们可以采用**离线处理**：把相同 $K$ 的所有询问放在一起处理。

对于相同的 $K$，也就是说都删了编号为 $K$ 的边，这时我们就要对其他删的边进行处理。很明显，可以采用删边（顺向）的方式，也可以采用加边（顺向）的方式将不同的 $tim$ 联系起来，从而大大减少时间复杂度。

首先写两个结构体（边和询问，这道题不需要建边），边按权值排序。再把 $K$ 数组单独拎出来排序、去重（可用函数 unique），接下来就可以扫一遍 $K_i$ 了。

对于每一个 $K_i$，先把所有含 $K_i$ 的询问找出来，$tim$ 排个序。我采用了建边的方法，所以排序是按照从小到大的顺序。

接着就是逐渐建边。因为要缩短时间复杂度，所以要运用一种类似[双指针](https://blog.csdn.net/2301_80045122/article/details/145405483)的方法：大循环遍历询问数组，**外面**定义了一个 $j$ 用来遍历边数组。大循环内套个 while 循环，但时间复杂度还是线性的。

最后就是如何求答案的问题了。首先，答案变量 $ans$ 肯定是要放在大循环外的。其次，要知道遍历方式的数量，当然是只要知道**每个连通块所含的节点数**即可。

你想到了什么？对，**并查集**。不过还得加一个 $sz$ 数组来统计长度。$ans$ 又如何更新？
![](https://cdn.luogu.com.cn/upload/image_hosting/6vh23etf.png)
相当于建边后**左边那个并查集中的每个节点都可以通过中间的节点和边连接到右边并查集的每个节点上**，所以是 $sz_{rx}\times sz_{ry}$，又因为此为**无向图**，每条边都有两个方向，相当于左边可以到右边，右边也可以到左边，所以上式需要 $\times 2$。

注意：$sz$ 的初始值为 $1$，且 $fa,sz$ 数组都要在 $K_i$ 循环内赋初值。

设不同 $K_i$ 的数量为 $X$，则：

**时间复杂度**：$O(XN\log N)$。
### 完整代码
```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const ll N=1e4+5;
ll n,T,k[N],fa[N],sz[N],t,Ans[N];
struct Node{
	int tim,k,id;
	bool operator<(const Node&_)const{
		return tim<_.tim;
	}
}q[N],qq[N]; 
struct E{
	int u,v,w,id;
	bool operator<(const E&_)const{
		return w<_.w;
	}
}e[N];
int find(int x){
	return x==fa[x]?x:fa[x]=find(fa[x]);
}
void slove(int k){
	int cnt=0;
	for(int i=1;i<=n;i++){
		fa[i]=i;
		sz[i]=1;
	}
	for(int i=1;i<=T;i++) if(q[i].k==k) qq[++cnt]=q[i];
	int j=1,ans=0;
	for(int i=1;i<=cnt;i++){
		while(j!=n&&e[j].w<qq[i].tim){
			if(e[j].id!=k){
				int rx=find(e[j].u),ry=find(e[j].v);
				fa[rx]=ry;
				ans+=2*sz[rx]*sz[ry];
				sz[ry]+=sz[rx];
			}
			j++;
		}
		Ans[qq[i].id]=ans;
	}
}
int main(){
	cin>>T>>n;
	for(int i=1;i<n;i++){
		cin>>e[i].u>>e[i].v>>e[i].w;
		e[i].id=i; 
	}
	sort(e+1,e+n);
	for(int i=1;i<=T;i++){
		cin>>q[i].tim>>q[i].k;
		k[i]=q[i].k;
		q[i].id=i;
	}
	sort(k+1,k+T+1);
	t=unique(k+1,k+T+1)-k;t--;
	sort(q+1,q+T+1);
	for(int i=1;i<=t;i++){
		slove(k[i]);
	}
	for(int i=1;i<=T;i++) cout<<Ans[i]<<'\n';
	return 0;
}
```
