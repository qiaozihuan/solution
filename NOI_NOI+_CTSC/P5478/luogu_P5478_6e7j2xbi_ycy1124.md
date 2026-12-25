### 思路
看到树上路径前 k 大，我们首先会有两个思路。

第一种是树上主席树，第二种是树剖套线段树。第一种的树上主席树带修非常难搞，又因为此题的 $k$ 比较小，我们考虑树剖套线段树。

我们观察一下他的操作，单点修改一个值，将一个值移动到另一个位置。发现都是单点修改，并且只需要支持单点加入或删除一个值就行了。考虑在树上所有的节点开一个 multiset，在所有非叶子节点存子树内前 $k$ 大的值，叶子节点存所有值，每次修改到叶子节点删除然后更新上来就可以了。

最后复杂度是 $O(n\log n^2)$ 的，但是由于带了一个 $k$ 和 multiset 的常数所以有点卡常。被卡了可以把 multiset 换成堆或者 vector 什么的。
### 代码
这里给出的是 multiset 的实现。
```cpp
#include<bits/stdc++.h>
#define ls(p) (p << 1)
#define rs(p) (p << 1 | 1)
#define mid (tr[p].l + tr[p].r >> 1)

using namespace std;

char buf[1<<23],*p1=buf,*p2=buf,obuf[1<<23],*O=obuf;

__inline__ int read() {
    int X=0;
    char ch=(p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++);
    while(!(ch>='0'&&ch<='9'))
        ch=(p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++);
    while(ch>='0'&&ch<='9') 
        X=X*10+(ch^48),ch=(p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++);
    return X;
}

__inline__ void write(int X){
    if(X>9)
        write(X/10);
    ((O==obuf+(1<<21))&&(fwrite(obuf,1,O-obuf,stdout),O=obuf)),*O++=(X%10)^48;
}

struct Flush{
    ~Flush(){fwrite(obuf,1,O-obuf,stdout);}
}_;

const int N = 4e4 + 5, inf = - (1e9 + 7);

int n, m, K, q, idx, dfn[N], top[N], sz[N], dep[N], son[N], fa[N], w[N], x[N];

struct Node {
	int l, r;
	multiset <int> s;
} tr[N << 2];

vector <int> a[N];

void dfs(int p) {
	sz[p] = 1;
	dep[p] = dep[fa[p]] + 1;
	
	for(auto it : a[p]) {
		if(it == fa[p])
			continue;
		
		fa[it] = p;
		dfs(it);
		sz[p] += sz[it];
		
		if(sz[it] > sz[son[p]])
			son[p] = it;
	}
}

void Build(int p, int l, int r) {
	tr[p].l = l, tr[p].r = r;
	tr[p].s.insert(inf);
	
	if(tr[p].l == tr[p].r)
		return;
	
	Build(ls(p), l, mid);
	Build(rs(p), mid + 1, r);
}

void dfs1(int p) {
	dfn[p] = ++ idx;
	
	if(son[fa[p]] == p)
		top[p] = top[fa[p]];
	else
		top[p] = p;
		
	if(son[p])
		dfs1(son[p]);
	
	for(auto it : a[p]) {
		if(it == son[p] || it == fa[p])
			continue;
			
		dfs1(it);
	}
}

__inline__ void Merge (const multiset <int> &s1, const multiset <int> &s2, multiset <int> &res) {// 树剖没什么好说的，重点说一下合并
	res.clear();
	res.insert(inf);// 给每个节点插个极小值方便操作
	auto it1 = s1.end(), it2 = s2.end();
	it1 --, it2 --;

	for(int i = 1; i <= K; i ++) {
		
		if(*it1 == inf && *it2 == inf)// 没值了退出，否则取大的即可
			return ;
		else if(*it1 < *it2) {
			res.insert(*it2);
			it2 --; 
		}
		else {
			res.insert(*it1);
			it1 --;
		}
	}
	
	return ;
}

void Push_Date(int p, int d, int k) {
	if(tr[p].l == tr[p].r) {
		tr[p].s.insert(k);
		return;
	}
	
	if(d > mid)
		Push_Date(rs(p), d, k);
	else 
		Push_Date(ls(p), d, k);
	
	Merge(tr[ls(p)].s, tr[rs(p)].s, tr[p].s);
}

void Del_Date(int p, int d, int k) {
	if(tr[p].l == tr[p].r) {
		tr[p].s.erase(tr[p].s.lower_bound(k));
		return;
	}
	
	if(d > mid)
		Del_Date(rs(p), d, k);
	else 
		Del_Date(ls(p), d, k);
	
	Merge(tr[ls(p)].s, tr[rs(p)].s, tr[p].s);
}

multiset <int> Query(int p, int l, int r) {
	if(tr[p].l >= l && tr[p].r <= r)
		return tr[p].s;
	
	if(l > mid)
		return Query(rs(p), l, r);
	else if(r <= mid)
		return Query(ls(p), l, r);
	else { multiset <int> res;
		Merge(Query(ls(p), l, r), Query(rs(p), l, r), res);
		return res;
	}	
}

__inline__ void query(int s, int t) {
	multiset <int> res;
	res.insert(inf);
	
	while(top[s] != top[t]) {
		if(dep[top[s]] > dep[top[t]])
			swap(s, t);
		multiset<int> tmp;
		swap(tmp, res);
		Merge(tmp, Query(1, dfn[top[t]], dfn[t]), res);
		t = fa[top[t]];
	}
	multiset<int> tmp;
	swap(res, tmp);
	Merge(tmp, Query(1, min(dfn[s], dfn[t]), max(dfn[s], dfn[t])), res);
	
	res.erase(inf);
	
	if(!res.size()) {
		*O ++ = '-';
		*O ++ = '1';
	}
	else {
		auto it = res.end();
		it --;
		
		while(1) {
			write(*it);
			*O ++ = ' ';
			
			if(it == res.begin())
				break;
				
			it --;
		} 
	}
			
	*O ++ = '\n';
}

int main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0); 
	
	n = read();
	
	for(int i = 1; i < n; i ++) {
		int u = read(), v = read();
		a[u].emplace_back(v);
		a[v].emplace_back(u); 
	}
	
	dfs(1);
	dfs1(1);
	
	m = read();
	
	Build(1, 1, n);
	
	for(int i = 1; i <= m; i ++)
		w[i] = read(), x[i] = read();
	
	q = read(), K = read();
	
	for(int i = 1; i <= m; i ++)
		Push_Date(1, dfn[x[i]], w[i]);
	
	for(int i = 1; i <= q; i ++) {
		int op = read();
		
		if(op == 1) {
			int s = read(), t = read();
			query(s, t); 
		}
		else if(op == 2) {
			int l = read(), r = read();
			Del_Date(1, dfn[x[l]], w[l]);
			x[l] = r;
			Push_Date(1, dfn[x[l]], w[l]);
		}
		else {
			int l = read(), r = read();
			Del_Date(1, dfn[x[l]], w[l]);
			w[l] = r;
			Push_Date(1, dfn[x[l]], w[l]);
		}
	}
	return 0;
}
```
