## [P7407 [JOI 2021 Final] 机器人 / Robot](https://www.luogu.com.cn/problem/P7407)

- **简要题意：**

  给出一张 $n$ 个点，$m$ 条边的无向图，每条边有两个属性 $c_i,p_i$，每次可以花费 $p_i$ 的代价，将 $c_i$ 修改为 $[1,m]$ 中的任意数字。要求从 $1$ 出发，每次只能走与本点相连且 $c$ 在与本点相连的边中仅出现一次的边，用最小的代价修改 $c$，使得有一条路径，能够到达 $n$。
    

  $n\le 1\times 10^5,m \le 2\times 10^5$。
- **思路简述：**
    
  显然，由于我们可以使得每条边的颜色互不相同，所以只有 $1$ 与 $n$ 不联通时无解。

  考虑有解时如何求出最小代价。

  有一个显然的结论，由于边权 $\ge0$，所以一个点重复经过肯定不优。

  如果我们必须经过某一条路径，且它不能在不修改时走过，那么它就会产生代价。而这条路径有两种方法修改，使得其能够通过。
        
  - 将与其起点相连的除自身外的所有边修改成其他颜色。

  - 将其自身修改成其他颜色。

 
  显然，操作一的连边是好刻画的，直接向另一个点连一条边权为 $(\sum p_j)-p_{in}$ 即可。

  如何刻画操作二？其实，可以直接拆点。考虑只有 $m\le2\times 10^5$ 种颜色。而我们只需要向 $to$ 与 $to$ 分出来对应 $c_{i}$ 的点分别连一条边权为 $p_i$ 和 $0$ 的边，而 $to_{c_i}$ 向所有其相连的，且与之相邻边颜色为 $c_i$ 的点也连连一条权为 $(\sum p_{c_i})-p_j$ 即可。

  为什么这样拆点后连边是对的？因为，对于拆出来的点的出边，它的边权正好包括了到达本点的代价与从本点出发到达另一点的代价。

  边的总数量级是 $m$ 的，点也是。

  直接上 dijkstra，时间复杂度 $O(m\log m)$。

    ---
- **Code：**

```cpp
#include<bits/stdc++.h>
#define int long long
#define mk make_pair
using namespace std;
const int N=1e6+10,inf=1e14;
int m,n,dis[N],s,f[N],cnt,tmp,sum[N];
struct edge{
	int l,r,col,p;
}a[N];
struct node{
	int to,w;
	bool operator <(const node &a)const{
		return a.w<w;
	}
};
vector<node>v[N];
priority_queue<node>q;
void dij(){
	while(!q.empty()) q.pop();
	q.push(node{s,0});
	for(int i=1;i<=tmp;i++)
		dis[i]=inf,f[i]=0;
	dis[s]=0;
	while(!q.empty()){
		node k=q.top();
		q.pop();
        if(f[k.to]==1) continue;
        f[k.to]=1;
		for(node i:v[k.to]){
			if(i.w+dis[k.to]<dis[i.to]){
				dis[i.to]=dis[k.to]+i.w;
				q.push(node{i.to,dis[i.to]});
			}
		}
	}
	return;
}
void add(int l,int r,int w){
	v[l].push_back(node{r,w});
	return;
}
map<pair<int,int>,int>mp;
map<pair<int,int>,int>mpp;
map<pair<int,int>,int>mppp;
vector<int>cl[N];
void aeg(int l,int r,int c,int w){
	if(mpp[mk(l,c)]==1)
		add(l,r,0);
	else{
		if(mppp[mk(l,c)]==0){
			tmp++;
			mppp[mk(l,c)]=tmp;
		}
		if(mppp[mk(r,c)]==0){
			tmp++;
			mppp[mk(r,c)]=tmp;
		}
		int op=mppp[mk(l,c)],opp=mppp[mk(r,c)];
		sum[op]=mp[mk(l,c)];
		sum[opp]=mp[mk(r,c)];
		add(l,r,sum[op]-w);
		add(op,r,sum[op]-w);
		add(l,opp,0);
		add(l,r,w);
	}
	return;
}
signed main(){
	s=1;
    ios::sync_with_stdio(false);
    cin.tie(0);cout.tie(0);
	cin>>n>>m;
	tmp=n;
	for(int i=1;i<=m;i++){
		cin>>a[i].l>>a[i].r>>a[i].col>>a[i].p;
		mp[mk(a[i].l,a[i].col)]+=a[i].p;
		mp[mk(a[i].r,a[i].col)]+=a[i].p;
		mpp[mk(a[i].l,a[i].col)]++;
		mpp[mk(a[i].r,a[i].col)]++;
		cl[a[i].l].push_back(a[i].col);
		cl[a[i].r].push_back(a[i].col);
	}
	for(int i=1;i<=m;i++){
		aeg(a[i].l,a[i].r,a[i].col,a[i].p);
		aeg(a[i].r,a[i].l,a[i].col,a[i].p);
	}
	dij();
	if(dis[n]>=inf) cout<<-1;
	else cout<<dis[n];
	return 0;
}

```
---
