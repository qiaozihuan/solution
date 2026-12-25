建议先阅读我的 [FHQ-Treap 学习笔记](https://www.luogu.com.cn/article/spkrzsnn)，可能会有一些帮助。

插入、翻转、维护区间最值都是很简单的，只有这个 ``REVOLVE`` 是没见过的。

其实也不难，~~找一找规律~~，就会发现 ``REVOLVE`` 操作的本质就是将操作区间再分裂成左右两个区间，交换两个区间的位置。

知道了这一点，实现也就不难了。假设操作区间是 $[l,r]$，长度为 $len$，``REVOLVE`` 就是依次合并 $[l,l - 1]$，$[l + len - T + 1,r]$，$[l,l + len - T]$，$[r + 1,n]$。

```cpp
#include<bits/stdc++.h>
#define mid ((l + r) >> 1)
using namespace std;
const int N = 4e6 + 9,INF = 0x3f3f3f;
int n,m;
int a[N]; 
struct node{
	int val;
	int Min;
	int pri;
	int lc,rc;
	int siz;
	int rev_tag,add_tag;
} t[N];
int node_cnt,root;

void push_up(int u){
	t[u].siz = t[t[u].lc].siz + t[t[u].rc].siz + 1;
	t[u].Min = t[u].val;
	if(t[u].lc)
		t[u].Min = min(t[u].Min,t[t[u].lc].Min);
	if(t[u].rc)
		t[u].Min = min(t[u].Min,t[t[u].rc].Min);
}
void make_rev_tag(int u){
	t[u].rev_tag ^= 1;
	swap(t[u].lc,t[u].rc);
}
void make_add_tag(int u,int v){
	t[u].val += v;
	t[u].add_tag += v;
	t[u].Min += v;
} 
void push_down(int u){
	if(t[u].rev_tag){
		make_rev_tag(t[u].lc);
		make_rev_tag(t[u].rc);
		t[u].rev_tag = 0;
	}
	if(t[u].add_tag){
		make_add_tag(t[u].lc,t[u].add_tag);
		make_add_tag(t[u].rc,t[u].add_tag);
		t[u].add_tag = 0;
	}
}

void split(int u,int x,int &L,int &R){//将以u为根的子树分裂成以L,R为根的两棵子树满足左子树所大小为x，
	if(u == 0){
		L = R = 0;
		return;
	}
	push_down(u);
	if(t[t[u].lc].siz < x){
		L = u;
		split(t[u].rc,x - t[t[u].lc].siz - 1,t[u].rc,R);
	}
	else{
		R = u;
		split(t[u].lc,x,L,t[u].lc);
	}
	push_up(u);
}
int merge(int u,int v){//将以u为根的树和以v为根的子树合并并返回合并后的根 
	if(!u || !v)//如果其中一个根为空那么合并后的根就是另一个根 
		return u | v;
	push_down(u);
	push_down(v);
	if(t[u].pri > t[v].pri){//u优先级大于v优先级，则u应为v的父亲（大根堆性质） 
		t[u].rc = merge(t[u].rc,v);//t[t[u].lc].val <= t[u].val <= t[v].val，所以合并t[u].rc和v
		push_up(u);
		return u;
	}
	else{//否则v应为u的父亲 
		t[v].lc = merge(u,t[v].lc);//t[t[v].rc].val >= t[v].val >= t[u].val，所以合并u和t[v].lc 
		push_up(v);
		return v;
	}
}

int new_node(int x){
	t[++node_cnt] = (node){
						x,
						x,
						rand() * rand(),
						0,0,
						1,
						0,0
	};
	return node_cnt;
}

int build(int l,int r){
	if(l == r)
		return new_node(a[l]);
	int u = merge(build(l,mid),build(mid + 1,r));
	return u;
}
void Insert(int pos,int tot){
	int u,v;
	split(root,pos,u,v);
	for(int i = 1;i <= tot;i++)
		cin >> a[i];
	root = merge(merge(u,build(1,tot)),v);
}
void Delete(int l,int r){
	int u,v,w;
	split(root,r,u,w);
	split(u,l - 1,u,v);
	root = merge(u,w);
}
void Modify(int l,int r,int k){
	int u,v,w;
	split(root,r,u,w);
	split(u,l - 1,u,v);
	make_add_tag(v,k);
	root = merge(merge(u,v),w);
}
void Reverse(int l,int r){
	int u,v,w;
	split(root,r,u,w);
	split(u,l - 1,u,v);
	make_rev_tag(v);
	root = merge(merge(u,v),w);
}
void Revolve(int l,int r,int k){
	int u,v1,v2,w;
	split(root,r,u,w);
	split(u,l - 1,u,v1);
	split(v1,(r - l + 1) - k,v1,v2);
	root = merge(merge(u,merge(v2,v1)),w);
}

int query_Min(int l,int r){
	int u,v,w;
	split(root,r,u,w);
	split(u,l - 1,u,v);
	int ret = t[v].Min;
	root = merge(merge(u,v),w);
	return ret;
}

signed main(){
	srand(time(0));
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	cin >> n;
	for(int i = 1;i <= n;i++)
		cin >> a[i];
	root = merge(root,build(1,n));
	cin >> m;
	while(m--){
		string op;
		int l,r,v;
		cin >> op;
		if(op == "ADD"){
			cin >> l >> r >> v;
			Modify(l,r,v);
		}
		else if(op == "REVERSE"){
			cin >> l >> r;
			Reverse(l,r);
		}
		else if(op == "REVOLVE"){
			cin >> l >> r >> v;
			v %= (r - l + 1);
			Revolve(l,r,v);
		}
		else if(op == "INSERT"){
			cin >> l;
			Insert(l,1);
		}
		else if(op == "DELETE"){
			cin >> l;
			Delete(l,l);
		}
		else if(op == "MIN"){
			cin >> l >> r;
			cout << query_Min(l,r) << '\n';
		}
	}
	return 0;
}
```
