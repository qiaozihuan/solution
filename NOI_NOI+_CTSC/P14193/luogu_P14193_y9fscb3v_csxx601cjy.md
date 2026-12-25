这题思路还是比较简单的，就是实现较麻烦。

题目给出一个内向基环树森林，对于每个基环树，我们分别处理。

给基环树上每个点一个位置编号，长为 $L$ 的环上随便取一个点作为环的起点，位置为 $0$，接下来环上的点依次为 $1,2,\dots,L-1$。

对于每种蘑菇类型 $x$，维护 $f_x$ 表示这种蘑菇第 $k$ 次出现的位置。没有第 $k$ 次出现时，$f_x=+\infty$。把每个蘑菇的 $(f_x,x)$ 插进 `set` 中，每次可以 $\mathcal{O}(\log n)$ 取得答案。

在反图上倒序处理，假设已经有了从一个点出发开始走的行走路线 $u,u+1,u+2\dots$，需要在前面插入一个新的点 $v$。我们把 $v$ 的位置编号为 $u-1$。这样每次只需改动一个蘑菇的 $f_x$，计算 $f_x$ 是 $\mathcal{O}(1)$ 的，把 $f_x$ 插进 `set` 中是 $\mathcal{O}(\log n)$ 的。

如何计算 $f_x$ 呢？ 维护两个数组：
 - `pos[x]`：类型 $x$ 在环中出现的位置，递增排列。
 - `pre[x]`：额外插入的类型 $x$ 的位置，按插入顺序存储。

 因为每次都向最前面插入，所以 `pre[x]` 中的位置是递减的。

设 $m,q$ 分别表示 `pos[x]` 和 `pre[x]` 这两个数组的长度。

- 情况一：$m\ge k$。  
  第 $k$ 次出现就在额外插入的前缀中。  
  实际访问前缀的顺序与插入顺序相反，因此：
 
$$
f_x=\operatorname{pre}[x][m-k].
$$

- 情况二：$m<k$  
  还需要在无限重复的环中找到第 $r=k-m$ 次出现。  
  如果 $q=0$，那么 $f_x=+\infty$。  
  否则：

$$
f_x=\left\lfloor\frac{r-1}{q}\right\rfloor L+\operatorname{pos}[x][(r-1)\bmod q].
$$


具体细节见代码。

```cpp
#include<bits/stdc++.h>
using namespace std;
using ll=long long;
const int N=2e5+5;
const ll inf=1e18+5;
int T,a[N],to[N],n,k;
int vis[N],num[N],ans[N],len;
vector<int>g[N],pos[N],pre[N];
set<pair<ll,int>>f;
ll val[N];
void dfs1(int u){ //预处理num
	vis[u]=1;
	int v=to[u];
	if(vis[v]==0)dfs1(v);
	else if(vis[v]==1){
		int x=v,cnt=0;
		do{
			num[x]=cnt++;
			x=to[x];
		}while(x!=v);
	}
	vis[u]=2;
}
ll calc(int x){ //计算f_x
	int m=pre[x].size();
	int q=pos[x].size();
	if(m>=k)return pre[x][m-k];
	if(q==0)return inf;
	return 1ll*((k-m-1)/q)*len+pos[x][(k-m-1)%q];
}
void update(int x){ //更新答案
	f.erase({val[x],x});
	val[x]=calc(x);
	if(val[x]!=inf)f.insert({val[x],x});
}
void dfs2(int u,int fa,int d){
	update(a[u]);
	ans[u]=f.begin()->second; //记录答案
	for(int v:g[u]){
		if(v==fa||num[v]!=-1)continue;
		pre[a[v]].push_back(d-1); //插入一个子节点
		dfs2(v,u,d-1);
		pre[a[v]].pop_back(); //撤销插入
		update(a[v]);
	}
}
void solve(){
	cin>>n>>k;
	for(int i=1;i<=n;i++){
		g[i].clear(),pos[i].clear(),pre[i].clear();
		vis[i]=ans[i]=0;
		num[i]=-1;
	}
	for(int i=1;i<=n;i++)cin>>a[i];
	for(int i=1;i<=n;i++)cin>>to[i],g[to[i]].push_back(i);
	for(int i=1;i<=n;i++)
		if(!vis[i])dfs1(i);
	for(int i=1;i<=n;i++){
		if(num[i]==0){ //一棵基环树的环的起点
			f.clear();
			vector<int>cycle; //环上的点
			int x=i;
			do cycle.push_back(x),x=to[x];
			while(x!=i);
			len=cycle.size();
			for(int j:cycle){
				pos[a[j]].push_back(num[j]);
				update(a[j]);
			}
			reverse(cycle.begin(),cycle.end()); //倒序处理
			dfs2(i,0,0);
			for(int j:cycle){ //每个环上的点都是一个树根
				if(i==j)continue;
				pre[a[j]].push_back(num[j]-len);
				dfs2(j,0,num[j]-len);
			}
			for(int j:cycle){
				pos[a[j]].clear();
				pre[a[j]].clear();
			}
		}
	}
	ll res=0;
	for(int i=1;i<=n;i++)
		res+=1ll*i*ans[i];
	cout<<res<<'\n';
}
int main(){
	cin.tie(0)->sync_with_stdio(0);
	cin>>T;
	while(T--)solve();
	return 0;
}
```
