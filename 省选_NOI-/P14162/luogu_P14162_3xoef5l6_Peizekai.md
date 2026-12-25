:::epigraph[——DDX]
我感觉南京ICPC真有点东西
:::
经典模型，一个元素有两种选择，就把元素看作边，选择看作点，并给边定向，所指方向代表该点选择，使得满足题目要求。

首先，分类讨论 $a_i<a_j$ 和 $a_i>a_j$ 可以得到 $i$ 和 $j$ 能匹配的条件为
$$i-a_i=j-a_j \text{或} i+a_i=j+a_j$$

于是就可以转化为上述模型，每个元素 $i$ 有两种选择 $u=i-a_i$ 和 $v=i+a_i$，把 $i$ 看作边，连接 $u$ 和 $v$，并给边定向，不难看出，题目要求为每个点的入度均为偶数。

###### 考虑构造这个方案。

首先，如果这是一颗树，那么我们可以轻松求出方案，具体操作为：
- 先给每条边随便定向（这里为了方便统计答案，我们就统一定向为 $v$ 指向 $u$（也就是选择 $i-a_i$））
- 以随便一个点作为根节点进行 $\operatorname{dfs}$，搜完子节点后，如果子节点的入度数量为奇数，那么将父节点指向子节点的这条边方向逆转，此时子节点和父节点的入度奇偶性同时发生改变。
- 判断根节点的入度奇偶，如果是奇数则没有方案。
- 否则可以用个桶维护上一个选择该店的元素编号，如果有上一个那么输出上一个与这一个配对并清空这个桶，否则将它放入桶里。

但是现在它是一张图，那怎么做呢？

我们可以发现，因为我们在操作中保证了除根节点外每个点入度都为偶数，所以根节点的入度的奇偶性只跟边数的奇偶性有关，所以如果一条边的两端早已连通，那么这条边选哪个方向对答案的存在性是没有影响的。\
这也证明了全连通块边数为偶是答案存在的充要条件

所以做法就是：
每个元素 $i$ 默认选择 $i-a_i$，如果 $i-a_i$ 与 $i+a_i$ 没有连通，那么在它们之间连边。然后再想上面说的跑一边就行了

详见代码
:::info[Code]
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=2e5+10;
int n,d[N],a[N],*b,l1,l2,fa[N],f[N],ans[N],vis[N],pre[N];
struct Node{
	int v,id;
};
vector<Node>g[N];
int find(int x){return fa[x]=(fa[x]==x?x:find(fa[x]));}
bool dfs(int u){
	vis[u]=1;
	for(Node v:g[u])if(!vis[v.v])
		if(dfs(v.v))
			f[v.v]^=1,f[u]^=1,ans[v.id]=1;
	return f[u];
}
void solve(){
	cin>>n;
	b=a+n;
	for(int i=1;i<=n;i++)
		cin>>d[i],a[i]=d[i]-i,b[i]=i+d[i];
	sort(a+1,a+1+n),sort(b+1,b+1+n);
	l1=unique(a+1,a+1+n)-a-1,l2=unique(b+1,b+1+n)-b-1;
	for(int i=1;i<=l2+n;i++) vector<Node>().swap(g[i]),fa[i]=i,ans[i]=vis[i]=pre[i]=f[i]=0;
	for(int i=1;i<=n;i++){
		int u=lower_bound(a+1,a+1+l1,d[i]-i)-a,v=lower_bound(b+1,b+1+l2,i+d[i])-a;
		f[u]^=1;
		if(find(u)==find(v))
			continue;
		fa[fa[u]]=fa[v];
		g[u].push_back({v,i}),
		g[v].push_back({u,i});
	}
	for(int i=1;i<=l1;i++)
		if(!vis[i])
			if(dfs(i))
				return puts("No"),void();
	puts("Yes");
	for(int i=1;i<=n;i++){
		int v;
		if(ans[i]==0)
			v=lower_bound(a+1,a+1+l1,d[i]-i)-a;
		else
			v=lower_bound(b+1,b+1+l2,i+d[i])-a;
		if(pre[v])
			cout<<pre[v]<<' '<<i<<'\n',pre[v]=0;
		else
			pre[v]=i;
	}
}
int main(){
	int T;
	cin>>T;
	while(T--) solve();
	return 0;
}
```
:::
