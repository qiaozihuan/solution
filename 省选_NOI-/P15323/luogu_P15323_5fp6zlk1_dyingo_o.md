## 前言
蒟蒻没多少做交互题的经验，交了10发才过...
## 思路
不难想到叶子比较特殊，所以可以先考虑叶子。
可以先固定任意一点 $u$，然后 $1$ 从 $n$ 查询一遍。

因为查询到的答案可以理解为以 $u$ 到 $v$ 当成根后 $Size_u \times Size_v$ 的乘积 ， 所以查询到的最小的那一个点就是叶子节点。

然后可以让一个叶子节点为根，遍历一遍即可求出所有节点的子树大小。

接着考虑如何考虑某个点的父亲 ：

1. 如果 $u$ 为 $v$ 的父亲，则一定有 $Size_u > Size_v$ 。

2. 如果 $u$ 为 $v$ 的父亲，则查询 $(u,v)$ 的返回值为 $Size_v\times(n-Size_v)$

若满足以上两点，则 $u$ 一定为 $v$ 的父亲。

统计的话可以考虑按 $Size$ 大小枚举 $u$，考虑确定儿子。

1. 首先建立备选儿子集合 $S$，初始为空。
2. 判断对于枚举的 $v$，判断 $u$ 是否为 $v$ 的父亲。
3. 将已经成为 $u$ 儿子的点 $v$ 踢出 $S$，并将 $u$ 加入 $S$。

复杂度是 $O(n^2)$，但跑不满。
## 代码
```cpp
#include<iostream>
#include<set>
#include<algorithm>
#include<vector>
using namespace std;
int query(int u, int v);
typedef long long ll;
const int N = 4e3 + 10;
int Size[N],fa[N],b[N],top,phi[N];//祝早日把Crush BETA收了 
bool cmp(int x,int y) {
	return Size[x]<Size[y];
} 
vector<pair<int, int>> guess(int n) {
	int x=1,mi=1e9,rt=1;
	//找叶子节点 
	for(int i=2;i<=n;i++) {
		int y=query(1,i);
		if(mi>y) mi=y,rt=i;
	}
	//处理子树长度 
	Size[rt]=n;
	for(int i=1;i<=n;i++) {
		if(i==rt) continue;
		int y=query(i,rt);
		Size[i]=y;
	}
	for(int i=1;i<=n;i++) phi[i]=i;
	sort(phi+1,phi+1+n,cmp);
	vector<pair<int,int>> a;
	set<int> s; 
	//确定某个点的父亲
	for(int i=1;i<=n;i++) {
		int x=phi[i];
		if(Size[x]==1) {
			s.insert(x);
			continue;
		}
		top=0;
		for(auto y:s) {
			if(Size[y]>=Size[x]) continue;
			int z=query(x,y);
			if(z==Size[y]*(n-Size[y])) {
				a.push_back({x,y});
				b[++top]=y;
			}
		}
		for(int j=1;j<=top;j++) s.erase(b[j]);
		s.insert(x);
	}
	return a;
}
```
