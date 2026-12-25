# 题目大意
有 $n$ 个队列，初始时均为空，接下来进行$q$ 次操作：
- `1 l r c k` 表示在 $[l,r]$ 中的所有队列加入 $k$ 个 $c$。
- `2 l r k` 表示将 $[l,r]$ 中的所有队列前 $k$ 个元素弹出，**$k$ 可能大于队列大小**。
- `3 a b` 表示查询第 $a$ 个队列的第 $b$ 个数，**$b$ 可能大于队列大小**。

数据范围：$1 \le n,m,q \le 2.5 \times 10^5$，$1 \le b,k \le 10^{15}$。

# 分析
我们可以维护每个队列弹出过多少元素 $d_i$，将所有查询中的 $b$ 加上 $d_a$，这样就可以只看操作 $1$ 和操作 $3$。

那么如何维护 $d_i$ 呢？我们发现 $d_i$ 等于队列加入过的总元素数减去当前元素数，而加入过的总元素数可以用线段树 lazy_tag 轻易求得，我们只需思考如何维护当前每个队列有多少元素。

注意到操作 $2$ 相当于区间减小 $k$ 然后与 $0$ 取最大值。我们可以将 lazy_tag 修改为 $(tag_a,tag_b)$，表示先加上 $tag_a$，再与 $tag_b$ 取最大，即现在序列对应的值为 $\max(a_i+tag_a,tag_b)$，那么再加上 $k$ 就是 $\max(a_i+tag_a+k,tag_b+k)$，直接将 $tag_a$ 与 $tag_b$ 加 $k$。

减去 $k$ 就是 $\max(\max(a_i+tag_a-k,tag_b-k),0) = \max(a_i+tag_a-k,\max(tag_b-k,0))$，将 $tag_a$ 减 $k$，$tag_b$ 修改为 $\max(tag_b-k,0)$。

现在我们只需解决操作 $1$ 和操作 $3$ 的问题。考虑离线 $+$ 扫描线，从 $1$ 到 $n$ 每个节点依次扫过去，用线段树维护时间维，查询时通过线段树二分找到目标是被加入的时间 $t$，额外记录 $col_i$ 表示在时间 $i$ 加入的元素值，答案即为 $col_t$。

注意，如果 $b$ 大于队列大小那么不要把它离线下来去在线段树上查找，直接将 $0$ 记录为当前答案。

总复杂度 $O(q\log{n}+n\log{q})$。

# AC 代码
```cpp
#include<bits/stdc++.h>
#define mid ((nl+nr)>>1)
using namespace std;
const int N = 250010;
struct Tag{long long a,b;};
struct seg_tree{
	long long tree[N*4];
	Tag tag[N*4];
	void build(int idx,int nl,int nr){
		tag[idx] = {0,0};
		if(nl==nr) return;
		build(idx*2,nl,mid);
		build(idx*2+1,mid+1,nr);
	}
	void pushdown(int idx){
		tree[idx*2] = max(tree[idx*2]+tag[idx].a,tag[idx].b);
		tag[idx*2].a += tag[idx].a;
		tag[idx*2].b = max(tag[idx*2].b+tag[idx].a,tag[idx].b);
		
		tree[idx*2+1] = max(tree[idx*2+1]+tag[idx].a,tag[idx].b);
		tag[idx*2+1].a += tag[idx].a;
		tag[idx*2+1].b = max(tag[idx*2+1].b+tag[idx].a,tag[idx].b);
		
		tag[idx].a = tag[idx].b = 0;
	}
	void add(int idx,int nl,int nr,int l,int r,long long c){
		if(l<=nl&&nr<=r){
			tree[idx] = max(tree[idx]+c,0ll);
			tag[idx].a += c;
			tag[idx].b = max(tag[idx].b+c,0ll);
			return;
		}
		pushdown(idx);
		if(l<=mid) add(idx*2,nl,mid,l,r,c);
		if(r>mid) add(idx*2+1,mid+1,nr,l,r,c);
	}
	long long query(int idx,int nl,int nr,int pos){
		if(nl==nr){
			return tree[idx];
		}
		pushdown(idx);
		if(pos<=mid) return query(idx*2,nl,mid,pos);
		else return query(idx*2+1,mid+1,nr,pos);
	}
}T1,T2;
//T1维护当前每个队列有多少元素，T2维护每个序列总共有多少元素

int n,m,q;
int col[N];
struct operation{long long k;int t;};
vector<operation> op[N];
int q_cnt = 0;
struct query{long long pos;int id;};
vector<query> Q[N];
int ans[N];

struct seg_tree2{
	long long tree[N*4];
	void update(int idx,int nl,int nr,int pos,long long val){
		tree[idx] += val;
		if(nl==nr) return;
		if(pos<=mid) update(idx*2,nl,mid,pos,val);
		else update(idx*2+1,mid+1,nr,pos,val);
	}
	int query(int idx,int nl,int nr,long long num){
		if(nl==nr) return col[nl];
		if(num<=tree[idx*2]) return query(idx*2,nl,mid,num);
		else return query(idx*2+1,mid+1,nr,num-tree[idx*2]);
	}//线段树二分
}T3;

signed main(){
	cin>>n>>m>>q;
	for(int i = 1;i <= q;i++){
		int t,a;long long b,k;
		cin>>t>>a>>b;
		if(t==1){
			cin>>col[i]>>k;
			op[a].push_back({k,i});
			op[b+1].push_back({-k,i});
			T1.add(1,1,n,a,b,k);
			T2.add(1,1,n,a,b,k);
		}
		if(t==2){
			cin>>k;
			T1.add(1,1,n,a,b,-k);
		}
		if(t==3){
			b += T2.query(1,1,n,a)-T1.query(1,1,n,a)//分析中写的d_a;
			if(T2.query(1,1,n,a)<b) ans[++q_cnt] = 0;//特殊情况
			else Q[a].push_back({b,++q_cnt});
		}
	}
	for(int i = 1;i <= n;i++){//扫描线，从1到n扫过去
		for(auto [k,t] : op[i]){
			T3.update(1,1,q,t,k);
		}
		for(auto [pos,id] : Q[i]){
			ans[id] = T3.query(1,1,q,pos);
		}
	}
	for(int i = 1;i <= q_cnt;i++) cout<<ans[i]<<'\n';
	
}
```
