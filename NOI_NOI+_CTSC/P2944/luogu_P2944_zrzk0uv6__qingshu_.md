# 题意：

与寻常最小割点问题大抵相同，不做过多赘述（如果没有做过最小割点问题的，可以考虑左拐隔壁 [P1345](https://www.luogu.com.cn/problem/P1345)）。有区别的地方在于本题有 $N$ 个点是无法被割断的（因为她们说她们的农场是没有被摧毁的）。

# 思路：

首先考虑源点汇点，因为汇点已经给出为 $1$ 号点，所以我们只需要建立一个超级源向 $N$ 个打来求救电话的点链接一条边，这个是好操作的。

对于**原图**中每一条边，我们定义流量均为 $inf$，因为我们需要防止混淆究竟割的是什么使该增广路成为非可行流。

考虑如何实现割点，拆点呗。对于有可能被摧毁点入点向出点链接一条流量为 $1$ 的边，如果流量为 $0$ 则表示该点被摧毁。对于不可能被摧毁的点则链接一条流量为 $inf$ 的边，可以无限制经过。

最后套上板子就可以优雅的通过这道题了。

# code：

虽然演示代码使用的 hlpp，但是并不影响理解核心建图思想。

```cpp
#include<bits/stdc++.h>
using namespace std;
long long n,m,s,t,ouye;
struct _qingshu_{
	long long to,nxt;
	long long val;
}e[25200010];
long long head[25200010],tot=1; 
long long over[25200010],vist[25200010];
long long gap[25200010],h[25200010];
struct cmp{
	bool operator()(long long x,long long y)const{
		return h[x]<h[y];
	}
};
priority_queue<long long,vector<long long>,cmp>qq;
void add(long long u,long long v,long long w){
	e[++tot].to=v;
	e[tot].nxt=head[u];
	head[u]=tot;
	e[tot].val=w;
	
	e[++tot].to=u;
	e[tot].nxt=head[v];
	head[v]=tot;
	e[tot].val=0;
}
bool bfs(){
	for(long long i=s;i<=t;i++) h[i]=0x3f3f3f3f;
	h[t]=0;
	queue<long long>q;
	q.push(t);
	while(!q.empty()){
		long long x=q.front();
		q.pop();
		for(long long i=head[x];i;i=e[i].nxt){
			long long v=e[i].to;
			if(h[v]>h[x]+1&&e[i^1].val){
				h[v]=h[x]+1;
				q.push(v);
			}
		}
	}
	return (h[s]!=0x3f3f3f3f);
}
void push(long long x){
	for(long long i=head[x];i;i=e[i].nxt){
		long long v=e[i].to;
		if(e[i].val&&h[x]==h[v]+1){
			long long k=min(e[i].val,over[x]);
			e[i].val-=k;
			e[i^1].val+=k;
			over[x]-=k;
			over[v]+=k;
			if(v!=s&&v!=t&&!vist[v]){
				qq.push(v);
				vist[v]=1;
			}
			if(!over[x]){
				return;
			}
		}
	}
}
void relable(long long x){
	h[x]=0x3f3f3f3f;
	for(long long i=head[x];i;i=e[i].nxt){
		long long v=e[i].to;
		if(e[i].val&&h[x]>h[v]+1){
			h[x]=h[v]+1;
		}
	}
}
long long hlpp(){
	if(!bfs()){
		return 0;
	}
	h[s]=2*n+1;
	for(long long i=1;i<=2*n+1;i++){
		if(h[i]!=0x3f3f3f3f){
			gap[h[i]]++;
		}
	}
	for(long long i=head[s];i;i=e[i].nxt){
		long long v=e[i].to;
		if(e[i].val){
			over[v]+=e[i].val;
			e[i^1].val=e[i].val;
			e[i].val=0;
			if(v!=s&&v!=t&&!vist[v]){
				qq.push(v);
				vist[v]=1;
			}
		}
	}
	while(!qq.empty()){
		long long x=qq.top();
		qq.pop();
		vist[x]=0;
		push(x);
		if(over[x]){
			gap[h[x]]--;
			if(!gap[h[x]]){
				for(long long i=1;i<=2*n+1;i++){
					if(i!=s&&i!=t&&h[i]>h[x]&&h[i]<=2*n+1){
						h[i]=2*n+2;
					}
				}
			}
			relable(x);
			gap[h[x]]++;
			vist[x]=1;
			qq.push(x);
		}
	}
	return over[t];
}
long long no[25200010];
int main(){
	cin>>n>>m>>ouye;
	t=1;
	s=2*n+1;
	for(long long i=1,u,v;i<=m;i++){
		cin>>u>>v;
		add(u+n,v,0x3f3f3f3f);
		add(v+n,u,0x3f3f3f3f);
	}	
	for(long long i=1,u;i<=ouye;i++){
		cin>>u;
		no[u]=1;
		add(s,u,0x3f3f3f3f);
	}
	for(long long i=1;i<=n;i++){
		if(no[i]){
			add(i,i+n,0x3f3f3f3f);
		}
		else{
			add(i,i+n,1);
		}
	}
	cout<<hlpp();
}

```

update：

暂无。
