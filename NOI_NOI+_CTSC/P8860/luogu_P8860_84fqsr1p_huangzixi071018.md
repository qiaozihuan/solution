# 题目大意：
一个 $n$ 个点和 $m$ 条边的有向图，有 $q$ 次操作，判断第 $x$ 条边是否能够删除，若可以则删除。

# 思路：
可以先给每条边一个权值，为这个点的最早删除时刻，若没删除则设为 $q+1$。找一条从 $1$ 到 $n$ 的路径使得路径上的边的删除时刻的最小值最大，可以发现这就是剩下的那条路径了。所以我们只需要求出这条路径即可，考虑用贪心的思想，类似于求最短路，贪心的先扩展删除时刻大的边即可，用堆维护。

# 代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N=5e5+5;
vector<pair<int,int>>e[N];
int a[N],res[N],p[N],g[N],b[N],n;
bool v[N];
void js(){
	priority_queue<pair<int,int>>q;
	q.push(make_pair(0,1));
	while(!q.empty()){
		int x=q.top().second;
		q.pop();
		if(v[x])continue;
		v[x]=1;
		if(x==n)break;
		for(int i=0;i<e[x].size();i++){
			int y=e[x][i].first,id=e[x][i].second;
			if(v[y])continue;
			if(a[id]>a[p[y]]){
				p[y]=id;
				g[y]=x;
				q.push(make_pair(a[id],y));
			}
		}
	}
}
int main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	int m,q;
	cin>>n>>m>>q;
	for(int i=1;i<=m;i++){
		int x,y;
		cin>>x>>y;
		e[x].push_back(make_pair(y,i));
		a[i]=q+1;
	}
	for(int i=1;i<=q;i++){
		int x;
		cin>>x;
		b[i]=x;
		if(a[x]>i){
			a[x]=i;
		}
	}
	js();
	int x=n;
	while(x!=1){
		res[p[x]]=1;
		x=g[x];
	}
	for(int i=1;i<=q;i++){
		if(res[b[i]]||a[b[i]]!=i){
			cout<<"0\n";
		}else{
			cout<<"1\n";
		}
	}
	return 0;
}
```
