## 思路
我们先来看一下 $s=2$ 的情况。由于此时评测数量之差不超过 1，这是在启示我们用黑白染色。考虑将同一个评测机中的两个点连边，再将颜色相同的边两两配对进行连边。最后跑二染色即可。

证明：此时我们可以发现对于任意一个点 $u$，最多只有两条边与其相连，因此整个图的黑白染色一定有解。此外，对于任意一对颜色相同的点，它一定会被分到连边，剩余的那个点无论放到哪边对答案都没有影响，因此，这样分正确性可以保证。

接下来考虑 $s=2^k$ 的情况，此时我们考虑分治。

当分治到区间 $[l,r]$ 时，考虑将同一个评测机中的两个点两两配对连边，再将同种颜色两两配对连边，最后跑上面的染色即可。
## Code
```c++
#include<bits/stdc++.h>
using namespace std;
const int N=500005;
vector<int>mp[N],e[N],used[N];
bool u0[N],u1[N];
int col[N],n,s;
int calc(int x,int y){
	return (x-1)*s+y;
}
void bfs(int u){
	queue<pair<int,bool>>q;
	q.push({u,0});
	while(!q.empty()){
		int u=q.front().first;
		bool cl=q.front().second;
		q.pop();
		if(u0[u])continue;
		u0[u]=1;
		u1[u]=cl;
		for(int v:e[u])
			q.push({v,cl^1});
	}
}
void sol(int l,int r){
	if(l==r)return ;
	for(int i=1;i<=n;i++)
	for(int j=l;j<=r;j++){
		int node=calc(i,j);
		used[i][j]=0;
		e[node].clear();
		col[mp[i][j]]=0;
		u0[node]=u1[node]=0;
	}
	for(int i=1;i<=n;i++)
	for(int j=l;j<=r;j+=2){
		int u=calc(i,j),v=calc(i,j+1);
		e[u].push_back(v);
		e[v].push_back(u);
		if(mp[i][j]==mp[i][j+1])used[i][j]=used[i][j+1]=1;
	}
	for(int i=1;i<=n;i++)
	for(int j=l;j<=r;j++){
		if(used[i][j])continue;
		int t=col[mp[i][j]];
		if(t){
			col[mp[i][j]]=0;
			e[t].push_back(calc(i,j));
			e[calc(i,j)].push_back(t);
		}
		else col[mp[i][j]]=calc(i,j);
	}
	for(int i=1;i<=n;i++)
	for(int j=l;j<=r;j++)
		if(!u0[calc(i,j)])bfs(calc(i,j));
	int mid=(l+r)>>1;
	for(int i=1;i<=n;i++)
	for(int j=l,k=mid+1;k<=r;k++){
		if(!u1[calc(i,k)]){
			while(!u1[calc(i,j)])j++;
			swap(mp[i][j],mp[i][k]);
			u1[calc(i,j)]=0;
		}
	}
	sol(l,mid);
	sol(mid+1,r);
}
int main(){
	int sb;
	cin>>n>>s>>sb;
	for(int i=1;i<=n;i++){
		mp[i].resize(s+5);
		used[i].resize(s+5);
	}
	for(int i=1;i<=n;i++)
	for(int j=1;j<=s;j++)cin>>mp[i][j];
	sol(1,s);
	for(int i=1;i<=n;i++){
		for(int j=1;j<=s;j++)cout<<mp[i][j]<<" ";
		cout<<"\n";
	}
}
```
