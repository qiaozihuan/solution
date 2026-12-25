很具有教育意义的做法。

[题目指路](https://www.luogu.com.cn/problem/P1173)。

### 题意

给定一个 $n$ 行 $m$ 列的网格图，其中被删去了 $c$ 个点。求至少再删去多少点可以使图不连通，或报告无解。

### 思路

无解情况显然，点数 $\le 1$ 或两个点相邻。下面讨论有解情况。

首先，图中肯定存在度为 $2$ 的点（角落），因此答案不超过 $2$。

然后，答案为 $0$ 当且仅当原图不连通，为 $1$ 当且仅当存在割点，其他都是 $2$。

暂且不谈怎么求割点，$10^{18}$ 个点判连通性都比较困难吧。传统的 bfs 和并查集都不管用。

不过，[这道题](https://www.luogu.com.cn/problem/P3776)也是连通性问题，还都是网格图。在这道题中，我们使用了平面图欧拉公式。本题我们同样可以考虑欧拉公式。

我们有 $|V|-|E|+|R|=p+1$，其中 $|V|$ 为点集大小，$|E|$ 为边集大小，$|R|$ 为划分出的区域数，$p$ 为连通块数。注意 $|R|$ 要包括网格的外部。

初始时 $|V|=nm,|E|=(n-1)m+n(m-1),|R|=(n-1)(m-1)+1$。我们现在要研究删除一个点时等式左边三个量的变化。

$|V|$ 是容易的。每次删掉一个点就减 $1$。

$|E|$ 的话，遍历与删除的点四连通的点，有多少个点没被删除就减多少。

我们发现删除一个点时，它周围的四个格子会合并到一起，最多影响 $4c$ 个格子。可以用动态开点并查集维护格子的连通块（不是原图的连通块）。两个连通块合并了就让 $|R|$ 减一。

依次删除点，最后看满不满足 $|V|-|E|+|R|=2$ 就可以判断连通性了。

然后是割点。发现割点只会在与被删除的点八连通的地方，可以逐个测试这些位置删除后是否连通。注意测试完一个点需要撤销。如果在删除某个点后 $|V|-|E|+|R|>2$ 就证明这个点时割点，答案为 $1$。

特判一下 $n=1$ 或 $m=1$，此时只要有解且连通答案就是 $1$。

时间复杂度 $O(c\log c)$，瓶颈在于可撤销并查集（按秩合并）。

### 代码

```cpp
#include<bits/stdc++.h>
#include<ext/pb_ds/assoc_container.hpp>
#include<ext/pb_ds/hash_policy.hpp>
#define F(i,a,b) for(int i(a),i##i##end(b);i<=i##i##end;++i)
#define ll long long
#define fi first
#define se second
using namespace std;
const int step[8][2]={{0,1},{1,0},{0,-1},{-1,0},{1,1},{-1,1},{-1,-1},{1,-1}},MAXC=1e5+1;
int n,m,c;
pair<int,int>pos[MAXC];
inline ll id(int x,int y){return m*(x-1ll)+y;}
__gnu_pbds::gp_hash_table<ll,int>ququ,area;
int cnt,dsu[MAXC<<2],siz[MAXC<<2];
inline ll arid(int x,int y){
	if(x<=0||x>=n||y<=0||y>=m) return 0;
	if(area.find(id(x,y))!=area.end()) return area[id(x,y)];
	else return area[id(x,y)]=++cnt,dsu[cnt]=cnt,siz[cnt]=1,cnt;
}
int find(int x){return dsu[x]==x?x:find(dsu[x]);}
ll V,E,R;
stack<pair<int,int> >stk;
void merge(int x,int y,bool op=0){
	x=find(x),y=find(y);
	if(x==y) return;
	if(siz[x]<siz[y]) swap(x,y);
	if(op) stk.push(make_pair(x,y));
	--R,dsu[y]=x,siz[x]+=siz[y];
	return;
}
void undo(){
	auto qwq=stk.top();
	stk.pop();
	++R,dsu[qwq.se]=qwq.se,siz[qwq.fi]-=siz[qwq.se];
	return;
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	int T; 
	for(cin>>T;T;--T){
		cin>>n>>m>>c;
		siz[cnt=0]=1,dsu[0]=0;
		while(!stk.empty()) stk.pop();
		ququ.clear(),area.clear();
		V=n*1ll*m,E=(n-1ll)*m+n*(m-1ll),R=(n-1ll)*(m-1)+1;
		F(i,1,c){
			int&x(pos[i].fi),&y(pos[i].se);
			cin>>x>>y;
			ququ[id(x,y)]=1,--V;
			F(j,0,3){
				int xx=x+step[j][0],yy=y+step[j][1];
				if(xx>n||xx<=0||yy>m||yy<=0) continue;
				if(ququ.find(id(xx,yy))==ququ.end()) --E;
			}
			merge(arid(x-1,y),arid(x,y));
			merge(arid(x,y-1),arid(x,y));
			merge(arid(x-1,y-1),arid(x-1,y));
		}
		if(V-E+R>2){
			cout<<"0\n";
			continue;
		}
		if(V<=2){
			cout<<"-1\n";
			continue;
		}
		if(n==1||m==1){
			cout<<"1\n";
			continue;
		}
		bool flag=0;
		F(i,1,c){
			F(j,0,7){
				int x(pos[i].fi+step[j][0]),y(pos[i].se+step[j][1]);
				if(x>n||x<=0||y>m||y<=0||ququ.find(id(x,y))!=ququ.end()) continue;
				--V;
				ll tmp=E;
				F(k,0,3){
					int xx=x+step[k][0],yy=y+step[k][1];
					if(xx>n||xx<=0||yy>m||yy<=0) continue;
					if(ququ.find(id(xx,yy))==ququ.end()) --E;
				}
				int cc=cnt;
				merge(arid(x-1,y),arid(x,y),1);
				merge(arid(x,y-1),arid(x,y),1);
				merge(arid(x-1,y-1),arid(x-1,y),1);
				if(V-E+R>2){
					cout<<"1\n";
					flag=1;
					break;
				}
				while(!stk.empty()) undo();
				if(arid(x-1,y)>cc) area.erase(id(x-1,y));
				if(arid(x,y-1)>cc) area.erase(id(x,y-1));
				if(arid(x-1,y-1)>cc) area.erase(id(x-1,y-1));
				if(arid(x,y)>cc) area.erase(id(x,y));
				E=tmp,cnt=cc,++V;
			}
			if(flag) break;
		}
		if(!flag) cout<<"2\n";
	}
	return 0;
}
```
