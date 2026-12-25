# P10943 [PacNW 2004] Going Home 题解
[传送门](https://www.luogu.com.cn/problem/P10943)

~~本蒟蒻的第一篇题解~~
## 题目大意
> 在 $n \times m$ 网格地图上有 $k$ 个人和 $k$ 个房子。每个人都要进入一所房子，且每个房子只能容纳一个人。求每个人移动距离之和的最小值（路径可以相交）。
## 分析
由于人和房子一一对应，很容易联想到二分图匹配。

接下来的问题是如何建图。注意到数据范围不大，于是考虑对于每一个个人，向每一个房子连一条边。又因为路径可交，所以直接以人和房子的曼哈顿距离为边权。问题转化为二分图带权匹配。

我们可以使用费用流解决。先设第 $i$ 个人编号为 $i$，第 $j$ 个房子编号为 $j+k$。把上述的边改为从第 $i$ 个人到第 $j$ 房子的有向边，容量为 $1$（一个人对一个房子），费用为 $|x_i-x_j|+|y_i-y_j|$。再分别设立源点 $s=0$ 和汇点 $t=2k+1$。从 $s$ 向每一个人连容量 $1$ 费用 $0$ 的有向边；再从每一个房子向 $t$ 连一条容量 $1$ 费用 $0$ 的有向边。

用 Edmonds-Karp 跑最小费用最大流就行了，**注意多测清空**。

## AC Code
```cpp
#include<bits/stdc++.h>
using namespace std;
#define pii pair<int,int>
#define xx first
#define yy second
const int N = 2e2+20,M=1e5+5;
int n,m,s,t,d[N],v[N],pre[N],incf[N],inf=0x3f3f3f3f,mfl,ans;//pre存增广路上节点前缀，mfl最大流，ans最小费用
int head[N],nex[M],ver[M],edge[M],cost[M],tot;
pii man[N],h[N];//man是人坐标，h是房子坐标
void add(int x,int y,int z,int c){
	ver[++tot]=y,edge[tot]=z,cost[tot]=c,nex[tot]=head[x],head[x]=tot;
	ver[++tot]=x,edge[tot]=0,cost[tot]=-c,nex[tot]=head[y],head[y]=tot;//注意反向花费-c，初始剩余容量0
}
bool spfa(){
	queue<int> q;
	memset(d,0x3f,sizeof(d));
	memset(v,0,sizeof(v));//记得清空
	incf[s]=inf;//各边最小剩余容量
	q.push(s),d[s]=0,v[s]=1;
	while(q.size()){
		int x=q.front();v[x]=0;q.pop();
		for(int j = head[x];j;j=nex[j]){
			int y = ver[j],z=edge[j],c=cost[j];
			if(z){
				if(d[y]>d[x]+c){
					d[y]=d[x]+c;
					pre[y]=j;//存前缀，便于更新
					incf[y]=min(incf[x],z);
					if(!v[y]) q.push(y),v[y]=1;
				}
			}
		}
	}
	if(d[t]==inf) return 0;//没有增广路了，算法结束。
	return 1;
}
void upd(){//更新增广路上边剩余容量
	int x=t;
	while(x!=s){
		int i = pre[x];
		edge[i]-=incf[t];
		edge[(i-1^1)+1]+=incf[t];
		x=ver[(i-1^1)+1];
	}
	mfl += incf[t];
	ans+=incf[t]*d[t];
}
signed main(){
	while(cin >> n >> m&&(n||m)){//多测
		mfl=ans=tot=0;
		memset(head,0,sizeof(head));
		memset(nex,0,sizeof(nex));
		memset(ver,0,sizeof(ver));
		memset(edge,0,sizeof(edge));
		memset(cost,0,sizeof(cost));//记得清空
		int cnt1=0,cnt2=0;
		for(int i = 1;i<=n;i++){
			string s;
			cin >> s;
			for(int j = 1;j<=m;j++){
				char c=s[j-1];
				if(c=='m') man[++cnt1].xx=i,man[cnt1].yy=j;//人
				if(c=='H') h[++cnt2].xx=i,h[cnt2].yy=j;//房
			}
		}
		for(int i = 1;i<=cnt1;i++){
			for(int j = 1;j<=cnt2;j++){
				add(i,j+cnt1,1,abs(man[i].xx-h[j].xx)+abs(man[i].yy-h[j].yy));//费用曼哈顿距离，建边
			}
		}
		s=0,t=cnt1+cnt2+1;
		for(int i = 1;i<=cnt1+cnt2;i++){
			if(i<=cnt1) add(s,i,1,0);
			else add(i,t,1,0);
		}
		while(spfa()) upd();
		cout << ans << "\n";
	}
}
```
The end.
