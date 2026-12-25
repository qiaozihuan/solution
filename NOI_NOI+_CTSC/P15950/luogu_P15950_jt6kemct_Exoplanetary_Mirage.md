考虑到一个事实：假如这个图中存在一个环，那么就寄了，因为反转还上边的方向答案也是不变的。

考虑 DAG 的情况，我们一开始能知道出度为 $0$ 的所有点，通过问一个全 $0$ 的串和一个只有第 $i$ 位为 $1$ 的串即可。

既然都是 DAG 了，考虑拓扑排序，考虑这样一个过程：

- 找到一个没有出边的点 $x$。
- 找到所有 $(*,x)$ 的边。并且断开他们。
- 若图上还有边，重复以上过程。

如何维护上述过程？注意到我们要干两个事情：

- 在断开一条边 $(y,x)$ 是判断 $y$ 是否已经没有出边。
- 找到所有 $(y,x)$ 的边。

断开边这个是好维护的，将 $y$ 所有已知可达点设为 $1$ 和 $0$ 比较即可。

找到边考虑二分，每次询问一个集合里面是否含有这个边，咋询问？将这个集合里所有数设为 $1$ 并且将 $x$ 所有可达点设为 $1$ 和上述字符串但是将 $x$ 设为 $0$ 比较即可。

询问次数是 $O(m\log n+n)$ 的，可以通过。

```cpp
#include<bits/stdc++.h>
bool solve(int N, int M);
int query(std::vector<int> x, std::vector<int> y);
void answer(int a, int b);
using namespace std;
//code

#define pb emplace_back
int n,m;
int vis[2005];
vector<int> e[2005];

bool pwp(int u){
	vector<int> a(n,0),b(n,0);
	queue<int> q;
    q.push(u);
	a[u]=1;
	while(!q.empty()){
		int f=q.front();q.pop();
		for(int i:e[f]){
			if(!a[i]) a[i]=1,q.push(i);
		}
	} 
	return query(a,b)==0;
}
bool check(vector<int> v,int u){
	vector<int> a(n,0),b(n,0);
	queue<int> q;
    q.push(u);
	a[u]=1;
	while(!q.empty()){
		int f=q.front();q.pop();
		for(int i:e[f]){
			if(!a[i]) a[i]=b[i]=1,q.push(i);
		}
	} 
	for(int i:v) a[i]=b[i]=1;
	return query(a,b)==1;
}

bool solve(int _n,int _m){
	n=_n,m=_m;
	queue<int> q;
	for(int i=0;i<n;i++){
		vector<int> a(n,0),b(n,0);
		b[i]=1;
		if(!query(a,b)) q.push(i),vis[i]=1;
	}
	while(q.size()){
		int f=q.front();q.pop();
		vector<int> vec;
		for(int i=0;i<n;i++) if(!vis[i]) vec.pb(i);
		int L=-1;
		while(L<(int)vec.size()-1){
			int l=L,r=vec.size();
			while(l+1<r){
				int mid=l+r>>1;
				vector<int> v;
				for(int i=L+1;i<=mid;i++) v.pb(vec[i]);
				if(check(v,f)) r=mid;
				else l=mid;
			}
			if(r<vec.size()){
                e[vec[r]].push_back(f);
				answer(vec[r],f);
				if(pwp(vec[r])) q.push(vec[r]),vis[vec[r]]=1;
			}
            L=r;
		}
	}
	for(int i=0;i<n;i++) if(!vis[i]) return 0;
	return 1;
}
```
