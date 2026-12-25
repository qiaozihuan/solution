# Statement
定义一个博弈结构为，给定一个环，节点编号 $1$ 到 $m$。第 $i$ 个点到第 $i\mod n+1$ 的双向边上有 $a_i$ 颗石子。初始棋子将会放置在第 $k$ 个点，两名玩家轮流操作，将棋子向沿一条相邻的边移动，并使得边上的石子取出 **任意正整数**，不能操作者负。

$q$ 次操作，有修改 $a_x\to y$，或者选定 $[l,r]$ 内的 $a$ 进行一局游戏，求有多少种初始棋子的放置方式使得先手必胜。

# Solution
## 解决博弈结构
首先我们可以想到：存在边权为 $0$ 的情况很特殊。具体地：我们从一条链的任意位置出发，如果它离任意一个 $0$ 权边的 **距离** 为奇数，则可以将其定义为正方向，每次移动向该方向移动并取空，一定能取掉最后一条边上的石头，使得对手进入必败态。否则，它没有办法必胜。

推广到不存在边权为 $0$ 的情况，对于一个奇环，先手张三选定一个正方向，每次 **取完** 一条边上的所有石头，和上述情况一样，都为先手必胜。

推广到偶环，显然，**第一位** 将一条边上 **取完** 的玩家必败，所以大家都得规避这个必败态，对于它们的移动方式：如果一次取石子取出的数量 $>1$ 则一定不优。因此，设石子数量最小值为 $k$，在规定正方向下，第一个经过石子个数为 $k$ 的边的玩家必败，因此我们设 $d_1$ 和 $d_2$ 分别为距离起点两种方向下 **最近的** $k$。若 $d_1$ 和 $d_2$ 有任意一者为奇数，则该游戏先手必胜。
## 数据结构实现
综上，我们特判第二种情况，而第三种情况，使用线段树维护答案。记录区间最小值，最左侧最右侧的最小值，以及答案。$O(1)$ 的信息合并是简单的。

总时间复杂度 $O(q\log m)$。

# 示例代码
```cpp
#include <bits/stdc++.h>
using namespace std;
#define rep(i,l,r) for(int i=(l);i<=(r);++i)
#define per(i,r,l) for(int i=(r);i>=(l);--i)
const int NR=3e5+5,inf=1e9+7;
int m,q,a[NR],op,x,y,f[NR],g[NR];
int calc(int len) { return (len&1)?(len>>1):len; }
struct Node {
	int ls,rs,mn,sum;
}T[NR<<2];
Node operator+(const Node &x,const Node &y) {
	 Node z;
	if(x.mn==y.mn) {
		z.mn=x.mn,z.ls=x.ls,z.rs=y.rs,z.sum=x.sum+y.sum;
		z.sum+=calc(y.ls-x.rs); 
	} else if(x.mn<y.mn) z.mn=x.mn,z.ls=x.ls,z.rs=x.rs,z.sum=x.sum;
	else z.mn=y.mn,z.ls=y.ls,z.rs=y.rs,z.sum=y.sum;
	return z;
}
#define mid (s+t>>1)
void modify(int pos,int val,int s=1,int t=m,int p=1) {
	if(s==t) 
		return T[p]=(Node){pos,pos,val,0},void();
	if(pos<=mid)modify(pos,val,s,mid,p<<1);
	else modify(pos,val,mid+1,t,p<<1|1);
	T[p]=T[p<<1]+T[p<<1|1];
}
Node query(int l,int r,int s=1,int t=m,int p=1,Node res={0,0,inf,0}) {
	if(l<=s&&t<=r)return T[p];
	if(l<=mid)res=res+query(l,r,s,mid,p<<1);
	if(mid<r)res=res+query(l,r,mid+1,t,p<<1|1);
	return res;
}
int main() {
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>m>>q;
	rep(i,1,m)cin>>a[i],modify(i,a[i]);
	while(q--) {
		cin>>op>>x>>y;
		if(op==1) { 
			modify(x,y);
		} else { 
			Node h=query(x,y);
			if((y-x+1)%2&&h.mn) {
				cout<<y-x+1<<'\n';continue;
			}
			int L=(y-h.rs)+(h.ls-x+1);
			cout<<h.sum+calc(L)<<'\n';
		}
	}
	return 0;
} 
```
