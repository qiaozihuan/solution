对数据结构的爱。

先观察性质。操作完后队头一定为最大值，且其他前缀最大值一定不在队中。

我们将所有非前缀最大值的数取出来，记为数列 $b$，设其长度为 $k$。对于任意 $1\le i<k$（其中 $k$ 指 $b$ 的长度），$b_i$ 会从队尾压入队列，随后当且仅当 $b_{i+1}>b_i$ 时会被弹出。$b_k$ 一定会从队尾压入队列。

因此答案为 $2+\sum\limits_{i=1}^{k-1}[b_i\ge b_{i+1}]$。注意特判 $k=0$ 时答案为 $1$。

因此我们需要快速判断一个数是否是区间前缀最大值。定义 $g_i$ 为 $i$ 左侧最靠近 $i$ 的满足 $a_{g_i}\ge a_i$ 的位置（若不存在，则 $g_i=0$），则 $a_i$ 不是区间 $[l,r]$ 的前缀最大值当且仅当 $g_i\ge l$。我们可以通过单调栈预处理出 $g_i$。

由于判断某个数是否是区间前缀最大值依赖左端点，因此考虑离线处理。从右往左移动询问区间左端点 $l$，每次移动后，所有满足 $g_i=l$ 的位置 $i$ 都会从前缀最大值变成非前缀最大值。于是我们预处理出满足 $g_i=l$ 的所有 $i$，在移动时将其加入 $b$ 即可。

那么我们需要一个支持判断是否为空、单点插入和查询相邻逆序对数的数据结构。我选择的是线段树。单点插入即将该点 $i$ 由 $0$ 修改为 $a_i$，非常简单；且只需记录下区间内已经插入的第一个数和最后一个数即可实现相邻逆序对数的合并，很好实现。

时间复杂度 $O((n+q)\log n)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define pii pair<int,int>

const int N=5e5+5;
int a[N],g[N];
int n,q;
int ans[N];

vector<int> st;
vector<int> ve[N];
vector<pii> qr[N];
struct node{
	int fs,lst,cnt;
	node(){}
	node(int fs,int lst,int cnt)
		: fs(fs),lst(lst),cnt(cnt) {}
	node operator+(const node& b){
		if(this->fs==0) return b;
		if(b.fs==0) return *this;
		return node(this->fs,b.lst,this->cnt+b.cnt+(b.fs<=this->lst?1:0));
	}
}p[4*N];

struct segtree{
	#define ls 2*x
	#define rs 2*x+1
	#define mid (l+r)/2
	void push_up(int x){p[x]=p[ls]+p[rs];}
	void update(int x,int l,int r,int s,int k){
		if(l>s || r<s) return ;
		if(l==r){
			p[x]=node(k,k,0);
			return ;
		}
		update(ls,l,mid,s,k);
		update(rs,mid+1,r,s,k);
		push_up(x);
	}
	node query(int x,int l,int r,int L,int R){
		if(l>R || r<L) return node(0,0,0);
		if(L<=l && r<=R) return p[x];
		return query(ls,l,mid,L,R)+query(rs,mid+1,r,L,R);
	}
}t;

int main(){
	ios::sync_with_stdio(false);cin.tie(0);
	cin>>n>>q;
	for(int i=1; i<=n; i++) cin>>a[i];
	for(int i=1; i<=n; i++){
		while(!st.empty() && a[st.back()]<a[i]) st.pop_back();
		g[i]=st.empty()?0:st.back();
		ve[g[i]].push_back(i);
		st.push_back(i);
	}
	for(int i=1; i<=q; i++){
		int l,r;cin>>l>>r;
		qr[l].push_back({r,i});
	}
	for(int l=n; l>=1; l--){
		for(int pos : ve[l]) t.update(1,1,n,pos,a[pos]);
		for(pii pi : qr[l]){
			int r=pi.first,id=pi.second;
			node res=t.query(1,1,n,l,r);
			if(!res.fs) ans[id]=1;
			else ans[id]=res.cnt+2;
		}
	}
	for(int i=1; i<=q; i++) cout<<ans[i]<<"\n";
	return 0;
}
```
