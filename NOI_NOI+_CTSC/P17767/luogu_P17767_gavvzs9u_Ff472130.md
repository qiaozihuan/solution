### [「LDOI R2」排列 / Permutation](https://www.luogu.com.cn/problem/P17767)

#### solution

这个询问本质上是在求 $a_i$ 到 $a_j$ 的距离与 $a_j$ 到 $a_k$ 的距离之和，所以若一个排列 $a$ 满足条件，则 $b_i=n-a_i+1$ 同样满足条件，因为 $b$ 中任意两个元素的距离与 $a$ 中相等。

首先考虑从值 $1,n$ 入手，发现如果我们确定了值 $1,n$ 分别在 $p_1,p_n$，那么对于每个位置 $i$，我们可以询问 $(i,p_1,p_n)$，得到的值即为 $a_i-1+n-1$，于是可以解出 $a_i$。

现在问题变成了如何求出 $1,n$ 的位置，考虑从左到右扫整个序列，维护当前扫过的数最大值和最小值所在的位置，令最大值所在位置是 $R$，最小值所在位置是 $L$，初始时 $L=1,R=2$（因为将每个位置的值 $a_i$ 变成 $n-a_i+1$ 同样满足条件，所以可以认定 $a_1<a_2$），考虑加入一个位置 $x$，让 $j$ 依次选取 $L,R,x$，$i,k$ 选取其他两个位置，得到三种询问，因为让 $j$ 等于值在中间的数的询问一定比其他询问得到的答案小（根据绝对值的几何意义），所以可以确定出哪两个位置分别是最大值和最小值的位置。

令 $d(i,j)=\left\lvert a_i-a_j\right\rvert$，发现上面的三种询问分别在问 $d(L,x)+d(x,R),d(x,L)+d(L,R),d(x,R)+d(R,L)$，并且返回值最小值等于新的最大值与最小值之差，所以实际上可以维护出 $d(L,R)$，从而使用两次询问得到 $d(L,x)+d(x,R),d(x,L)+d(L,R)$ 后，将 $d(x,R)+d(R,L)$ 求出来，这样加入一个位置只需要两次询问。

这个做法的询问次数为 $3n$，其中有很多多余操作，可以使用一些优化手法和随机化做到大约 $1.4\times 10^5$ 次询问。

发现确定 $1,n$ 的位置需要耗费的询问次数太多了，所以考虑不用确定出 $1,n$ 的位置，而是确定一个较小值的位置。

考虑随机出 $B$ 个位置，通过上面的方法得到这 $B$ 个位置中最小值和最大值的位置 $L,R$ 和它们的距离 $d(L,R)$，那么对于每个位置 $i$，可以通过一次询问 $(i,L,R)$ 得到 $d(i,L)+d(L,R)$，解出 $d(i,L)$。

考虑到 $B$ 个位置中 $a_L$ 不会太大，可以认为小于 $a_L$ 的数比大于 $a_L$ 的数少，所以如果一个距离 $x$ 在所有的 $d(i,L)$ 中只出现了一次，说明 $a_L-x<1$，那么可以找到最小的 $x$，从而复原出 $a_L$。

现在还需要确定每个位置 $i$ 上的值是 $a_L+d(i,L)$ 还是 $a_L-d(i,L)$，发现 $a_L-d(i,L)\ge 1$ 的位置不会很多，并且 $a_L-d(p_n,L)<1$，所以找到 $n$ 的位置，然后对于 $a_L-d(i,L)\ge 1$ 询问 $(L,i,p_n)$ 来确定 $i$ 上的值是否在 $[a_L,n]$ 之间即可，对于每个不同的 $d(i,L)$ 只需要询问一次。

期望下值小于 $a_L$ 的位置约为 $\frac{n}{B}$ 个，所以询问次数大约为 $n+2B+\frac{n}{B}$，取 $B=200$ 可以轻松通过。

时间复杂度线性，我偷了个懒所以实现时在每个 $d(i,L)$ 询问了两次。

:::info[code]

```cpp
#include<cstdio>
#include<algorithm>
#include<vector>
#include<random>
using namespace std;
#define ll long long
#define qwq Ff472130
#define f(i,l,r) for (int i=l;i<=r;i++)
#define F(i,l,r) for (int i=l;i>=r;i--)
int query(int i, int j, int k);

inline int ask(int i,int j,int k) {return query(i,j,k);}
inline int work(int &L,int &R,int k,int dis) {
	if (!dis) {
		int y=ask(L,k,R);
		if (y==dis) return dis;
		int x=query(L,R,k),z=query(k,L,R);
		int mn=min({x,y,z});
		if (x==mn) R=k;
		if (z==mn) L=k;
		return mn;
	}
	int y=ask(L,k,R);// (L,k)+(k,R)
	if (y==dis) return dis;
	int x=query(L,R,k);// (L,R)+(k,R)
	int z=y-x+dis+dis;
	int mn=min({x,y,z});
	if (x==mn) R=k;
	if (z==mn) L=k;
	return mn;
}

mt19937 Ff(472130);
inline int rnd(int n) {return Ff()%n+1;}

inline vector<int> solve2(int n) {
	vector<int> id;
	f(t,1,200) id.push_back(rnd(n));
	sort(id.begin(),id.end());
	id.erase(unique(id.begin(),id.end()),id.end());
	int L=id.back();id.pop_back();
	int R=id.back();id.pop_back();
	int dis=0;
	for (int x:id) dis=work(L,R,x,dis);
	vector<int> d(n+10),vis(n+10),ans(n+10);
	int st=0;
	f(i,1,n) {
		if (i==L) d[i]=0;
		else if (i==R) d[i]=dis;
		else d[i]=ask(i,L,R)-dis;
		vis[d[i]]++;
	}
	int vL=1,pn=0;
	while (vis[vL]==2) vL++;
	f(i,1,n) {
		if (i==L) {ans[i]=vL;continue;}
		if (vis[d[i]]==1) ans[i]=vL+d[i];
		if (ans[i]==n) pn=i;
	}
	f(i,1,n) if (!ans[i]) {
		if (ask(L,i,pn)==n-vL) ans[i]=vL+d[i];
		else ans[i]=vL-d[i];
	}
	vector<int> ret;
	f(i,1,n) ret.push_back(ans[i]);
	return ret;
}

inline vector<int> solve1(int n) {
	int L=rnd(n),R=rnd(n);
	while (L==R) L=rnd(n);
	vector<int> id;
	f(i,1,n) if (i!=L&&i!=R) id.push_back(i);
	shuffle(id.begin(),id.end(),Ff);
	int dis=0;
	for (int x:id) {
		dis=work(L,R,x,dis);
		if (dis==n-1) break;
	}
	vector<int> ret;
	f(i,1,n) {
		if (i==L) {ret.push_back(1);continue;}
		if (i==R) {ret.push_back(n);continue;}
		ret.push_back(ask(i,L,R)-n+2);
	}
	return ret;
}

vector<int> solve(int n, int sid) {
//	return solve2(n);
	if (n==8) return solve1(n);
	return solve2(n);
}

/*
一些基本事实：
p_i=n-p_i+1 与 p 等价
找到 1,n 后对于每个位置 x 询问 (x,p_1,p_n) 即可确定
得到若干个n的做法 4n ?
好像找到比较小的就行了？
*/
```

:::
