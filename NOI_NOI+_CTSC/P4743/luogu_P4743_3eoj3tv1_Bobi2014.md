这是一道~~可癌的毒瘤~~题。

### 前置知识

- [fhq-treap](https://oi.wiki/ds/treap/)

### 思路

考虑直接使用大力平衡树，每个节点直接大力维护每种数值的和，接下来具体讲一下每种操作如何用分裂和合并解决：

- 插入，将树按照 $x$ 分裂成 $a$ 和 $b$，然后将 $a$ 和新节点合并，再和 $b$ 合并。
- 删除，将树按照 $x - 1$ 分裂成 $a$ 和 $b$，再将 $b$ 按照 $1$ 分成 $b$ 和 $c$，最后将 $a$ 和 $c$ 合并，因为这题保证为大小为 $1$ 的只有一个，即不可能一个位置上有两个值，所以不需要合并 $b$ 的左右儿子。
- 查询节点总数，直接返回根节点大小即可。
- 查询 $[l,r]$ 的每种值的和，先按照 $l - 1$ 分裂成 $a$ 和 $b$，再将 $b$ 按照 $r - l + 1$ 分裂成 $b$ 和 $c$，取出 $b$ 的答案，然后再将 $a$ 和 $b$ 合并，再与 $c$ 合并。

如果还有不懂的可以看代码，代码和解释中使用的变量名称都是一样的。

### Code

```cpp
#include<bits/stdc++.h>
#define N 100005
#define M 205
using namespace std;
int n,m,Q,dat[M];
namespace Treap{
	struct node{
		int l,r,val[M],rnd,siz,sum[M];
	} tri[N];
	int root,tot;
	int new_node(){
		tot ++;
		for(int i = 1;i <= m;i ++){
			tri[tot].val[i] = tri[tot].sum[i] = dat[i];
		}
		tri[tot].rnd = rand();
		tri[tot].siz = 1;
		tri[tot].l = tri[tot].r = 0;
		return tot;
	}
	void pushup(int p){
		tri[p].siz = tri[tri[p].l].siz + tri[tri[p].r].siz + 1;
		for(int i = 1;i <= m;i ++){
			tri[p].sum[i] = tri[tri[p].l].sum[i] + tri[tri[p].r].sum[i] + tri[p].val[i];
		}
	}
	void split(int p,int k,int &x,int &y){
		if(p == 0){
			x = y = 0;
			return;
		}
		if(tri[tri[p].l].siz >= k){
			y = p;
			split(tri[p].l,k,x,tri[p].l);
		}else{
			x = p;
			split(tri[p].r,k - tri[tri[p].l].siz - 1,tri[p].r,y);
		}
		pushup(p);
	}
	int merge(int x,int y){
		if(x == 0 or y == 0){
			return x + y;
		}
		if(tri[x].rnd < tri[y].rnd){
			tri[x].r = merge(tri[x].r,y);
			pushup(x);
			return x;
		}else{
			tri[y].l = merge(x,tri[y].l);
			pushup(y);
			return y;
		}
	}
	void add(){
		root = merge(root,new_node());
	}
	void insert(int pos){
		int a,b;
		split(root,pos,a,b);
		root = merge(merge(a,new_node()),b);
	}
	void del(int pos){
		int a,b,c;
		split(root,pos - 1,a,b);
		split(b,1,b,c);
		root = merge(a,c);
	}
	int query_siz(){
		return tri[root].siz;
	}
	void query_sum(int l,int r){
		int a,b,c;
		split(root,l - 1,a,b);
		split(b,r - l + 1,b,c);
		for(int i = 1;i <= m;i ++){
			dat[i] = tri[b].sum[i];
		}
		root = merge(merge(a,b),c);
	}
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin >> n >> m;
	for(int i = 1;i <= n;i ++){
		int k;
		cin >> k;
		for(int j = 1;j <= m;j ++){
			dat[j] = 0;
		}
		while(k --){
			int x,y;
			cin >> x >> y;
			x ++;
			dat[x] = y;
		}
		Treap::add();
	}
	cin >> Q;
	while(Q --){
		string opt;
		cin >> opt;
		if(opt == "I"){
			int x,k;
			cin >> x >> k;
			for(int j = 1;j <= m;j ++){
				dat[j] = 0;
			}
			while(k --){
				int x,y;
				cin >> x >> y;
				x ++;
				dat[x] = y;
			}
			Treap::insert(x);
		}else if(opt == "D"){
			int x;
			cin >> x;
			Treap::del(x);
		}else if(opt == "QA"){
			cout << Treap::query_siz() << "\n";
		}else{
			int l,r;
			cin >> l >> r;
			Treap::query_sum(l,r);
			for(int i = 1;i <= m;i ++){
				cout << dat[i] << " ";
			}
			cout << "\n";
		}
	}
	cout << "end";
	return 0;
}
```
