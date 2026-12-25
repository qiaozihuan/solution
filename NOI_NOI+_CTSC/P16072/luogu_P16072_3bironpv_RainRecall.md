考虑每个 $c_i$ 如果对答案有贡献的概率应该是 $\prod\limits_{j=1}^{i-1} p_j$，但是要去掉全部成功的情况，于是答案是：

$$(\sum_{i=1}^nc_i)(\prod_{i=1}^n p_i)+ \sum_{i=1}^n(\prod_{j=1}^{i-1}p_j)\times c_i$$

前面一项是定值，考虑最小化后面一项。如果没有依赖限制，这是一个很经典的邻项交换问题。具体来说，简单推式子发现对于一个位置 $i$，如果 $c_i+p_{i}c_{i+1}>c_{i+1}+p_{i+1}c_i$（也就是比较 $\frac{c}{1-p}$ 的大小），那么可以交换 $i$ 和 $i+1$ 的顺序，使得总期望更小。又因为这个满足传递性，所以可以直接排序解决。

现在增加了限制，注意此时直接从根开始贪心走最优的儿子是错的，具体来说如果上面的限制满足任意 $i<j$ 都可以交换使得答案更优是可以这样做（可能），但其只满足相邻两项，很容易构造 hack。不过我们有另一个观察，就是当前最优的点一定会在其父亲被选之后立即被选（容易调整法证明），那么它们可以直接**合并成一个点**，权值也容易合并：新的 $p$ 是二者相乘，新的 $c$ 是 $c_{fa}+p_{fa}c_u$。

用并查集维护合并过程，用 set 维护当前的最优位置，可以做到 $O(n\log n)$。

**注意**：set 重载运算符，如果同时不满足 $a<b$ 和 $b<a$，那么 $a,b$ 会被视为相同元素，所以如果值相等应该加入编号（在模拟赛中挂成了 $0$ 分）。但是判断值相等又需要取一个恰当的 eps（代码里是 $10^{-6}$），所以更好的写法应该是写成 `pair<double,int>`，代码没有这样实现。

:::success[代码]

```c++
#include<bits/stdc++.h>
#define N 100005
using namespace std;
int n;
struct node{
	double p,c;int id;
}a[N];
bool operator<(node a,node b){
	double A=a.c+a.p*b.c;
	double B=b.c+b.p*a.c;
	if(abs(A-B)<=1e-6)return a.id<b.id;
	return A<B;
}
vector<int>e[N];
int df[N],f[N],nxt[N],lst[N];
set<node>s;
int f2[N];
int find(int x){
	if(f2[x]==x)return x;
	return f2[x]=find(f2[x]);
}
int vis[N];
int main(){
	cin>>n;
	for(int i=1;i<=n;++i){
		cin>>a[i].c>>a[i].p>>f[i];
		a[i].id=i;df[i]=i;
		lst[i]=i;f2[i]=i;
	}
	for(int i=1;i<=n;++i)s.insert(a[i]);
	while(s.size()){
		node c=*s.begin();s.erase(c);
		int i=c.id;
		//cout<<"qwq "<<i<<'\n';
		if(f[i]&&!vis[f[i]]){
			int fa=find(f[i]);
			nxt[lst[fa]]=i;
			f2[i]=fa;
			lst[fa]=lst[i];
			s.erase(a[fa]);
			//cout<<"he "<<i<<'\n';
			a[fa]={a[fa].p*a[i].p,a[fa].c+a[fa].p*a[i].c,fa};
			s.insert(a[fa]);
		}
		else{
			int x=i;
			while(x)cout<<x<<'\n',vis[x]=1,x=nxt[x];
		}
	}
	return 0;
}
/*
4
100 0.5 0
200 0.1 1
10 0.5 2
10 0.9 0
*/
```
