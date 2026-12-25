小水题，虽然我还是不会。

考虑对于一个点 $u$ 所在连通块能合并其它连通块的条件。

我们把平均数用 $\dfrac{X}{Y}$ 的形式表示，$X$ 代表总权值，$Y$ 代表点个数。设 $u$ 所在连通块表示为 $\dfrac{A}{B}$，待合并的连通块为 $\dfrac{C}{D}$，则要使得答案更优，需要满足 $\dfrac{A}{B}<\dfrac{A+C}{B+D}$，即 $\dfrac{A}{B}<\dfrac{C}{D}$。

这启示我们将每个连通块按平均数从大到小排序进行合并是最优的。因为向下进行合并明显比向上合并麻烦，所以我们考虑向上进行合并。

具体的，把每一个连通块都放进一个优先队列中，每次取出队首的连通块，设它的根为 $u$。然后将当前以 $u$ 为根的连通块与 $u$ 的父亲所在的连通块进行合并，变成一个新的连通块，连通块的合并用并查集维护连通块的根即可。

值得注意的是当两个连通块平均数相等时，总权值或点个数更大的连通块要排到前面（见 hack 数据）。

```cpp
#include<bits/stdc++.h>
using namespace std;
long long n,a[200010],fa[200010],f[200010];
long long vis[200010];
pair<long long,long long>ans[200010];
struct node{
	long long X,Y,id;
	bool operator<(const node &b)const{
		if(__int128(X*b.Y)!=__int128(b.X*Y))return __int128(X*b.Y)<__int128(b.X*Y);
		else return X<b.X;
	}
};
long long find(long long x){
	if(f[x]==x)return x;
	f[x]=find(f[x]);
	return f[x];
}
priority_queue<node>q;
int main(){
	scanf("%lld",&n);
	for(int i=2;i<=n;i++)scanf("%lld",&fa[i]);
	for(int i=1;i<=n;i++)scanf("%lld",&a[i]);
	for(int i=1;i<=n;i++){
		f[i]=i;
		q.push((node){a[i],1,i});
		ans[i]=make_pair(a[i],1);
	}
	while(!q.empty()){
		long long u=q.top().id,A=q.top().X,B=q.top().Y;
		q.pop();
		if(vis[u])continue;
		vis[u]=1;
//		cout<<u<<" "<<A<<" "<<B<<endl;
		if(u==1)continue;
		long long v=find(fa[u]),C=ans[v].first,D=ans[v].second;
		if(vis[v])continue;
		f[u]=v,ans[v]=make_pair(A+C,B+D),q.push((node){A+C,B+D,v});
	}
	for(int i=1;i<=n;i++)printf("%.10f\n",ans[i].first*1.0/ans[i].second);
	return 0;
}
```
