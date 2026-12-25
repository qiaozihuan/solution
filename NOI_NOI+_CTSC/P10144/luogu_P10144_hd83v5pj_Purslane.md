# Solution

为啥我写个单 log 解法都得卡常？？我考场上写了这份代码，没过样例，然后我把删了。今天重写一遍，过了样例？但被卡常了。

UPD：并查集带 log。这下小丑了。那么我的代码是两只 log 的。

考虑我们建立出 $2n$ 个点的图，左边 $n$ 个点，右边 $n$ 个点，依次对齐。我们称左边点的编号为 $1$ 到 $n$，右边点的编号为 $n+1$ 到 $2n$。左边的点表示我们选择 $h_i$ 在最终的序列中。右边的点表示我们选择 $v-h_i$ 在最终的序列中。

这个图中边表示“一个数能放在另一个数后面”。那么相邻行之间的 $4$ 种连边分别对应如下情况：

- $i \to i+1$，如果 $h_i < h_{i+1}$。
- $i+n \to i+n+1$，如果 $h_i > h_{i+1}$。
- $i \to i+n+1$，如果 $h_i < v - h_{i+1}$，即 $v > h_i + h_{i+1}$。
- $i+1 \to i+n$，如果 $v<h_i+h_{i+1}$。

考虑 $v$ 事实上真正有区别的取值只有 $\dfrac{k}{2}$ 的形式，其中 $k$ 是正整数。所以考虑把所有的 $h$ 都乘上 $2$，于是下面的两条限制分别是 $v \ge h_i + h_{i+1} + 1$ 和 $v \le h_i + h_{i+1}-1$。

如果建立出这张图，我们就可以求出每个点沿着有向边走可以走到的最长路（或者记录最远到达哪一行对应的两个节点之一），然后对所有不同的 $v$ 取 $\max$ 就可以知道对于每个 $l$，最大的满足要求的 $r$ 是多少。

于是有一个很简单的 $O(n^2)$ 做法：把所有的 $v$ 拉出来离散化一下。

还有一个更简单的 $O(n \sqrt n)$ 做法。利用分块维护这个图的动态连通性。我考场上写了这个，没过。$150$ 行的代码正放在 cqyc 的电脑里面，恐怕已经给清掉了。

考场上曾经想过使用线段树分治。那么如何维护？

事实上，你把有向边当做无向边，然后维护连通块最浅行和最深行，记为 $l$ 和 $r$。每次你新合并出一个连通块的时候，给 $[l,r]$ 上所有点的最远到达和 $r$ 取 $\max$（观察到一个点最远到达至少是自己，相当于直接给 $[l,n]$ 这个区间取 $\max$。使用后缀和即可）。这样是 $O(n \log n)$ 的，稍加常数优化即可通过。

但是我在写这个做法的时候，不小心有一个细节写挂了，导致我以为这种做法是假的。而我构造了一个“反例”，而这个“反例”恰好是基于“有向边不能随便换成无向边”这一思路的。

其实我们只需要关系：合并两个连通块时，最浅的行一定可以到达最深的行吗？我画了一个这样的图：

