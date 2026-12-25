发现题解区都实现得比较长，就来提供一份自认为比较清秀的实现。同时说明一下怎样的优先队列复杂度正确。

---

### 思路

第一思路是堆维护每个人离它最近出口的距离。

已满的出口 可能多次重复入堆（这好解决）

但快要满的出口也会重复入堆：可以想象一组数据，每个出口容量为 1，然后所有人都从起点开始逆时针走。那样所有人会在所有出口都入队一次，退化成平方对数。

### 做法

容易发现我们不一定要维护**每个人**离他最近出口的距离。我们的注意力可以只放在那些**有可能下一个离开**的人身上。

什么意思呢，就是说假设 3 位置有一个出口，1 和 2 位置各有一人向 3 走。那么我们可以不关心 1 位置的人离他最近出口有多远，等 2 位置走到了再来看 1 位置。

维护两个链表：

一个按环上逆时针顺序，存放 所有逆时针走的人 和 当前未满的出口。

另一个按环上顺时针顺序，存放 所有顺时针走的人 和 当前未满的出口。

我们堆里放的就是“nxt 为出口”的那些人。

每次删除的时候只要看看会不会新产生“nxt 为出口”的人，顺手入堆就可以了。

细节：一开始建链表的时候，要注意位置相同该是谁在前面的问题（顺逆时针略有不同）。

### 复杂度证明

这时候代码里还是有 `if(ed[x] || !b[z]) continue;` 这句话，为什么复杂是对的呢？

首先 `if(ed[x]) continue` 是因为删掉出口的时候还没删掉人，可能把 最后从该出口离开的那个人 判定成 nxt=出口。至多发生 $m$ 次，其实可以通过精细实现避开但没必要。

其次 `if(!b[z]) continue` 发生当且仅当与我反方向的那个人占走了该出口的最后一个位置。每发生一次必然伴随着一个出口的湮灭，至多发生 $m$ 次。

换句话说，每个出口湮灭的时候，堆里至多有一个人觊觎这个出口（一定是反方向的，会使那个人出堆的时候发生一次这种 `continue`），所以至多发生 $m$ 次。

要是 `continue` 没发生，堆大小 -1。所以总体复杂度是线性对数。

```cpp
#include<bits/stdc++.h>
using namespace std;

#define pii pair<int,int>
#define mkp make_pair
#define fr first
#define sc second
#define pb emplace_back
#define data dara
int read()
{
	char c=getchar(); int res=0, f=1;
	while(!isdigit(c)) {if(c=='-') f=-1; c=getchar();}
	while(isdigit(c)) {res=(res<<3)+(res<<1)+(c^48); c=getchar();}
	return res*f;
}
const int N=4e5+1;

int n,m,L,s[N],b[N],tp[N],ed[N];
pii X[N]; int tt; vector<pii> A[2];

struct data
{
	int x,y,z;
	bool operator < (const data &y) const {
		return z==y.z ? x>y.x : z>y.z;
	}
};
priority_queue<data> q;

struct lianbiao
{
	pii nxt[N],lst[N];
	void link(int x,int y,int z) // x->y : z.
	{
		x=abs(x), y=abs(y);
		nxt[x]=mkp(y,z), lst[y]=mkp(x,z);
		if(x<=n && y>n) q.push((data){x,y,z});
	}
	void erase(int x)
	{
		link(lst[x].fr, nxt[x].fr, lst[x].sc+nxt[x].sc);
	}
} D[2];
int main()
{
	n=read(), m=read(), L=read();
	for(int i=2;i<=m;++i) s[i]=read();
	for(int i=1;i<=m;++i) b[i]=read();
	for(int i=1,k,x;i<=n;++i) k=read(), x=read(), A[k].pb(mkp(x,i)), tp[i]=k;
	
	tt=0;
	for(int i=1;i<=m;++i) X[++tt]=mkp(s[i],n+i);
	for(auto p : A[0]) X[++tt]=mkp(p.fr,-p.sc);
	sort(X+1,X+tt+1);
	for(int i=1;i<tt;++i)
		D[0].link(X[i].sc, X[i+1].sc, X[i+1].fr-X[i].fr);
	D[0].link(X[tt].sc, X[1].sc, L-X[tt].fr);
	// 逆时针链表
   
	tt=0;
	for(int i=1;i<=m;++i) X[++tt]=mkp(s[i],-n-i);
	for(auto p : A[1]) X[++tt]=p;
	sort(X+1,X+tt+1);
	for(int i=1;i<tt;++i)
		D[1].link(X[i+1].sc, X[i].sc, X[i+1].fr-X[i].fr);
	D[1].link(X[1].sc, X[tt].sc, L-X[tt].fr);
	// 顺时针链表
   
	int cnt=m;
	while(cnt && !q.empty())
	{
		data now = q.top(); q.pop();
		int x=now.x, y=now.y, z=y-n;
		if(ed[x] || !b[z]) continue;
		ed[x]=z, --b[z];
		if(!b[z]) D[0].erase(y), D[1].erase(y), --cnt;
		D[tp[x]].erase(x);
	}
	long long ans=0;
	for(int i=1;i<=n;++i) ans^=1ll*i*ed[i];
	printf("%lld\n",ans);
}
```
