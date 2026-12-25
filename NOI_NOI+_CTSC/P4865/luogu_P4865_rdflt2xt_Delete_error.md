~~没人写那我写一下吧。~~
### 题目：
[Link](https://www.luogu.com.cn/problem/P4865) ，题意不再复述。
### 暴力：
暴力很好想，实际上就是每次访问一个图，边权小于 $tim$ 的边表示连通，否则不连通。特别的，对于每次询问，第 $k_i$ 条边不连通，求所有连通块大小。

先求每个连通块。暴力枚举未被标记的点为开头，按条件搜索一遍，对于每个连通了的点打上标记，就能求出所有连通块的大小了。

我们对于每个连通块求答案，若一个连通块大小为 $b$，则其方案数为 $b\times (b-1)$，由于两个不连通的块答案不相互影响，则总答案为 $ans=\sum b\times (b-1)$。

每次遍历时间为 $O(n)$，总时间复杂度 $O(T\times n)$，不知道有人创过去没。

### 优化：
我们观察到数据不同的 $k$ 个数都为 $10^3$ 级别的，能想到大概会有一个复杂度和这个 $k$ 有关的解。于是想到枚举 $k$，对于每个 $k$ 做以 $tim$ 从小到大排序，每次 $tim$ 变大时加上合法的边连接两点所在连通块，此时 $ans$ 加上两点所在连通块大小相乘再乘二，对于两点所在连通块连接可以用并查集完成。

总时间复杂度 $O(10^3\times n\log n)$，实际上并查集甚至可以跑不到 $O(\log n)$，加上启发式合并非常快，可以视为 $O(10^3\times n)$,不过我没写就过了。
### Code:
用动态数组存访问会更美观（）。
```
#include<bits/stdc++.h>
using namespace std;
const int MAXN=1e4+5;
int t,n,ans[MAXN];
struct Node{
	int sz,id;
}f[MAXN];
struct Edge{
	int u,v,w,id;
	bool operator<(Edge _){
		return w<_.w;
	}
}e[MAXN];
struct Q{
	int tim,id;
	bool operator<(Q _){
		return tim<_.tim;
	}
};
vector<Q> q[MAXN];
int Find(int x){
	if(f[x].id==x) return x;
	return f[x].id=Find(f[x].id);
}
void solve(int k){
	int now=0,pos=1;
	for(int i=1;i<=n;i++){
		f[i].sz=1,f[i].id=i;
	}
	for(int i=0;i<q[k].size();i++){
		while(pos<n&&e[pos].w<q[k][i].tim){
			if(e[pos].id!=k){
				int u=e[pos].u,v=e[pos].v;
				now+=f[Find(u)].sz*f[Find(v)].sz*2;
				f[Find(u)].sz+=f[Find(v)].sz;
				f[Find(v)].id=f[Find(u)].id;
			}	
			pos++;
		}
		ans[q[k][i].id]=now;
	}
}
int main(){
	cin>>t>>n;
	for(int i=1;i<n;i++){
		cin>>e[i].u>>e[i].v>>e[i].w;
		e[i].id=i;
	}
	sort(e+1,e+n+1);
	for(int i=1;i<=t;i++){
		int tim,k;
		cin>>tim>>k;
		q[k].push_back(Q{tim,i});
	}
	//cout<<"Yes"<<"\n";
	for(int i=0;i<=10000;i++){
		if(q[i].size()){
			sort(q[i].begin(),q[i].end());
			solve(i);
		}
	}
	//cout<<"Yes"<<"\n";
	for(int i=1;i<=t;i++) cout<<ans[i]<<"\n";
	return 0;
}
```
有问题请私信，大概率在。
