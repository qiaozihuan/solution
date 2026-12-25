upd on 2025.1.18：修正一处笔误。

[CF19D](https://www.luogu.com.cn/problem/CF19D) 可能会对本题有启发但不多。

本题如果真的维护一个平面的话会很恶心，但是看到 $y_i \leq x_i$，其实本题可以转化成如下问题。

维护 $n$ 个区间，支持修改一个区间、查询所有 $[l,r]$ 的子区间中长度的最小者减 $1$。

## 正解：

维护 $n$ 个 multiset，第 $x$ 个 multiset 表示以 $x$ 为右端点的区间中所有左端点的值，这使得我们可以方便地插入区间、删除区间、查询以 $x$ 为右端点的区间中左端点的最大值，方便接下来在线段树上的更新。

线段树上，对于每个叶节点，设其对应的下标为 $i$，我们维护以 $i$ 为右端点的区间中左端点的最大值以及最短区间长度，其余节点则维护对应区间所有右端点上述信息的最值。

那么如何查询呢？

### 查询方法：

找到首个存在合法区间（$[l,r]$ 子区间）的右端点 $x_0$，那么 $x_0$ 到 $r$ 这所有右端点的最短区间的最小值就是答案。

但如果这些右端点对应的左端点有不合法的情况也没关系，因为它们肯定不会比该右端点的合法区间更优。

---

以下是 AC code：

```cpp
#include<bits/stdc++.h>
#define mid ((l + r) >> 1)
#define lchild (root << 1)
#define rchild ((root << 1) + 1)
#define x first
#define y second
using namespace std;
const int N = 5e5 + 9,INF = 1e9;
int n,q,ans;
pair<int,int> p[N];
multiset<int> s[N];
bool in_range(int l,int r,int L,int R){
	return L <= l && r <= R;
}
bool out_range(int l,int r,int L,int R){
	return l > R || r < L;
}
struct SGT{
	struct node{
		int Max;//对于叶节点，当前节点对应x的所有点中y的最大值 
		int Min;//对于叶节点，当前节点对应x的所有点中x - y的最小值（显然为x - Max） 
	} t[N << 2];
	void push_up(int root){
		t[root].Max = max(t[lchild].Max,t[rchild].Max);
		t[root].Min = min(t[lchild].Min,t[rchild].Min);
	}
	void build(int root,int l,int r){
		if(l == r){
			if(!s[l].size()){
				t[root].Max = -INF;
				t[root].Min = INF;
			}
			else{
				t[root].Max = *s[l].rbegin();
				t[root].Min = l - t[root].Max;
			}
			return;
		}
		build(lchild,l,mid);
		build(rchild,mid + 1,r);
		push_up(root);
	}
	void update(int root,int l,int r,int pos){
		if(l == r){
			if(!s[l].size()){
				t[root].Max = -INF;
				t[root].Min = INF;
			}
			else{
				t[root].Max = *s[l].rbegin();
				t[root].Min = l - t[root].Max;
			}
			return;
		}
		if(pos <= mid)
			update(lchild,l,mid,pos);
		else
			update(rchild,mid + 1,r,pos);
		push_up(root);
	}
	int query(int root,int l,int r,int L,int R){//回答询问 
		if(out_range(l,r,L,R))
			return INF;
		if(in_range(l,r,L,R))
			return t[root].Min;
		return min(query(lchild,l,mid,L,R),query(rchild,mid + 1,r,L,R));
	}
	int query2(int root,int l,int r,int L,int R,int v){//在区间[L,R]中找到第一个Max >= v的下标 
		if(out_range(l,r,L,R) || t[root].Max < v)//该区间内没有
			return -1;
		if(l == r)//找到下标
			return l;
		int ret = query2(lchild,l,mid,L,R,v);
		if(ret == -1)//左区间没有，进入右区间查找
			return query2(rchild,mid + 1,r,L,R,v);
		return ret;
	}
} sgt;
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	cin >> n >> q;
	for(int i = 1;i <= n;i++){
		cin >> p[i].x >> p[i].y;
		s[p[i].x].insert(p[i].y);
	}
	sgt.build(1,1,n);
	while(q--){
		string op;
		cin >> op;
		if(op == "U"){
			int i;
			cin >> i;
			i ^= ans;
			s[p[i].x].erase(s[p[i].x].find(p[i].y));
			sgt.update(1,1,n,p[i].x);
			cin >> p[i].x >> p[i].y;
			p[i].x ^= ans;p[i].y ^= ans;
			s[p[i].x].insert(p[i].y);
			sgt.update(1,1,n,p[i].x);
		}
		else{
			int l,r;
			cin >> l >> r;
			l ^= ans;r ^= ans;
			int tmp = sgt.query2(1,1,n,l,r,l);
			if(tmp == -1)
				ans = 0;
			else
				ans = sgt.query(1,1,n,tmp,r);
			cout << ans << '\n';
		}
	}
	return 0;
}
```
