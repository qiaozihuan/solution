## 题意描述
$n$ 个顶点的多边形，节点逆时针编号，给定 $n-3$ 条线使其形成三角剖分。

定义一次操作 $(a,b,c,d)$ 为删除连接节点 $a,b$ 的线，添加连接节点 $c,d$ 的线，使其形成新的三角剖分。
$q$ 次询问，每次有类型 $t$：
* 若 $t=1$，有整数 $a,b,c,d$，表示进行一次操作 $(a,b,c,d)$。
* 若 $t=2$，有整数 $x$，要经过若干次操作让 $n-3$ 条线都有共同端点 $x$，求最小操作次数，以及在最小化操作次数的基础上求方案数。

$n,q\le2\times10^5$。

## 题解
最小操作次数是好求的，只要一条线不以点 $x$ 为一个端点，就需要花费 $1$ 的代价。我们只需要用 `ans` 数组维护以该点为端点的线的个数，再计算 `n-3-ans[x]` 即可得到答案。

考虑怎样求出方案数。

手玩一下就会发现，一次操作其实就是在一个四边形中把一条对角线换成了另一条对角线。为了让操作次数最小，就要让新对角线的一个端点是 $x$。但这需要满足一个前提，新对角线不能与已有的线相交。所以操作之间是有先后关系的。但是，应当怎样维护这个过程呢？

在这样的三角剖分类型的题中，有一个经典 $\rm{trick}$：把每个三角形看作一个节点，两个三角形之间若有公共的线就在节点之间连一条边。这样就构成了一棵 $n-2$ 个节点，$n-3$ 条边的树。在这棵树中，只有相邻节点所代表的两个三角形才能拼成一个四边形，也就是能把一条对角线换成了另一条对角线。那为了让新对角线的一个端点是 $x$，就要从所代表的三角形的顶点含有 $x$ 的节点开始，一步步沿着边往下走。

如果觉得比较抽象，可以看看这张~~从最高赞题解上偷的~~图：
![](https://cdn.luogu.com.cn/upload/image_hosting/4kzbzqos.png)
黑色的线表示已经与 $x$ 连接的线。五颜六色的点表示所代表的三角形的顶点不含有 $x$ 的节点。那我们就可以令黑点为根节点，每次取已有节点的孩子，求拓扑序个数就行了。在树或森林中，拓扑序个数为 $\dfrac{n!}{\prod\limits_{i=1}^n siz_i}$。简单证明一下。若不考虑父亲要排在儿子之前的限制，共有 $n!$ 种可能的排列。但对于一个节点 $i$，它排在以 $i$ 为根的子树中所有节点最前面的方案占总方案的 $\dfrac{1}{siz_i}$，那只要把所有节点的限制乘起来就好了。

题目要求支持删除线、添加线的操作，以及查询答案。考虑如何维护$\dfrac{1}{\prod siz}$。注意到树上以一个节点为根的子树大小就是它在多边形中对应的弧所包含的顶点个数。因此每一条线的贡献就是让不包含在弧中的顶点的答案除以这条弧的顶点个数。这是一个区间乘、单点查询的问题，可以用树状数组维护答案的差分。

注意这是在环上进行修改，需要处理一些细节。下面代码中 `loop_upd` 函数就是把左端点大于右端点的修改分成两段。而 `modify` 的功能就是在新增或删除一条线后，对这条线两边的弧更新答案。

视 $n,q$ 同阶，时间复杂度 $O(n\log n)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define N 200010
#define ll long long
int n,q,x,y,t,a,b,c,d,ans[N];
ll tree[N],fac[N];
const ll P=1e9+7;
ll qpw(ll a,ll b){
	ll res=1;
	while(b){
		if(b&1) (res*=a)%=P;
		(a*=a)%=P;
		b>>=1;
	}
	return res;
}
ll inv(ll val,bool flag=1){
	return flag?qpw(val,P-2):val;
}
void upd(int x,ll val){
	for(;x<=n;x+=x&-x) (tree[x]*=val)%=P;
}
ll query(int x){
	ll res=1;
	for(;x;x-=x&-x) (res*=tree[x])%=P;
	return res;
}
void interval_upd(int x,int y,ll val){
	upd(x,val);
	upd(y+1,inv(val));
}
void loop_upd(int x,int y,ll val){
	x=(x-1+n)%n+1,y=(y-1+n)%n+1;
	if(x<=y) interval_upd(x,y,val);
	else interval_upd(1,y,val),interval_upd(x,n,val);
}
void modify(int x,int y,bool k){
	if(x>y) swap(x,y);
	ans[x]+=(k?1:-1),ans[y]+=(k?1:-1);
	loop_upd(x+1,y-1,inv(n-(y-x)-1,k));
	loop_upd(y+1,x-1,inv(y-x-1,k));
}
int main(){
	scanf("%d%d",&n,&q);
	fac[0]=1;
	for(int i=1;i<=n;i++) tree[i]=1;
	for(int i=1;i<=n-3;i++){
		scanf("%d%d",&x,&y);
		modify(x,y,1);
		fac[i]=fac[i-1]*i%P;
	}
	while(q--){
		scanf("%d",&t);
		if(t==1){
			scanf("%d%d%d%d",&a,&b,&c,&d);
			modify(a,b,0);
			modify(c,d,1);
		}else{
			scanf("%d",&x);
			int res=n-3-ans[x];
			printf("%d %lld\n",res,fac[res]*query(x)%P);
		}
	}
} 
```
