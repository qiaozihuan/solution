### 思路：

update：2026.9

被自己之前写的东西整笑了。

最小权闭合子图状物，差不多建模方式。

最小割模型，考虑要么割所有指向 $x$ 的，要么直接割 $x$，对应分别是 $a_i,b_i$。

左部点由右部点支配它的点指向，流量无穷大，额外的代价由源点 $S$ 引入，每个左部点指向自己右部点代表直接选，边权对应为 $b_i$。

最后 $X$ 指向汇点求答案。

直接说有点晦涩，看代码画画图会比较清晰。


### 代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int n,m;
const int Maxn=1e12; 

struct node{
	int nex,to,val;
}e[1000005];
int tot=1;
int he[1000005];

inline void add(int x,int y,int w){
	e[++tot].nex=he[x];
	e[tot].to=y;
	e[tot].val=w;
	he[x]=tot;
}

int a[1000005];
int p[1000005];

int q;



int ans;

int dis[1000005];
int now[1000005];
int s,t;


inline int bfs(){
	for (int i=1;i<=2*n+2;i++){
		dis[i]=Maxn;
	}
	queue<int>q;
	q.push(s);
	dis[s]=0;
	now[s]=he[s];
	while(q.size()){
		int x=q.front();
		q.pop();
		for (int i=he[x];i;i=e[i].nex){
			int v=e[i].to;
			if (e[i].val>0 && dis[v]==Maxn){
				q.push(v);
				now[v]=he[v];
				dis[v]=dis[x]+1;
				if (v==t){
					return 1;
				}
			}
		}
	} 
	return 0;
}

inline int dfs(int x,int sum){
	if (x==t){
		return sum;
	}
	int res=0;
	for (int i=now[x];i && sum;i=e[i].nex){
		now[x]=i;
		int v=e[i].to;
		if (e[i].val>0 && (dis[v]==dis[x]+1)){
			int k=dfs(v,min(sum,e[i].val));
			if (k==0){
				dis[v]=Maxn;
			}
			e[i].val-=k;
			e[i^1].val+=k; 
			res+=k;
			sum-=k;
		}
	}
	return res;
}



int x[1000005];
int y[1000005];

signed main(){
	cin>>n>>m;
	s=2*n+2;
	t=2*n+1;
	for (int i=1;i<=m;i++){
		cin>>x[i]>>y[i];
	}
	for (int i=1;i<=n;i++){
		cin>>a[i];
	} 
	for (int j=1;j<=n;j++){
		cin>>p[j];
	}
	
	for (int i=1;i<=n;i++){
		add(s,i,a[i]);
		add(i,s,0);
	}
	for (int i=1;i<=n;i++){
		add(i,i+n,p[i]);
		add(i+n,i,0);
	}
	
	for (int i=1;i<=m;i++){
		add(x[i]+n,y[i],Maxn);
		add(y[i],x[i]+n,0);
	}
	cin>>q;
	add(q+n,t,Maxn);
	add(t,q+n,0);
	while(bfs()){
		ans+=dfs(s,Maxn);
	} 
	
	cout<<ans;
	
	return 0;
}
```
