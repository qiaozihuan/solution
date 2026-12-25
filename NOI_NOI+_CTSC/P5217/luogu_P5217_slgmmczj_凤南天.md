这是一道数据结构题。

## 题意

维护一个长度为 $n$ 的字符串 $S$，支持以下操作：

 - $\texttt{I x c}$，在第 $x$ 个字母后面插入一个小写字母 $c$。
 - $\texttt{D x}$，删除第 $x$ 个字母。
 - $\texttt{R x y}$，反转当前文本中的区间 $[x,y]$。
 - $\texttt{T x}$，输出当前文本中第 $x$ 个字母。
 - $\texttt{Q x y}$，输出当前文本中区间 $[x,y]$ 内出现过的字母的种类数。
- $\texttt{P x}$，输出初始文本中第 $x$ 个字母在当前文本中的位置。特别地，若不存在，输出 $0$。

保证字符串中只含有小写字母。

## 思路

不难发现这题的操作 $\texttt I$，$\texttt D$，$\texttt R$，$\texttt T$ 都是经典的[文艺平衡树](https://www.luogu.com.cn/problem/P3391)中的操作，因此我们考虑使用平衡树维护这个序列。平衡树有多种写法，本题解使用的是 [$\texttt{FHQ-Treap}$](https://oi-wiki.org/ds/treap/#%E6%97%A0%E6%97%8B-treap)。

### 核心代码


与正常的文艺平衡树不同，本题树的结点多了 ```fa``` 和 ```b``` 两个变量，其中 ```b``` 是一个 $26$ 位的 ```bitset```，在后续的操作中，这两个变量都会用到。

:::info[代码]
```cpp
struct node{
	int l,r;
	int fa;//记录父节点，在操作 D 中会用到
	char ch;
	int key;
	int size;
	int tag;
	bitset<26> bs;//第 i 位表示第 i 个字母是否在区间内出现过，在操作 Q 中会用到
}tr[N];
int n,m;
int root,idx;
void pushup(int p){
	tr[p].size = tr[ tr[p].l ].size + tr[ tr[p].r ].size + 1;
	bitset<26> b;
	b[tr[p].ch - 'a'] = 1;
	tr[p].bs = (b | tr[ tr[p].l ].bs | tr[ tr[p].r ].bs);// 更新区间字母出现情况
	tr[ tr[p].l ].fa = tr[ tr[p].r ].fa = p;//更新子节点的父节点
	tr[0].fa = 0;//节点 0 没有父节点
}
void pushdown(int p){
	if(tr[p].tag){//下传标记
		swap(tr[p].l,tr[p].r);
		tr[ tr[p].l ].tag ^= 1;
		tr[ tr[p].r ].tag ^= 1;
		tr[p].tag = 0;
	}
}
void split(int p,int k,int &x,int &y){
	if(!p){
		x = y = 0;
		return;
	}
	pushdown(p);
	if(k > tr[ tr[p].l ].size){
		k = k - tr[ tr[p].l ].size - 1;
		x = p;
		split(tr[p].r,k,tr[p].r,y);
	}
	else{
		y = p;
		split(tr[p].l,k,x,tr[p].l);
	}
	pushup(p);
}
int merge(int x,int y){
	if(!x || !y) return x+y;
	if(tr[x].key < tr[y].key){
		pushdown(x);
		tr[x].r = merge(tr[x].r,y);
		pushup(x);
		return x;
	}
	else{
		pushdown(y);
		tr[y].l = merge(x,tr[y].l);
		pushup(y);
		return y;
	}
}
```
:::

### 插入

将平衡树沿 $x$ 分裂，然后插入 $c$，再合并即可。该操作单次时间复杂度为 $\mathcal O(\log n)$。

:::info[代码]
```cpp
int newnode(char ch){
	tr[++idx].size = 1;
	tr[idx].ch = ch;
	tr[idx].bs[ch - 'a'] = 1;
	tr[idx].key = rand();
	return idx;
}
void insert(int a,int c){
	int x,y;
	split(root,a,x,y);
	root = merge(merge(x,newnode(c)),y);
}
```
:::

### 删除

与文艺平衡树中的删除基本相同，将平衡树沿 $x-1$ 和 $x$ 分裂成三个树 $A,B,C$，随后合并 $A,C$ 即可，唯一不同的是要将被删除节点的父节点指向空。该操作单次时间复杂度为 $\mathcal O(\log n)$。

:::info[代码]
```cpp
void del(int a){
	int x,y,z;
	split(root,a,x,z);
	split(x,a-1,x,y);
	tr[y].fa = 0;//将被删除节点的 fa 指向空
	root = merge(x,z);
}
```
:::
### 翻转

与文艺平衡树树中的翻转相同，将平衡树沿 $x-1$ 和 $y$ 分裂成三个树 $A,B,C$，给树 $B$ 打上标记，再合并即可。该操作单次时间复杂度为 $\mathcal O(\log n)$。

:::info[代码]
```cpp
void change(int a,int b){
	int x,y,z;
	split(root,b,x,z);
	split(x,a-1,x,y);
	tr[y].tag ^= 1;
	root = merge(merge(x,y),z);
}
```
:::

### 查询指定位置的字母

与文艺平衡树中的查询相同。该操作单次时间复杂度为 $\mathcal O(\log n)$。

:::info[代码]
```cpp
int get_k(int p,int k){
	pushdown(p);//记得 pushdown!
	if(k <= tr[ tr[p].l ].size) return get_k(tr[p].l,k);
	if(k == tr[ tr[p].l ].size + 1) return p;
	return get_k(tr[p].r,k - tr[ tr[p].l ].size - 1);
}
void query_k(int a){
	int p = get_k(root,a);
	cout << tr[p].ch << "\n";
}
```
:::

### 查询指定区域的字母种类数

还记得我们之前新建的节点信息 ```b``` 吗？现在它终于派上用场啦！我们只需将平衡树沿 $x-1$ 和 $y$ 分裂成三个树 $A,B,C$，随后直接输出 $B$ 的根节点 ```b``` 中 $1$ 的数量即可（输出完记得合并）。该操作单次时间复杂度为 $\mathcal O(\log n)$。

:::info[代码]
```cpp
void query_ks(int a,int b){
	int x,y,z;
	split(root,b,x,z);
	split(x,a-1,x,y);
	cout << tr[y].bs.count() << "\n";
	root = merge(merge(x,y),z);
} 
```

:::

### 查询初始文本中某个字母在当前文本中的位置

首先我们得明白几个结论：

1. 编号为 $x$ 的节点在初始文本中是第 $x$ 个字母。$(x\le n)$
2. 被删掉的节点的父节点是 $0$（空）。

在查询时，我们递归查找节点 $x$ 的父节点，直到查询到根或者空节点为止。如果查询到空节点，则说明这个点已经被删掉了，输出 $0$ 即可，否则**依次** $\text{pushdown}$ **根**到节点 $x$ 的 ```tag```，然后查询节点 $x$ 在平衡树上的位置即可。该操作单次时间复杂度为 $\mathcal O(\log n)$。

:::info[代码]
```cpp
bool push_all(int p){
	if(!p) return 0;
	if(p == root){
		pushdown(p); return 1;
	}
	bool d = push_all(tr[p].fa);
	pushdown(p);
	return d;
}
void query(int p){
	if(!push_all(p)){
		cout << 0 << "\n";
		return;
	}
	int res = tr[ tr[p].r ].size;
	while(p != root){
		if(tr[ tr[p].fa ].l == p) res += tr[ tr[ tr[p].fa ].r ].size + 1;
		p = tr[p].fa;
	}
	cout << tr[p].size - res << "\n";
}
```

:::

### AC code

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 2e5 + 4;
struct node{
	int l,r;
	int fa;
	char ch;
	int key;
	int size;
	int tag;
	bitset<26> bs;
}tr[N];
int n,m;
int root,idx;
void pushup(int p){
	tr[p].size = tr[ tr[p].l ].size + tr[ tr[p].r ].size + 1;
	bitset<26> b;
	b[tr[p].ch - 'a'] = 1;
	tr[p].bs = (b | tr[ tr[p].l ].bs | tr[ tr[p].r ].bs);
	tr[ tr[p].l ].fa = tr[ tr[p].r ].fa = p;
	tr[0].fa = 0;
}
void pushdown(int p){
	if(tr[p].tag){
		swap(tr[p].l,tr[p].r);
		tr[ tr[p].l ].tag ^= 1;
		tr[ tr[p].r ].tag ^= 1;
		tr[p].tag = 0;
	}
}
void split(int p,int k,int &x,int &y){
	if(!p){
		x = y = 0;
		return;
	}
	pushdown(p);
	if(k > tr[ tr[p].l ].size){
		k = k - tr[ tr[p].l ].size - 1;
		x = p;
		split(tr[p].r,k,tr[p].r,y);
	}
	else{
		y = p;
		split(tr[p].l,k,x,tr[p].l);
	}
	pushup(p);
}
int merge(int x,int y){
	if(!x || !y) return x+y;
	if(tr[x].key < tr[y].key){
		pushdown(x);
		tr[x].r = merge(tr[x].r,y);
		pushup(x);
		return x;
	}
	else{
		pushdown(y);
		tr[y].l = merge(x,tr[y].l);
		pushup(y);
		return y;
	}
}
int newnode(char ch){
	tr[++idx].size = 1;
	tr[idx].ch = ch;
	tr[idx].bs[ch - 'a'] = 1;
	tr[idx].key = rand();
	return idx;
}
void insert(int a,int c){
	int x,y;
	split(root,a,x,y);
	root = merge(merge(x,newnode(c)),y);
}
void del(int a){
	int x,y,z;
	split(root,a,x,z);
	split(x,a-1,x,y);
	tr[y].fa = 0;
	root = merge(x,z);
}
void change(int a,int b){
	int x,y,z;
	split(root,b,x,z);
	split(x,a-1,x,y);
	tr[y].tag ^= 1;
	root = merge(merge(x,y),z);
}
int get_k(int p,int k){
	pushdown(p);
	if(k <= tr[ tr[p].l ].size) return get_k(tr[p].l,k);
	if(k == tr[ tr[p].l ].size + 1) return p;
	return get_k(tr[p].r,k - tr[ tr[p].l ].size - 1);
}
void query_k(int a){
	int p = get_k(root,a);
	cout << tr[p].ch << "\n";
}
void query_ks(int a,int b){
	int x,y,z;
	split(root,b,x,z);
	split(x,a-1,x,y);
	cout << tr[y].bs.count() << "\n";
	root = merge(merge(x,y),z);
} 
bool push_all(int p){
	if(!p) return 0;
	if(p == root){
		pushdown(p); return 1;
	}
	bool d = push_all(tr[p].fa);
	pushdown(p);
	return d;
}
void query(int p){
	if(!push_all(p)){
		cout << 0 << "\n";
		return;
	}
	int res = tr[ tr[p].r ].size;
	while(p != root){
		if(tr[ tr[p].fa ].l == p) res += tr[ tr[ tr[p].fa ].r ].size + 1;
		p = tr[p].fa;
	}
	cout << tr[p].size - res << "\n";
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0); 
	cin >> n >> m;
	for(int i = 1;i <= n;i++){
		char ch;
		cin >> ch;
		root = merge(root,newnode(ch));
	}
	char opt,c;
	int a,b;
	for(int i = 1;i <= m;i++){
		cin >> opt;
		if(opt == 'I'){
			cin >> a >> c;
			insert(a,c);
		}
		if(opt == 'D'){
			cin >> a;
			del(a);
		}
		if(opt == 'R'){
			cin >> a >> b;
			change(a,b);
		}
		if(opt == 'P'){
			cin >> a;
			query(a);
		}
		if(opt == 'T'){
			cin >> a;
			query_k(a);
		}
		if(opt == 'Q'){
			cin >> a >> b;
			query_ks(a,b);
		}
	}
	return 0;
}
```

总时间复杂度为 $\mathcal O(m \log n)$，可以通过本题。
