## 题意简述

- 给定长度为 $m$ 的字符串 $S \in \{\texttt {R}, \texttt{U}, \texttt {?}\}^m$，$\texttt{?}$ 可任填为 $\texttt R$ 或 $\texttt U$。
- 平面上有 $n$ 个带权点 $(x_i, y_i, c_i)$，一条路径从原点出发，第 $k$ 步的方向必须与 $S_k$ 一致。
- 路径经过点 $(x,y)$ 当且仅当恰好走 $x+y$ 步且向右 $x$ 步，贡献为所有被经过点的权值和。
- $n, m \le 3 \times 10^5$，求最大贡献。

## 思路

下文默认 $S$ 为题面中字符串，$pre_i$ 表示 $S$ 中 $\texttt{R}$ 的前缀和，$cnt_i$ 为 $S$ 中 $\texttt{?}$ 的前缀和。

到达一个点 $(x,y)$ 时，只关心路径中 $\texttt{R}$ 和 $\texttt{U}$ 各走了多少步，而不关心具体经过的顺序。

根据这个观察，一个最朴素的想法是设 $f_{i,j}$ 表示字符串前 $i$ 位，选了 $j$ 个 $\texttt{?}$ 作为 $\texttt{R}$ 的最大贡献，转移是简单的，但不足以通过。

观察到走到点 $(x,y)$ 必然走了 $x+y$ 步，向右移动了 $x$ 步，那么每个点只可能在 $S$ 的长度为 $x+y$ 位置被选到。那么就有 $pre_{x+y} \leq x$，$cnt_{x+y} \geq x-pre_{x+y}$，否则这个点就没有用。那么走到点 $(x,y)$ 需要作为 $\texttt{R}$，$\texttt{U}$ 的 $\texttt{?}$ 就分别有 $x-pre_{x+y}$，$cnt_{x+y}-(x-pre_{x+y})$ 个，分别记做 $v_1$，$v_2$。

