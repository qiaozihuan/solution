膜拜 [@Monkey\_Dog](https://www.luogu.com.cn/user/772808) 大佬。

### 题意

求最小生成树，但是分了两种不同的边（以下称为旧边和新边）。

要求在总权值相同的情况下尽量使的旧边的数量更多，并且可以选择一条边，将其权值减少 $D$。

### 思路

看到最小生成树，Kruskal 算法是肯定少不了的（蒟蒻喜欢用这个，有 Prim 大佬吗）。

先考虑旧边优先的限制，只需要在 Kruskal 重载结构体运算符时加入旧边优先的判断即可（在相等边权下，旧边排在新边前）。

然后将生成出的最大边边权减少求出答案。

这是蒟蒻的第一种做法，显然是挂飞的。

接下来蒟蒻找到了如下的 Hack 数据：

```
4 4 3
1 2 1
1 3 3
1 4 2
3 4 2
```

![](https://cdn.luogu.com.cn/upload/image_hosting/07be5ymq.png)

正确选法应该是从 1 出发分别连向其他三个点，用修改器将连接 $1$ 和 $3$ 的边修改成 $0$，总和为 $3$，旧边数为 $3$。

而上述做法，会放弃连接 $1$、$3$ 的边，转而选择连接 $3$、$4$ 的另一条边。虽然在不用修改器的情况下总和更小，但修改后总和相同，因为选了这条新边而劣于正确方案。

从这里就可以看出，修改器的选择至关重要，以致可以为了其改变最小生成树的构成。

所以我们不妨改变一下思路。

首先，原本被最小生成树选中（边权小），且是旧边的边一定是必选的，没有优化空间。

那么要优化的对象就一定在边权小的新边和边权大的旧边之中。

显然，在优化力度大于等于旧边边权时，两者的权值都是 $0$，旧边就更优。

最后先跑一遍 Kruskal 统计答案，记录下被选中的旧边和最后一条新边，最后枚举没选的旧边，只要其边权小于优化力度，把答案减减即可。

### 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long 
const int N=200005;
struct edge{
	int u,v,w,id;
}E[N];
int n,m,d,last,chosen,pre[N];
bool used[N];//标记被选中的旧边
int find(int x){
	if(pre[x]==x)return x;
	return pre[x]=find(pre[x]);
}
bool cmp(edge x,edge y){
    if(x.w==y.w)return x.id<y.id;
    return x.w<y.w;
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n>>m>>d;
	for(int i=1;i<=m;i++){
		cin>>E[i].u>>E[i].v>>E[i].w;
		E[i].id=i;
	}
	sort(E+1,E+m+1,cmp);
	for(int i=1;i<=n;i++)pre[i]=i;
	for(int i=1,j=1;j<=n-1&&i<=m;i++){
		int x=E[i].u,y=E[i].v;
		if(find(x)==find(y))continue;
		j++;
		used[i]=true;
		pre[find(x)]=find(y);
		if(E[i].id>=n)chosen++;//需要选的新边数量
		last=i;
	}//Kruskal
	if(E[last].id>=n){
		for(int i=1;i<=n;i++)pre[i]=i;
		for(int i=1;i<last;i++){
			if(used[i]&&E[i].w<E[last].w){
                pre[find(E[i].u)]=find(E[i].v);
            }
		}//小的旧边
		for(int i=last+1;i<=m;i++){
			if(E[i].w<=d){
				if(E[i].id<n&&find(E[i].u)!=find(E[i].v)){
					chosen--;
					break;
				}//可被优化的大的旧边
			}else break;
		}
	}
	cout<<chosen;
	return 0;
}
```

完结。
