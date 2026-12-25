这是一道明显的三维偏序，偏序关系如下：

1. $\text{Red}_v\le\text{Red}_u$

2. $\text{Blue}_v\le\text{Blue}_u$

3. $\text{dfn}_u<\text{dfn}_v\le\text{dfn}_u+\text{size}_u-1$

对点按红、蓝升序，dfn 降序排序后，很明显可以使用树套树（树状数组套线段树）维护后两维，但是朴素的树套树空间太大，无法通过。

考虑优化，给树上每个节点再多维护出 idx 和 cnt，在修改 x 位置时如果要新建节点，那么就把 idx 设为 x，并把 cnt 设为 1，然后立即返回，不继续向下走，以后的修改和查询注意一下 idx 位置的值就可以了，这样就做到了每次只开一个点。这样总共只需要不到 $5\times10^6$ 个节点。

线段树部分代码：

```cpp
void update(int &i,int l,int r,int x){
	if (i==0){
		i=++cnt;
		tr[i].idx=x;
		tr[i].cnt=tr[i].sum=1;
		return;
	}
	tr[i].sum++;
	if (tr[i].idx==x){
		tr[i].cnt++;
		return;
	}
	if (l==r) return;
	int mid=(l+r)>>1;
	if (mid>=x) update(tr[i].ls,l,mid,x);
	else update(tr[i].rs,mid+1,r,x);
}

int query(int i,int l,int r,int ql,int qr){
	if (i==0) return 0;
	if (l>=ql and r<=qr) return tr[i].sum;
	int mid=(l+r)>>1,ans=0;
	if (ql<=tr[i].idx and tr[i].idx<=qr) ans=tr[i].cnt;
	if (mid>=ql) ans+=query(tr[i].ls,l,mid,ql,qr);
	if (mid+1<=qr) ans+=query(tr[i].rs,mid+1,r,ql,qr);
	return ans;
}
```

但是这样仍然有两个点 MLE，但是超的不多，考虑如何继续卡，首先把不同时用到的数组复用（拿 dfn 数组离散化），并删除存根节点的数组，提前把根节点开出来，前 n 个点就是根节点，然后发现线段树节点存的数不会占满 32 位，可以把 5 个 int 压到一个 int128 内。

附赠一份自己写的位域（用法很清楚了）：

```cpp
typedef __int128 i128;
typedef __uint128_t u128;

const u128 one=1,neg1=-1;

struct Bit128{
	u128 a;
	inline void set(int pos,int len,int v){
		a&=(neg1^(((one<<len)-1)<<pos));
		a|=u128(v)<<pos;
	}
	inline int get(int pos,int len){
		return (a>>pos)&((one<<len)-1);
	}
	inline void add(int pos,int v){
		a+=u128(v)<<pos;
	}
};
```

把那五个变量在位域内安排一下位置就行了。

接下来再卡卡常，减少一些函数调用就可以在不用快读快写的情况下过掉这道题了。

数据结构的力量是无穷的！

~~不加快读的[记录](https://www.luogu.com.cn/record/200263845)，时空都极限通过，喜提最劣解（~~

完整代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
typedef __int128 i128;
typedef __uint128_t u128;

const u128 one=1,neg1=-1;

// var pos len
// ls:0 25
// rs:26 25
// idx:51 18
// sum:69 30
// cnt:99 30

//struct Node{
//	int ls,rs,idx,sum,cnt;
//};

struct A{
	int a,b,id;
};

int n,m,cnt,tot,dcnt;
int ans[200001],dfn[200001],siz[200001];
vector<int> e[200001];
A a[200001];
Bit128 tr[5000000];

inline bool cmp(A a,A b){
    if (a.a==b.a){
        if (a.b==b.b){
            return dfn[a.id]>dfn[b.id];
        }else{
            return a.b<b.b;
        }
    }else{
        return a.a<b.a;
    }
}

int update(int i,int l,int r,int x){
	if (i==0){
		i=++cnt;
		tr[i].add(51,x);
		tr[i].add(69,1);
		tr[i].add(99,1);
		return i;
	}
	tr[i].add(69,1);
	if (tr[i].get(51,18)==x){
		tr[i].add(99,1);
		return i;
	}
	if (l==r) return i;
	int mid=(l+r)>>1;
	if (mid>=x) tr[i].set(0,25,update(tr[i].get(0,25),l,mid,x));
	else tr[i].set(26,25,update(tr[i].get(26,25),mid+1,r,x));
	return i;
}

int query(int i,int l,int r,int ql,int qr){
	if (i==0) return 0;
	if (l>=ql and r<=qr) return tr[i].get(69,30);
	int mid=(l+r)>>1,ans=0,idx=tr[i].get(51,18);
	if (ql<=idx and idx<=qr) ans=tr[i].get(99,30);
	if (mid>=ql) ans+=query(tr[i].get(0,25),l,mid,ql,qr);
	if (mid+1<=qr) ans+=query(tr[i].get(26,25),mid+1,r,ql,qr);
	return ans;
}

inline void add(int x,int y){
	for (;x<=tot;x+=x&-x){
		update(x,1,n,y);
	}
}

inline int query(int x,int l,int r){
	int ans=0;
	for (;x;x&=x-1) ans+=query(x,1,n,l,r);
	return ans;
}

void dfs(int u,int fa){
	dfn[u]=++dcnt;
	siz[u]=1;
	for (auto i:e[u]){
		if (i!=fa){
			dfs(i,u);
			siz[u]+=siz[i];
		}
	}
}

int main(){
	ios::sync_with_stdio(false);
	cin.tie(nullptr);
	cout.tie(nullptr);
	cin>>n;
	for (int i=1;i<n;i++){
		int u,v;
		cin>>u>>v;
		e[u].push_back(v);
		e[v].push_back(u);
	}
	for (int i=1;i<=n;i++){
	    cin>>a[i].a>>a[i].b;
		a[i].id=i;
		dfn[++tot]=a[i].b;
	}
	sort(dfn+1,dfn+tot+1);
	tot=unique(dfn+1,dfn+tot+1)-dfn-1;
	for (int i=1;i<=n;i++) a[i].b=lower_bound(dfn+1,dfn+tot+1,a[i].b)-dfn;
	dfs(1,0);
	stable_sort(a+1,a+n+1,cmp);
	cnt=tot;
	for (int i=1;i<=n;i++){
		int u=a[i].id;
		ans[u]=query(a[i].b,dfn[u],dfn[u]+siz[u]-1);
		add(a[i].b,dfn[u]);
	}
	for (int i=1;i<=n;i++) if (ans[i]) cout<<ans[i]<<"\n";
	return 0;
}
```

代码里的位域被我吃了。
