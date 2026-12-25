# 题意：

小 B 有 $N$ 个下属。有 $M$ 个可能会拍照的人，每一个人如果拍了照就会支付给小 B 一定的钱，但是他会指定部分下属一起拍照。而携带下属是需要一定费用的，询问最大收益。

# 思路：

这是一个最大权值闭合图的问题，这里简单介绍一下概念：**在一个有向图中，用部分点构成一个集合，且该集合所有点的出边指向点也在该集合内**。而图中所有点点权和最大的一个闭合图称之为**最大权值闭合图**。

我们定义 $sum$ 为如果所有人都照了相且不考虑支出的情况下的和。

对于一个拍照的人来说我们如何使用网络流来分辨我们的最优抉择是否涵盖这个人呢？考虑将超级源向每个可能拍照的人连接一条流量为如果这个人拍照的支出，将每一个下属向超级汇连接一条流量为带这个下属的支出的边，最后在把每个拍照的人需求的下属连接一条无限流量的边。

就样例来说，图如下：

![](https://cdn.luogu.com.cn/upload/image_hosting/tyyq35vv.png?x-oss-process=image/resize,m_lfit,h_1700,w_2250)

只看一个客户的话，如果我们选择这个客人拍照对于总收入是亏损的，那么我们可以理解为拿这个客人的钱去支付等值的一部分对应下属的需求（有下属可以不支付完，先交部分的钱）。那么我们一定会少赚这个人拍了照会给我们的钱，这个数值也是流量。

如果这个客人他拍了照之后支付的钱可以付得起带下属的钱，那么我们就把 $sum$ 减去带下属的钱表示花费了这么多钱带走了这几个下属，然后这两个下属到超级汇的边的流量为 $0$，~~表示之后的人可以白嫖~~。

对于多个客户一起支付同一个个下属的情况，就会用到先前说的预先支付，也就是说，即使之前并没有选择这个人拍照，但是流量的减少是实打实的，比如说样例中先处理完客户一的最优策略是把第一个下属支付完，第二个下属支付 $5$ 元，这个时候第二个下属只需要 $1$ 元就可以带走了，客户二给予的 $25$ 元支付第二个下属剩下的与第三个下属全部的费用是足够的。那么我们就把情况的理解认为两个客户都拍照了。

总体正确性来说，这个客户是否拍照的选择都是暂时的，如果最后没有人和他共同支付且总体是赚钱的，我们认为他不会被选，那么先前预先支付的钱我们本来就拿不到，所以是正确的。

# code:

```cpp
#include<bits/stdc++.h>
#define inf 2147483647
using namespace std;
int n,m,s,t,u,v;
long long w,ans,dis[520010];
int tot=1,now[520010],head[520010];
int k;
struct node{
	int to,net;
	long long val;
}e[520010];
inline void add(int u,int v,long long w){
	tot++;
	e[tot].to=v;
	e[tot].val=w;
	e[tot].net=head[u];
	head[u]=tot;
	tot++;
	e[tot].to=u;
	e[tot].val=0;
	e[tot].net=head[v];
	head[v]=tot;
}
int bfs(){
	for(int i=1;i<=90020;i++){
		dis[i]=inf;
	}
	queue<int>q;
	q.push(s);
	dis[s]=0;
	now[s]=head[s];
	while(!q.empty()){
		int x=q.front();
		q.pop();
		for(int i=head[x];i;i=e[i].net){
			int v=e[i].to;
			if(e[i].val>0&&dis[v]==inf){
				q.push(v);
				now[v]=head[v];
				dis[v]=dis[x]+1;
				if(v==t){
					return 1;
				}
			}
		}
	}
	return 0;
}
int dfs(int x,long long sum){
	if(x==t){
		return sum;
	}
	long long k,res=0;
	for(int i=now[x];i&&sum;i=e[i].net){
		now[x]=i;
		int v=e[i].to;
		if(e[i].val>0&&(dis[v]==dis[x]+1)){
			k=dfs(v,min(sum,e[i].val));
			if(k==0){
				dis[v]=inf;
			}
			e[i].val-=k;
			e[i^1].val+=k;
			res+=k;
			sum-=k;
		}
	}
	return res;
}
int sum;
int main(){
	cin>>m>>n;
	s=90001;
	t=90002;
	for(int i=1;i<=m;i++){
		cin>>k;
		sum+=k;
		add(s,i,k);
		while(cin>>k&&k){
			add(i,k+m,inf);
		}
	}
	for(int i=1;i<=n;i++){
		cin>>k;
		add(m+i,t,k);
	}
	while(bfs()){
		ans+=dfs(s,inf);
	}
	cout<<sum-ans;
}
```
update：

- 修改了 LaTeX。

- 修改了部分文笔混乱，再次修改了 LaTeX，如果依然有误恳请具体指出，感激不尽。
