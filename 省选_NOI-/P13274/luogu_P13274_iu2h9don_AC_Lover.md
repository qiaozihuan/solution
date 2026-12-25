[P13274 [NOI2025] 三目运算符](https://www.luogu.com.cn/problem/P13274)

乍一看这个关系还是很复杂的，但是冷静下来我们发现 $t_i$ 的取值只与 $s_{i-2},s_{i-1},s_i$ 有关，这启发我们分析三个字符会怎样变化，意思是，我们考虑这样一个字符串：

$$
\texttt{\_\_\_XXX\dots X} 
$$

考察前三位的字符会怎样影响后面。打表不难发现，当前三位是 $101$ 时，进行一次变换会变成 $100$，然后就稳定了。当前三位是 $110$ 时，字串这样变化：

```
0 110XXXXX
1 1110XXXX
2 11110XXX
3 111110XX
4 1111110X
5 11111110
6 11111111
```

相当于这个 $110$ 不断后移，然后最终把整个串都推平。

而对于其他的组合，每次变换都不会有影响。

那做法就呼之欲出了，考虑 $s$ 最前面的 $110$，记其 $0$ 的位置为 $p$，这个会在 $n-p+1$ 轮之后扫平后面的一切字符，整个串也就稳定了。而对于 $101$，其最多只会影响一轮，所以用 $101$ 的存在性来决定答案是不是非 $0$ 的。

加入反转操作，则可以用线段树维护上述信息，即 $110$ 的最靠前位置，以及 $101$ 是否存在。

具体的，我们可以维护一个区间 $[l,r]$ 的 $s_l,s_{l+1},s_{r-1},s_r$，然后合并时大力分讨一下。

时间复杂度 $O(n\log n)$。

```cpp
#include <iostream>
#include <cstring>
#include <algorithm>

using namespace std;

typedef long long ll;
template<class T>void Min(T &x,T y) { if (y<x) x=y; }
const int N=400010;
int n,Q;
string s;

struct Node
{
	int l,r;
	int la,lb,ra,rb;
	int p110,p001;
	bool f101,f010;
	bool flip;
	void clr() { p110=p001=1e9,f101=f010=false,flip=false; }
} tr[N*4];

#define cur tr[u]
#define lc tr[u<<1]
#define rc tr[u<<1|1]

inline void pushup(int u)
{
	int mid=(cur.l+cur.r)>>1;
	cur.la=lc.la,cur.lb=(lc.lb!=-1 ? lc.lb : rc.la);
	cur.ra=(rc.ra!=-1 ? rc.ra : lc.rb),cur.rb=rc.rb;
	cur.p110=min(lc.p110,rc.p110);
	if (lc.ra==1 && lc.rb==1 && rc.la==0) Min(cur.p110,mid+1);
	else if (lc.rb==1 && rc.la==1 && rc.lb==0) Min(cur.p110,mid+2);
	cur.p001=min(lc.p001,rc.p001);
	if (lc.ra==0 && lc.rb==0 && rc.la==1) Min(cur.p001,mid+1);
	else if (lc.rb==0 && rc.la==0 && rc.lb==1) Min(cur.p001,mid+2);
	cur.f101=lc.f101 | rc.f101 | ((lc.ra==1 && lc.rb==0 && rc.la==1) || (lc.rb==1 && rc.la==0 && rc.lb==1));
	cur.f010=lc.f010 | rc.f010 | ((lc.ra==0 && lc.rb==1 && rc.la==0) || (lc.rb==0 && rc.la==1 && rc.lb==0));
}

inline void build(int u,int l,int r)
{
	cur.l=l,cur.r=r;
	cur.clr();
	if (l==r) 
	{
		cur.la=cur.rb=s[l]-'0';cur.lb=cur.ra=-1;
		return;
	}
 	int mid=(l+r)>>1;
 	build(u*2,l,mid);
 	build(u*2+1,mid+1,r);
 	pushup(u);
}

inline void Flip(int u)
{
	cur.flip^=1;
	cur.la^=1,cur.rb^=1;
	if (cur.l<cur.r) { cur.lb^=1,cur.ra^=1; }
	swap(cur.p110,cur.p001);swap(cur.f101,cur.f010);
}

inline void pushdown(int u)
{
	if (cur.flip)
	{
		Flip(u*2);
		Flip(u*2+1);
		cur.flip=0;
	}
}

inline void modify(int u,int l,int r)
{
	if (l<=cur.l && cur.r<=r) 
	{
		Flip(u);
		return;
	}
	pushdown(u);
	int mid=(cur.l+cur.r)>>1;
	if (l<=mid) modify(u*2,l,r);
	if (r>mid) modify(u*2+1,l,r);
	pushup(u);
}

inline int get()
{
	int res=(tr[1].f101 ? 1 : 0);
	if (tr[1].p110!=1e9) res=max(res,n-tr[1].p110+1);
	return res;
}

int main()
{
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	
	int id,T;cin >> id >> T;
	while (T--)
	{
		cin >> n >> Q;
		cin >> s;
		s=" "+s;
		
		ll ans=0;
		build(1,1,n);
		ans^=get();
		for (int i=1;i<=Q;i++)
		{
			int l,r;
			cin >> l >> r;
			modify(1,l,r);
			ans^=(ll)get()*(i+1);
		}
		cout << ans << "\n";
	}
	
	return 0;
}
```
