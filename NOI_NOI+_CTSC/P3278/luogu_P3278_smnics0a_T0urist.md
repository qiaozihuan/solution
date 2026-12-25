## 思路

FHQ 的较简单练习题。

看到这道题的前两个操作感觉是线段树，但是异常的是题目保证了查询操作不超过十次，并且还有一个区间所有项次数加一，我们重点考虑这个操作如何完成。

平衡树维护每个次的系数。

我们发现这个操作是 $a_{r + 1} \leftarrow a_{r + 1} + a_r$，$i \in [l, r - 1]$，$a_{i + 1} = a_{i}$，再一想，实质就是将 $[l,r - 1]$ 区间整体的向右移一位，特殊的是 $a_{r + 1}$ 需要加上 $a_r$，然后在这个区间前面插入一个 $0$。

还有几个小细节。首先我们要知道，节点所代表的次数是它的中序遍历的顺序，但是由于有 $0$ 次的存在，我们在处理区间的时候都需要先加一。至于查询，自然是暴力的遍历树来统计答案。

## Code

```c++
# include <bits/stdc++.h>
# define int LL//反正不卡空间,开上最好 
# define lc (t[p].l)
# define rc (t[p].r)
# define rep(i, a, b) for(int i = (a); i <= (b); ++ i)
using namespace std;

using LL = long long;
using ULL = unsigned long long;

const int N = 1e5 + 10, mod = 20130426;

int n;
int arr[N << 2];

string op;

mt19937 rnd(time(0) + (ULL)(new char));

LL qpow(LL a, LL b, LL p){
	LL res = 1;
	while(b){
		if(b & 1) res = res * a % p;
		a = a * a % p;
		b >>= 1;
	}
	
	return res % p;
}

struct FHQ{
	int idx, root;
	
	struct FHQnode{
		int l, r, sz, key, val;
		int mul, add;
	}t[N << 2];
	
	int newnode(int v){
		++ idx;
		t[idx].val = v;
		t[idx].key = rnd();
		t[idx].sz = t[idx].mul = 1;
		t[idx].l = t[idx].r = t[idx].add = 0;
		return idx;
	}
	//以下是普通的线段树二的模板 
	void fadd(int p, int v){
		t[p].val += v;
		t[p].val %= mod;
		t[p].add += v;
		t[p].add %= mod;
	}
	
	void fmul(int p, int v){
		t[p].val *= v;
		t[p].val %= mod;
		t[p].add *= v;
		t[p].add %= mod;
		t[p].mul *= v;
		t[p].mul %= mod;
	}
	
	void pushdown(int p){
		if(t[p].mul != 1){
			fmul(lc, t[p].mul);
			fmul(rc, t[p].mul);
			t[p].mul = 1;
		}
		
		if(t[p].add){
			fadd(lc, t[p].add);
			fadd(rc, t[p].add);
			t[p].add = 0;
		}
	}
	
	void pushup(int p){
		t[p].sz = t[lc].sz + t[rc].sz + 1;
	}
	
	void split(int p, int k, int &x, int &y){
		if(!p){
			x = y = 0;
			return;
		}
		
		pushdown(p);
		
		if(t[lc].sz + 1 <= k){
			x = p;
			split(rc, k - t[lc].sz - 1, rc, y);
		}
		
		else{
			y = p;
			split(lc, k, x, lc);
		}
		
		pushup(p);
	}
	
	int merge(int x, int y){
		if(!x || !y) return x | y;
		
		if(t[x].key >= t[y].key){
			pushdown(x);
			t[x].r = merge(t[x].r, y);
			pushup(x);
			return x;
		}
		
		else{
			pushdown(y);
			t[y].l = merge(x, t[y].l);
			pushup(y);
			return y;
		}
	}
	
	void help_split(int l, int r, int &x, int &y, int &z){
		split(root, r, y, z);
		split(y, l - 1, x, y);
	}
	
	int build(int l, int r, int *a){
		if(l == r) return newnode(a[l]);
		int mid = l + r >> 1;
		return merge(build(l, mid, a), build(mid + 1, r, a));
	}
	
	void insert_sec(int pos, int tot, int *a){
		int x, y;
		split(root, pos, x, y);
		root = merge(merge(x, build(1, tot, a)), y);
	}
	
	void modifyadd(int l, int r, int v){
		int x, y, z;
		help_split(l, r, x, y, z);
		fadd(y, v);
		root = merge(merge(x, y), z);
	}
	
	void modifymul(int l, int r, int v){
		int x, y, z;
		help_split(l, r, x, y, z);
		fmul(y, v);
		root = merge(merge(x, y), z);
	}
	
	void turnright(int l, int r){//右移 
		int x, y, z, y1, y2, z1, z2;
		
		help_split(l, r, x, y, z);
		split(y, r - l, y1, y2);//最后一个需要加到r+1上，所以单独分裂出来 
		split(z, 1, z1, z2);//同理，r+1需要接受y2，单独分裂 
		t[z1].val += t[y2].val;//加上 
		z = merge(z1, z2);
		y = merge(newnode(0), y1);
		root = merge(x, merge(y, z));
	}
	
	int query(int p, int v, int rnk){
		//rnk是这个根节点在遍历到的时候已经有多少节点的中序遍历小于它了 
		if(!p) return 0;
		pushdown(p);//下传标记 
		return ((query(lc, v, rnk) + query(rc, v, rnk + t[lc].sz + 1)) % mod + t[p].val * qpow(v, t[lc].sz + rnk, mod) % mod) % mod;
		//计算当前的贡献rnk不能+1，因为有0次的存在，而我们全部都将l++，r++了 
	}
	
	void display(int p){
		if(!p) return;
		display(lc);
		cout << t[p].val << " ";
		display(rc);
		if(p == root) cout << "\n\n";
	}
}t;

signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	
	cin >> n;
	rep(i, 1, (N - 5) * 2) arr[i] = 0;
	t.insert_sec(0, (N - 5) * 2, arr);
	
	int l, r, v;
	rep(i, 1, n){
		cin >> op;
		if(op == "mul"){
			cin >> l >> r >> v;
			v %= mod;
			l ++, r ++;
			t.modifymul(l, r, v);
		}
		
		else if(op == "add"){
			cin >> l >> r >> v;
			v %= mod;
			l ++, r ++;
			t.modifyadd(l, r, v);
		}
		
		else if(op == "mulx"){
			cin >> l >> r;
			l ++, r ++;
			t.turnright(l, r);
		}
		
		else{
			cin >> v;
			v %= mod;
			cout << t.query(t.root, v, 0) << "\n";
		}
	}
	
	return 0;
}
```

蛮好的练手题，只可惜我考场没切出来。
