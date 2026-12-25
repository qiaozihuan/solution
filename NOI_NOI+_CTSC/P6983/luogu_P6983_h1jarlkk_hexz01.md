# 题解 P6983 [NEERC2015] King’s Inspection

~~一道紫题，当场吓懵。~~

## 题意

给定一个 $n$ 个点，$m$ 条边的有向图，求一条恰好经过每个点的一条回路。

## 思考

这道题首先想到 dfs，可是复杂度 $O(n \times m)$ 貌似不太靠谱。

接着观察到数据范围，发现 $m$ 竟然只比 $n$ 大 20，于是考虑从这个地方入手。

因为最难的地方就是怎么处理出度大于 1 的点，也就是下一步有很多选择的点，然而最多只有 20 个点出度大于 1，所以可以分类处理。

首先每个点可以分三种情况：
1. 出度为 0，也就是说到达不了任何点，但是要求的这条回路上任意一个点都有后继，所以无解，输出 ```There is no route, Karl!```。
2. 出度为 1，此时这个点只能走向一个点，没有其他选择，所以走这条边。
3. 出度大于 1，此时把这个点加入 dfs 点集，进行 dfs。

dfs 时就枚举出边，最后跳 suf（后继）验证就好了。

## Code:
``` cpp
#include <iostream>
using namespace std;
const int N=1e5+7, M=N+20;
int n, m;
int head[N], nxt[M], to[M], out[N], tot=0;//邻接表和出度数组
int tool[N], tot2=0, suf[N];//tool:dfs数组   suf:后继数组，用来找路径
bool flag[N], vis[N];
void add(int u, int v){
	tot++;
	nxt[tot]=head[u];
	head[u]=tot;
	to[tot]=v;
	out[u]++;
}
bool check(){
	for(int i=1;i<=n;i++)
		flag[i]=0;
	int i;
	for(i=1;suf[i]!=1;i=suf[i]){
		if(flag[i])
			return 0;
		flag[i]=1;
	}
	flag[i]=1;
	for(i=1;i<=n;i++)
		if(!flag[i])
			return 0;
	return 1;
}
bool dfs(int x){
	if(x==tot2+1){
		if(check()){
			int i;
			for(i=1;suf[i]!=1;i=suf[i])
				cout<<i<<" ";
			cout<<i<<" "<<1<<endl;
			return 1;
		}else
			return 0;
	}
	for(int i=head[tool[x]];i;i=nxt[i]){
		if(vis[to[i]])
			continue;
		vis[to[i]]=1;
		suf[tool[x]]=to[i];
		if(dfs(x+1))
			return 1;
		suf[tool[x]]=0;
		vis[to[i]]=0;
	}
	return 0;
}
int main(){
	cin>>n>>m;
	while(m--){
		int u, v;
		cin>>u>>v;
		add(u, v);
	}
	for(int i=1;i<=n;i++){
		if(out[i]==0){
			cout<<"There is no route, Karl!"<<endl;
			return 0;
		}else if(out[i]==1){
			int v=to[head[i]];
			if(vis[v]){
				cout<<"There is no route, Karl!"<<endl;
				return 0;
			}
			vis[v]=1;
			suf[i]=v;//选择后继
		}else{
			tool[++tot2]=i;
		}
	}
	if(!dfs(1))
		cout<<"There is no route, Karl!"<<endl;
	return 0;
}
```
