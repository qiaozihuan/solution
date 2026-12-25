题目描述很清楚了，我就不过多赘述了。

若炸弹一能引爆炸弹二，则建一条从炸弹一到炸弹二的有向边。

若一个范围的**任意**一颗炸弹引爆都会让整个范围产生连锁反应都爆炸，则可以用 `tarjan` 先缩点再建边。

考虑答案如何计算。

期望就是总情况的和除以总情况数量，一个经典的套路，讲期望拆开来算。

设 $ans$ 为答案，则关于答案的计算公式：

$$
ans=\frac{cnt}{n!}
$$

其中 $cnt$ 为炸弹的引爆总次数。

若每次手动引爆一次，则 $cnt$ 会加一。

考虑什么时候会手动引爆，设能引爆（包括间接引爆和自己）一个炸弹集合 $S$，他的集合元素有 $s_i$ 个，则每个炸弹被引爆的概率（$t_i$）有：

$$
t_i=\frac {1}{{s_i}!}
$$

次数（$k_i$）为：

$$
k_i=t_i \times n!
$$

则此时答案计算公式为：

$$
ans=\frac{n!\times \sum_{i=1}^n t_i}{n!}
$$

拆开就是：

$$
ans= \sum_{i=1}^n t_i
$$

如何计算 $s_i$ 呢？

可以对于每个缩完点的雷开一个 `bitset`，跑拓扑排序直接或起来。

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int N=4e3+10;
bitset<N> bit[N];
int n,dfn[N],low[N],cnt,len,id[N],vis[N],d[N];
double _;
stack<int> st;
struct node{
	int x,d;
}a[N];
vector<int> ve[N],ans[N],vee[N];
void tarjan(int u){
	low[u]=dfn[u]=++cnt,vis[u]=1;
	st.push(u);
	for(auto v:ve[u]){
		if(!dfn[v]){
			tarjan(v);
			low[u]=min(low[u],low[v]);
		}else if(vis[v]) low[u]=min(low[u],dfn[v]);
	}
	if(low[u]==dfn[u]){
		len++;
		while(!st.empty()){
			int v=st.top();
			vis[v]=0,id[v]=len;
			ans[len].push_back(v);
			st.pop();
			if(v==u) break;
		}
	}
}
void build(){
	for(int i=1;i<=len;i++){
		for(auto u:ans[i]) bit[i][u]=1;
	}
	for(int i=1;i<=n;i++){
		for(auto j:ve[i]){
			if(id[i]!=id[j]) vee[id[i]].push_back(id[j]);
		}
	}
	for(int i=1;i<=len;i++){
		sort(vee[i].begin(),vee[i].end());
		vee[i].erase(unique(vee[i].begin(),vee[i].end()),vee[i].end());
		for(auto j:vee[i]) d[j]++;
	}
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;i++) cin>>a[i].x>>a[i].d;
	for(int i=1;i<=n;i++){
		for(int j=1;j<=n;j++){
			if(i!=j&&abs(a[i].x-a[j].x)<=a[i].d) ve[i].push_back(j);
		}
	}
	for(int i=1;i<=n;i++){
		if(!dfn[i]) tarjan(i);
	}
	build();
	queue<int> q;
	for(int i=1;i<=len;i++){
		if(!d[i]) q.push(i);
	}
	while(!q.empty()){
		int h=q.front();
		q.pop();
		for(auto v:vee[h]){
			bit[v]|=bit[h];
			if(--d[v]==0) q.push(v);
		}
	}
	for(int i=1;i<=len;i++){
		double cnt=bit[i].count();
		if(cnt>0) _+=ans[i].size()*1.0/cnt;
	}
	cout<<fixed<<setprecision(4)<< _;
	return 0;
}
```
