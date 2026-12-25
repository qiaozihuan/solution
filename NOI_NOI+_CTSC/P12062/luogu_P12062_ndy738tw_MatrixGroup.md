## 前言

官方题解的思路我没看，好像很短的样子。不过本文讲的是没调出来的赛时做法，以及具体哪里写挂了。

如果，如果我当时能够意识到，这细微之处的错误呢……

## 题意

定义 $f(A)$ 为 矩阵 $A$ 经过如下操作后得到的结果：

1. 独立地对矩阵 $A$ 的每行进行排序，使得各行中的元素从左到右单调不降。如果排序过后的矩阵和排序之前完全相同，则此次变换停止，否则再进行 2. 中描述的操作。
2. 独立地对矩阵 $A$ 的每列进行排序，使得各列中的元素从上到下单调不降。如果排序过后的矩阵和排序之前完全相同，则此次变换停止，否则再进行 1. 中描述的操作。

现给定一个 $n$ 行 $m$ 列的整数矩阵 $P$，满足 $1\le P_{ij}\le n m$ 且矩阵中元素互不相同。

接下来有 $q$ 次操作，操作有以下两种：

- 修改操作：给定矩阵中的两个位置 $(x_1,y_1)$ 和 $(x_2,y_2)$，将这两个位置上的元素交换，即交换 $P_{x_1y_1}$ 和 $P_{x_2y_2}$。
- 查询操作：给定矩阵中的一个位置 $(x,y)$，输出矩阵 $f(P)$ 中该位置的元素，即 $f(P)_{xy}$。注意，**查询操作并不会真的改变矩阵形态**。

$nm\le 2\times10^5$，$q\le 2\times10^5$，5s，2GB。

## 题解

