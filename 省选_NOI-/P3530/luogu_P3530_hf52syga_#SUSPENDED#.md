[题目传送门](https://www.luogu.com.cn/problem/P3530)

# 思路

根据题目可以看出是一道差分约束的题，然后可以确定点之间的关系，A 的成绩比 B 的成绩快一秒时，就要建双向边，U 到 V 的边权为 $\operatorname{min}(1,dis[u][v])$，其中 dis 表示某个点到达某个点的距离，求最小值的原因是可能有重边，V 到 U 的距离为 $\operatorname{min}(-1,dis[v][u])$，因为如果 U 的成绩比 V 快 $1$ 秒，所以 V 比 U 慢 $1$ 秒，即 V 比 U 快 $1$ 秒，又来看一下 C 的成绩不会比 D 慢的情况，这种情况只用建单向边，因为他们的关系是大于或等于，即可能相同，所以建双向边没有意义，然后注意要建反向边。

这样说可能不直观，让我们来先看一下样例的图。

![样例图](https://cdn.luogu.com.cn/upload/image_hosting/wjzfsfwp.png)

通过这张图片可以发现，最终的答案就是以 $1$ 为起点的最长路加上 $1$，因为最长路走的是边，而我们要确认的是点，所以要加一。

还要注意到可能会有多个强联通分量，所以我们还要先跑一次 $\operatorname{Tarjan}$, 将每个点是哪个强联通分量记住，在找到每个强联通分量的最长路加一，只是如果要找到所有强联通分量的最长路，就只能使用全源最短路的算法，注意到 $n$ 只有 $600$, 所以可以使用 $\operatorname{Floyd}$ 跑一次全源最短路，注意要是同一个强联通分量，最后输出每一个强联通分量的最长路加一即可。

# 实现

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 605;
const int M = 1e5 + 5;
const int INF = 1e9;
const int MOD = 1e9 + 7;
int n,m1,m2,dfn[N],low[N],t,dis[N][N],num[N],ans[N];
//n表示n个点，m1表示有m1个a比b快1秒的成绩，m2表示有m2个c不会比d慢的成绩
bool vis[N]; //vis[i]表示第i个是否在栈里
stack<int> st; //栈数组
void tarjan(int u){
	dfn[u] = low[u] = ++t; //DFS序
	st.push(u); //将u点放到栈里面
	vis[u] = 1; //标记为在栈里面
	for(int i=1;i<=n;i++){ //枚举每个点
		if(dis[u][i] <= 1){ //因为只有-1,0,1，所以是小于等于1的是可以到达的
			if(!dfn[i]){ //没有被搜索过
				tarjan(i); //继续往下搜索
				low[u] = min(low[u],low[i]); //用v点的low更新u点的low
			}else if(vis[i]){ //如果在栈里面
				low[u] = min(low[u],dfn[i]); //就用对方的dfn更新u的low
			}
		}
	}
	if(low[u] == dfn[u]){ //想通说明u点是某个强联通分量的老大
		int v = st.top(); //栈顶元素
		st.pop();
		while(u != v){ //直到这个强联通分量的所有点弹出
			num[v] = u; //将栈顶元素分配到u的强联通分量
			vis[v] = 0; //标记为不在栈里
			v = st.top(); //继续弹出
			st.pop();
		}
		num[v] = u;
		vis[v] = 0;
	}
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(nullptr);cout.tie(nullptr);
	//freopen(".in","r",stdin);
	//freopen(".out","w",stdout);
	cin >> n >> m1 >> m2;
	memset(dis,0x3f,sizeof(dis));
	for(int i=1;i<=m1;i++){
		int u,v;
		cin >> u >> v;
		dis[u][v] = min(1,dis[u][v]); //求最小值的原因是可能有重边
		dis[v][u] = min(-1,dis[v][u]);
	}
	for(int i=1;i<=m2;i++){
		int u,v;
		cin >> u >> v;
		dis[v][u] = min(0,dis[v][u]);
	}
	for(int i=1;i<=n;i++){
		dis[i][i] = 0; //自己到自己为0
		if(!dfn[i]){ //没有搜索过
			tarjan(i); //搜索
		}
	}
	for(int k=1;k<=n;k++){ //floyd
		for(int i=1;i<=n;i++){
			if(num[i] == num[k] && dis[i][k] != 0x3f3f3f3f){ //i和k是同一个强联通分量且能到达
				for(int j=1;j<=n;j++){
					if(num[i] == num[j]){ //i和j是同一个强联通分量
						dis[i][j] = min(dis[i][j],dis[i][k]+dis[k][j]); //更新最短路
					}
				}
			}
		}
	}
	bool flag = 1;
	for(int i=1;i<=n;i++){
		if(dis[i][i] < 0){ //有负环
			flag = 0;
			break;
		}
		for(int j=1;j<=n;j++){
			if(num[i] == num[j]){ //是同一个强联通分量
				ans[num[i]] = max(ans[num[i]],dis[i][j] + 1); //找到最长路+1
			}
		}
	}
	if(!flag) cout << "NIE"; //如果有负环输出NIE
	else{
		int tot = 0;
		for(int i=1;i<=n;i++){ //找到每个强联通分量的最长路
   			tot += ans[i];
		}
		cout << tot; //输出
	}
	return 0;
}
```