把 $v_1$，$v_2$，$c$ 这些信息挂在 $S_{x+y}$ 上，设 $dp_{i,j}$ 为当前总共选了 $i$ 个 $\texttt{?}$ 作为 $\texttt{R}$，$j$ 个 $\texttt{?}$ 作为 $\texttt{U}$，那么转移就是从前往后处理，有 $dp_{v_1,v_2}=\max\limits_{0\leq k\leq v_1,\,0\leq t\leq v_2} dp_{k,t} + c$，最终答案就是 $\max\limits_{0\leq i\leq m,\,0\leq j\leq m} dp_{i,j}$。用树套树维护可以做到 $O(n\log ^2m)$，但是会超时，被卡常 [TLE on #26](https://www.luogu.com.cn/record/308224432)。

在上述转移中，一个信息实际上由三元组 $(v_1, v_2, p)$ 刻画，且要求 $p$ 单调不减，本质是三维偏序问题。若能证明 $p$ 这一维在 $v_1,v_2$ 单调不降的前提下不起作用，问题就退化为二维偏序，可以用单 $\log$ 数据结构维护。

由于选出来的点序列要满足 $v_1$，$v_2$ 两个量单调不降，而放进来的每个信息必然满足 $v_1+v_2=cnt_{x+y}$，而 $cnt$ 也是单调不降的，所以天然满足了前缀位置 $p$ 也是递增的（$v_1$，$v_2$ 均相同的就调整至 $p$ 递增），那么 $p$ 这一维就没有用了，也就不用必须从前往后处理了。

对 $v_1$ 做扫描线，$v_1$ 相同的信息按 $v_2$ 从小到大排序，设 $g_i$ 为序列最后一个信息 $v_2=i$ 的最大贡献，转移就是 $g_i=\max\limits_{0 \leq j \leq i}g_j + val$，其中 $i, val$ 是某个信息。每个信息在扫描线中恰好被处理一次，单次树状数组操作为 $O(\log m)$，总时间复杂度 $O(n\log m)$，可以通过。

## 代码

以下为卡常失败的过渡版本，仅供参考。此版本中 $G_p$ 存储挂在字符串位置 $p$ 上的所有点信息 $(v_1, v_2, c)$，按 $p$ 从小到大扫描。

:::info[初步双 log 思路]
```cpp
#include <bits/stdc++.h>
using namespace std;

typedef long long ll;

const int MAXN=3e5+5;

int n,m,pre[MAXN],cnt[MAXN];

string s;

struct BIT{
	int tot,rt[MAXN],ls[MAXN<<6],rs[MAXN<<6];
	ll mx[MAXN<<6];
	inline void push_up(int id){
		mx[id]=max(mx[ls[id]],mx[rs[id]]);
	}
	inline void update(int &id,int l,int r,int pos,ll val){
		if (!id) id=++tot;
		if (l==r){
			mx[id]=max(mx[id],val);
			return;
		}
		int mid=(l+r)>>1;
		if (pos<=mid) update(ls[id],l,mid,pos,val);
		else update(rs[id],mid+1,r,pos,val);
		push_up(id);
		return;
	}
	inline ll query(int id,int l,int r,int x,int y){
		if (!id) return 0;
		if (x<=l&&r<=y) return mx[id];
		int mid=(l+r)>>1;
		ll res=0;
		if (x<=mid) res=max(res,query(ls[id],l,mid,x,y));
		if (mid+1<=y) res=max(res,query(rs[id],mid+1,r,x,y));
		return res;
	}
	inline void upd(int v1,int v2,ll val){
		for (int i=v1+1;i<=m+1;i+=(i&-i)) update(rt[i],1,m+1,v2+1,val);
		return;
	}
	inline ll qry(int v1,int v2){
		ll res=0;
		for (int i=v1+1;i>=1;i-=(i&-i)) res=max(res,query(rt[i],1,m+1,1,v2+1));
		return res;
	}
}bit;

struct Data{
	int v1,v2,val;
};

vector <Data> G[MAXN];

inline void prework(){
	scanf("%d%d",&m,&n);
	cin>>s;
	for (int i=1;i<=m;i++) pre[i]=pre[i-1]+(s[i-1]=='R'),cnt[i]=cnt[i-1]+(s[i-1]=='?');
	for (int i=1,a,b,c;i<=n;i++){
		scanf("%d%d%d",&a,&b,&c);
		if (pre[a+b]>a||cnt[a+b]<a-pre[a+b]) continue;
		G[a+b].push_back({a-pre[a+b],cnt[a+b]-(a-pre[a+b]),c});
	}
	return;
}

inline void solve(){
	for (int i=1;i<=m;i++) for (int j=0;j<(int)G[i].size();j++){
		ll res=bit.qry(G[i][j].v1,G[i][j].v2)+G[i][j].val;
		bit.upd(G[i][j].v1,G[i][j].v2,res);
	}
	printf("%lld\n",bit.qry(m,m));
	return;
}

int main(){
	prework();
	solve();
	return 0;
}
```
:::

以下为正解。此版本中 $G_{v_1}$ 存储所有 $v_1$ 相同的点信息 $(v_2, c)$，扫描线改为对 $v_1$ 枚举；由于 $v_1$ 可以为 $0$，遍历范围是 $0$ 到 $m$。代码中的 $mx$ 数组即正文中的 $g$。

:::success[正解]
```cpp
#include <bits/stdc++.h>
#define lson (id<<1)
#define rson (id<<1)|1
using namespace std;

typedef long long ll;

const int MAXN=3e5+5;

int n,m,pre[MAXN],cnt[MAXN];

ll mx[MAXN<<2];

string s;

struct Data{
	int v2,val;
	bool operator <(const Data &tmp) const{
		return v2<tmp.v2;
	}
};

vector <Data> G[MAXN];

inline int read(){
    int num=0,op=1;
    char c=getchar();
    while (c<'0'||c>'9'){
        if (c=='-') op=-1;
        c=getchar();
    }
    while (c>='0'&&c<='9'){
        num=(num<<3)+(num<<1)+(c-'0');
        c=getchar();
    }
    return num*op;
}

inline void push_up(int id){
	mx[id]=max(mx[lson],mx[rson]);
    return;
}

inline void update(int id,int l,int r,int pos,ll val){
	if (l==r){
		mx[id]=max(mx[id],val);
		return;
	}
	int mid=(l+r)>>1;
	if (pos<=mid) update(lson,l,mid,pos,val);
	else update(rson,mid+1,r,pos,val);
	push_up(id);
	return;
}
	
inline ll query(int id,int l,int r,int x,int y){
	if (x<=l&&r<=y) return mx[id];
	int mid=(l+r)>>1;
	ll res=0;
	if (x<=mid) res=max(res,query(lson,l,mid,x,y));
	if (mid+1<=y) res=max(res,query(rson,mid+1,r,x,y));
	return res;
}

inline void prework(){
    m=read(),n=read();
	cin>>s;
	for (int i=1;i<=m;i++) pre[i]=pre[i-1]+(s[i-1]=='R'),cnt[i]=cnt[i-1]+(s[i-1]=='?');
	for (int i=1,a,b,c;i<=n;i++){
        a=read(),b=read(),c=read();
		if (pre[a+b]>a||cnt[a+b]<a-pre[a+b]) continue;
		G[a-pre[a+b]].push_back({cnt[a+b]-(a-pre[a+b]),c});
	}
	return;
}

inline void solve(){
	for (int i=0;i<=m;i++){
		stable_sort(G[i].begin(),G[i].end());
		for (int j=0;j<(int)G[i].size();j++){
			ll res=query(1,1,m+1,1,G[i][j].v2+1);
			update(1,1,m+1,G[i][j].v2+1,res+G[i][j].val);
		}
	} 
	printf("%lld\n",mx[1]);
	return;
}

int main(){
	prework();
	solve();
	return 0;
}
```
:::