思路一部分来源于队友 [zhuzhu2891](https://www.luogu.com.cn/user/515385)，致谢。

首先观察到一个性质：最多两个操作各执行一次后，矩阵就行列分别有序了。考虑证明。因为如果不这样的话考虑一个 $x>y$ 违反条件，那把数分成 $\le y$ 的和 $>y$ 的，就只需要考虑 $01$ 矩阵即可。而对于 $01$ 矩阵这是显然的。一个感性的理解是把 $1$ 看成物品然后向右晃一次向下晃一次就全都堆在右下角了，而严格证明也不难，第一次之后所有 $1$ 都在右边，而第二次显然等价于对每行 $1$ 的个数进行排序。

那么只需要分两种情况：每行都排好了，这时不用排。否则排两次。先判掉前者：直接动态维护每行相邻元素有几个逆序对即可。那么接下来考虑后者。

$nm\le 2\times10^5$，乘积的形式容易想到根号分治。考虑 $n,m$ 分别小的时候，有没有方便的求法。

当 $n$ 很小时，因为要求的是每行排序后第 $y$ 列的第 $x$ 大，可以考虑把第 $y$ 列的每个元素都求出来，找到第 $x$ 大。而这只需要维护每行元素组成的集合即可。

当 $m$ 很小时，可以考虑每次修改至多影响两行，把影响的这两行重新排序，更新排序后每一列的集合，查询的时候查询第 $y$ 列的第 $x$ 大即可。

于是就做完了……吗？等等插入删除第 $k$ 大要用平衡树吧，平衡树根号 $\log$ 能过 $2\times10^5$ 就怪了。于是要考虑别的算法。

先解决平衡树之外的 $\log$。对于 $n$ 小时，求序列第 $k$ 大可以使用 `nth_element` 线性求出。对于 $m$ 小时，修改排序结果时，因为只修改了一个数，可以用插入排序类似的方法线性求解。

仔细分析一下。当 $n$ 小时，单次修改只会涉及 $O(1)$ 次集合修改，询问会涉及 $O(n)$ 次第 $k$ 大。当 $m$ 小时，单次修改会涉及 $O(m)$ 次集合修改，但询问只需要 $1$ 次第 $k$ 大。

考虑平衡复杂度。如果对于一个值域为 $V$ 的集合，可以 $O(1)$ 插入删除，$O(\sqrt V)$ 查第 $k$ 大，也可以 $O(\sqrt V)$ 插入删除，$O(1)$ 查第 $k$ 大，设 $nm$ 和 $q$ 同阶，则整个问题即可在 $O(q\sqrt q)$ 的时间复杂度内完成。

实际上这真的可以做到。

对于前者，考虑分块维护，把序列分成 $O(\sqrt V)$ 个长度为 $B=O(\sqrt V)$ 的块，每次修改更新每个元素是否在集合内，以及每个块有多少个元素。查询时从前往后找到目标元素所在块再在块内暴力扫即可。

对于后者，考虑分块链表，维护若干长度为 $B=O(\sqrt V)$ 的链表，每次修改找到第一个被影响的块暴力改，之后每个块只需要改一个元素同时链表头平移 $1$ 即可。查询直接定位需要的链表的需要的元素即可。

于是就做完了。

## 实现细节

我场上和现在补题都写挂了同样的两个地方。

一个地方是，需要注意在 $m$ 小时，你维护的是行排序后的每一列的集合，初始化时不能写错。

一个地方时，统计邻项逆序对时，如果被修改的两个元素是相邻的，可能会算重。

或许这是很弱智的错误……但如果那时的我能发现就好了啊。

## 代码

```cpp
#include <bits/stdc++.h>
#define rep(i,n) for(int i=0,del##i##verme=int(n);i<del##i##verme;++i)
#define rep1(i,n) for(int i=1,parano##i##a=int(n);i<=parano##i##a;++i)
#define pb push_back
#define y1 VividCycle
using namespace std;
const int N=200005;
const int B=512; 
const int Q=N/B+5;
struct ds1{
	bool in[N];int c[Q];
	void clear()
	{
		rep(i,N) in[i]=false;
		rep(i,Q) c[i]=0;
	}
	void insert(int x)
	{
		++c[x/B];in[x]=true;
	}
	void erase(int x)
	{
		--c[x/B];in[x]=false;
	}
	int kth(int k)
	{
		int bl=0;
		while(k>c[bl])
		{
			k-=c[bl];++bl;
		}
		int cur=bl*B;
		rep1(i,k)
		{
			while(!in[cur]) ++cur;
			++cur;
		}
		return --cur;
	}
};
struct ds2{
	int val[Q][B];
	int bg[Q];
	inline int& value(int x,int y)
	{
		return val[x][(y+bg[x])%B];
	}
	void clear()
	{
		rep(i,Q)
		{
			bg[i]=0;rep(j,B) val[i][j]=1145141;
		}
	}
	void insert(int x)
	{
		int cur=0;
		while(value(cur,B-1)<x) ++cur;
		int idx=bg[cur];
		while(val[cur][idx]<x)
		{
			++idx;if(idx==B)idx=0;
		}
		while(1)
		{
			swap(x,val[cur][idx]);
			++idx;if(idx==B)idx=0;
			if(idx==bg[cur]) break;
		}
		while(x!=1145141)
		{
			++cur;int id=(bg[cur]==0)?(B-1):(bg[cur]-1);
			swap(x,val[cur][bg[cur]==0?(B-1):(bg[cur]-1)]);
			bg[cur]=id;
		}
	}
	void erase(int x)
	{ 
		int cur=0;
		while(value(cur,B-1)<x) ++cur;
		int idx=bg[cur];
		while(val[cur][idx]<x)
		{
			++idx;if(idx==B)idx=0;
		}
		while(1)
		{
			int nx=(idx==B-1)?0:(idx+1);
			if(nx==bg[cur]) break;
			val[cur][idx]=val[cur][nx];
			idx=nx;
		}
		while(val[cur][bg[cur]]!=1145141)
		{
			int lst=(bg[cur]==0)?(B-1):(bg[cur]-1);
			val[cur][lst]=val[cur+1][bg[cur+1]];
			++cur;bg[cur]=(bg[cur]==B-1)?0:(bg[cur]+1);
		}
	}
	int kth(int k)
	{
		return value((k-1)/B,(k-1)%B);
	}
};
ds1 qaq[500];ds2 qvq[500];
int n,m,a,q,op,x1,y1,x2,y2;
int cnt;
vector<int> vc[200005];
int valt[500];
vector<int> st[200005];
void Delete(int x,int y){if(vc[x][y-1]>vc[x][y])--cnt;if(vc[x][y]>vc[x][y+1])--cnt;}
void Add(int x,int y){if(vc[x][y-1]>vc[x][y])++cnt;if(vc[x][y]>vc[x][y+1])++cnt;}
void solve_nsmall()
{
	rep1(i,n)
	{
		qvq[i].clear();
		rep1(j,m) qvq[i].insert(vc[i][j]);
	}
	while(q--)
	{
		cin>>op>>x1>>y1;
		if(op==1)
		{
			cin>>x2>>y2;
			if(x1==x2&&y1==y2) continue;
			if(x1!=x2)
			{
				qvq[x1].erase(vc[x1][y1]);
				qvq[x2].erase(vc[x2][y2]);
				qvq[x1].insert(vc[x2][y2]);
				qvq[x2].insert(vc[x1][y1]);
			}
			Delete(x1,y1);Delete(x2,y2);
			swap(vc[x1][y1],vc[x2][y2]);
			Add(x1,y1);Add(x2,y2);
			if(x1==x2&&abs(y1-y2)==1)
			{
				if(vc[x1][min(y1,y2)]<vc[x2][max(y1,y2)]) ++cnt;
				else --cnt;
			}
		}
		else
		{
			if(cnt==0)
			{
				cout<<vc[x1][y1]<<"\n";
				continue;
			}
			rep1(i,n) valt[i]=qvq[i].kth(y1);
			nth_element(valt+1,valt+x1,valt+n+1);
			cout<<valt[x1]<<"\n";
		}
	}
}
void solve_msmall()
{
	rep1(j,m)
	{
		qaq[j].clear();
	}
	rep1(i,n)
	{
		st[i]=vc[i];sort(st[i].begin(),st[i].end());
		rep1(j,m) qaq[j].insert(st[i][j]);
	}
	while(q--)
	{
		cin>>op>>x1>>y1;
		if(op==1)
		{
			cin>>x2>>y2;
			if(x1==x2&&y1==y2) continue;
			if(x1!=x2)
			{
				int v1=vc[x1][y1],v2=vc[x2][y2];
				int i1=0,i2=0;
				rep1(i,m) if(st[x1][i]==v1) {i1=i;break;}
				rep1(i,m) if(st[x2][i]==v2) {i2=i;break;}
				qaq[i1].erase(v1);
				qaq[i2].erase(v2);
				int j1=i1,j2=i2;
				swap(st[x1][i1],st[x2][i2]);
				while(st[x1][j1]<st[x1][j1-1])
				{
					--j1;qaq[j1].erase(st[x1][j1]);swap(st[x1][j1],st[x1][j1+1]);
				}
				while(st[x1][j1]>st[x1][j1+1])
				{
					++j1;qaq[j1].erase(st[x1][j1]);swap(st[x1][j1],st[x1][j1-1]);
				}
				while(st[x2][j2]<st[x2][j2-1])
				{
					--j2;qaq[j2].erase(st[x2][j2]);swap(st[x2][j2],st[x2][j2+1]);
				}
				while(st[x2][j2]>st[x2][j2+1])
				{
					++j2;qaq[j2].erase(st[x2][j2]);swap(st[x2][j2],st[x2][j2-1]);
				}
				for(int i=min(i1,j1);i<=max(i1,j1);++i) qaq[i].insert(st[x1][i]);
				for(int i=min(i2,j2);i<=max(i2,j2);++i) qaq[i].insert(st[x2][i]);
			}
			Delete(x1,y1);Delete(x2,y2);
			swap(vc[x1][y1],vc[x2][y2]);
			Add(x1,y1);Add(x2,y2);
			if(x1==x2&&abs(y1-y2)==1)
			{
				if(vc[x1][min(y1,y2)]<vc[x2][max(y1,y2)]) ++cnt;
				else --cnt;
			}
		}
		else
		{
			if(cnt==0)
			{
				cout<<vc[x1][y1]<<"\n";
				continue;
			}
			cout<<qaq[y1].kth(x1)<<"\n";
		}
	}
}
int main()
{
	ios_base::sync_with_stdio(false);
	cin.tie(0);
	cin>>n>>m>>q;
	rep1(i,n)
	{
		vc[i].pb(0);
		rep1(j,m)
		{
			cin>>a;
			if(a<vc[i].back()) ++cnt;
			vc[i].pb(a);
		}
		vc[i].pb(3614250);
	}
	if(n<m)
	{
		solve_nsmall();
	}
	else
	{
		solve_msmall();
	}
	return 0;
}
```