![](https://s11.ax1x.com/2024/02/06/pF1K5UH.png)

很明显，如果我们新加入橙色的一条边，并不能保证最右边的那条线的顶端可以到达最左边那条线的底端。

不过稍微动动脑筋发现，这种唯一不合法的情况是不可能存在的。因为**我们的图只可能有两列点**，且**每条边只会连接相邻两行**，所以最右边这条线根本画不出来！

那么线段树分治就是合理的啦。

代码：

```cpp
#include<bits/stdc++.h>
#define ll long long
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
#define lson (k<<1)
#define rson (k<<1|1)
#define mid (l+r>>1)
using namespace std;
const int MAXN=5e5+10;
struct INFO {int id1,id2,fa,sze,mx,mn;};
int n,tot,tag[MAXN],fa[MAXN<<1],sze[MAXN<<1],mx[MAXN<<1],mn[MAXN<<1];
ll h[MAXN],lsh[MAXN<<1];
inline int find(const int k) {return (fa[k]==k)?k:(find(fa[k]));}
inline void merge(int u,int v,vector<INFO> &st) {
	int U=find(u),V=find(v);
	if(U==V) return ;
	if(sze[U]<sze[V]) swap(u,v),swap(U,V);
	st.push_back({U,V,fa[V],sze[U],mx[U],mn[U]});
	fa[V]=U,sze[U]+=sze[V],mn[U]=min(mn[U],mn[V]),mx[U]=max(mx[U],mx[V]);
	tag[mn[U]]=max(tag[mn[U]],mx[U]);
	return ;
}
inline void roll_back(vector<INFO>& st) {
	roff(i,(int)st.size()-1,0) {
		auto info=st[i]; int u=info.id1,v=info.id2;
		fa[v]=info.fa,sze[u]=info.sze,mx[u]=info.mx,mn[u]=info.mn;
	}
	return ;
}
struct Edge {
	pair<int,int> ed;
	int nxt;	
}edge[MAXN*40];
int itot,hd[MAXN<<3];
void add_edge(int u,pair<int,int> ed) {
	return edge[++itot]={ed,hd[u]},hd[u]=itot,void();
}
inline void insert(const int k,const int l,const int r,const int x,const int y,const pair<int,int> edge) {
	if(x<=l&&r<=y) return add_edge(k,edge),void();
	if(x<=mid) insert(lson,l,mid,x,y,edge);
	if(y>mid) insert(rson,mid+1,r,x,y,edge);
	return ;	
}
inline void solve(const int k,const int l,const int r) {
	vector<INFO> st;
	for(int i=hd[k];i;i=edge[i].nxt) merge(edge[i].ed.first,edge[i].ed.second,st);
	if(l!=r) solve(lson,l,mid),solve(rson,mid+1,r);
	roll_back(st);
	return ;
}
class IO_helper{
private:
	static const int L = 1 << 16;
	char in_buf[L], *in_st, *out_st;

	char _getc(){
		if (in_st == out_st)
		{
			out_st = (in_st = in_buf) + fread(in_buf, 1, L, stdin);
			if (in_st == out_st) return EOF;
		}
		return *in_st++;
	}
public:
	template <typename IntType>
	IO_helper &operator>>(IntType &x){
		bool ok=0;
		char c; while ((c = _getc()) < '0' || c > '9')ok|=c=='-';
		for (x = 0; c >= '0' && c <= '9'; c = _getc())
			x = x * 10 + c - '0';
		x=(ok?-x:x);
		return *this;
	}
} IO;
signed main() {
	IO>>n;
	ffor(i,1,n) IO>>h[i],h[i]<<=2;
	ffor(i,1,n-1) lsh[2*i-1]=h[i]+h[i+1],lsh[2*i]=h[i]+h[i+1]+1;
	lsh[2*n-1]=1,tot=2*n-1;
	sort(lsh+1,lsh+tot+1),tot=unique(lsh+1,lsh+tot+1)-lsh-1;
	ffor(i,1,n) fa[i]=i,fa[i+n]=i+n,sze[i]=sze[i+n]=1,mn[i]=mn[i+n]=mx[i]=mx[i+n]=i;
	vector<INFO> st;
	ffor(i,1,n-1) {
		if(h[i]<h[i+1]) merge(i,i+1,st);
		if(h[i]>h[i+1]) merge(i+n,i+n+1,st);
		int pos=lower_bound(lsh+1,lsh+tot+1,h[i]+h[i+1])-lsh-1;
		insert(1,1,tot,1,pos,{i+n,i+1});
		pos+=2;
		insert(1,1,tot,pos,tot,{i,i+n+1});
	}
	solve(1,1,tot);
	ffor(i,2,n) tag[i]=max(tag[i],tag[i-1]); 
	ll ans=0;
	ffor(i,1,n) ans+=max(0,tag[i]-i);
	cout<<ans;
	return 0;
}
```

你看我为了卡常还是付出了不少努力的。
