我们充分发扬人类智慧，用拓扑排序，每次将最长链的边删除，跑多少次答案就是多少。  

我们知道理论上最优策略就是每次删除最长链，但是可能会有很多条最长链，导致答案不一样。  

但是不一样的方案也有可能跑出相同的最优解，观察到这样的答案在 $n,m$ 不大时差别不大，而且一定不小于答案，所以我们随机邻接表的顺序跑 $100$ 遍，取最小值，能在数据稳定输出正确答案，跑得飞快。  

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=105;
int n;
int G[N][N],g[N][N],son[N][N],m[N];
vector<int> E[N];
int in[N],d[N],dis[N],to[N];
int cnt;
int main(){
	scanf("%d",&n);
	for(int i=1;i<=n;i++){
		scanf("%d",m+i);
		for(int j=1;j<=m[i];j++){
			int u;
			scanf("%d",&son[i][j]);
			in[son[i][j]]++;
			G[i][son[i][j]]=1;
			g[i][son[i][j]]=1;
		}
	}
	int aans=1e9+7;
	for(int xx=1;xx<=100;xx++){
		int ans=0;
		for(int i=1;i<=n;i++){
			E[i].clear();
			cnt+=m[i];
			random_shuffle(son[i]+1,son[i]+m[i]+1);//随机遍历顺序
			for(int j=1;j<=m[i];j++) E[i].push_back(son[i][j]);
			for(int j=1;j<=n;j++) G[i][j]=g[i][j];
		}
		while(cnt){
			ans++;
			queue<int> q;
			for(int i=1;i<=n;i++){
				dis[i]=0,d[i]=in[i];
				to[i]=0;
				if(d[i]==0) q.push(i);
			}
			int tmp=0,siz=-1;
			while(q.size()){
				int p=q.front();
				q.pop();
				if(dis[p]>siz){
					tmp=p;
					siz=dis[p];
				}
				for(auto i:E[p]){
					if(dis[p]+2-G[p][i]>dis[i]){
						dis[i]=dis[p]+2-G[p][i];
						to[i]=p;
					}
					d[i]--;
					if(d[i]==0) q.push(i);
				}
			}
			while(tmp){
				int tmp2=to[tmp];
				if(G[tmp2][tmp]==1){
					cnt--;
					G[tmp2][tmp]=2;
				}
				tmp=tmp2;
			}
		}
		aans=min(ans,aans);
	}
	printf("%d",aans);
}
```
