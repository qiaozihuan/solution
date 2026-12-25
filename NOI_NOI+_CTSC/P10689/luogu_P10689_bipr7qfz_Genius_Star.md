### 思路：

本题解使用 FHQ 平衡树进行维护，码量极小，跑的极快。

注意到除了 `REVOLVE l r d` 以外，其它的都是基础操作，打加法 $tag$ 和翻转 $tag$ 即可。

考虑右移 $d$ 次的本质是什么，显然右移 $(r - l + 1)$ 次后就还原了，故先将 $d$ 对 $(r - l + 1)$ 取模，然后相当于将区间 $[l, r - d]$ 与 $[r - d + 1, r]$ 交换位置，分裂出来后合并时交换顺序即可。

时间复杂度为 $O(N \log N)$。

### 完整代码：

```cpp
 #include<bits/stdc++.h>
#define ls(k) k << 1
#define rs(k) k << 1 | 1
#define fi first
#define se second
#define open(s1, s2) freopen(s1, "r", stdin), freopen(s2, "w", stdout);
using namespace std;
typedef __int128 __;
typedef long double lb;
typedef double db;
typedef unsigned long long ull;
typedef long long ll;
bool Begin;
const int N = 2e5 + 10;
inline ll read(){
    ll x = 0, f = 1;
    char c = getchar();
    while(c < '0' || c > '9'){
        if(c == '-')
          f = -1;
        c = getchar();
    }
    while(c >= '0' && c <= '9'){
        x = (x << 1) + (x << 3) + (c ^ 48);
        c = getchar();
    }
    return x * f;
}
inline void write(ll x){
	if(x < 0){
		putchar('-');
		x = -x;
	}
	if(x > 9)
	  write(x / 10);
	putchar(x % 10 + '0');
}
mt19937 R(time(0));
char op[10];
int n, m, l, r, x, v, cnt, rt;
int a[N];
struct Node{
	int lson, rson;
	int siz, key;
	int data, Min, add;
	bool tag;
}X[N];
inline int newnode(int v){
	++cnt;
	X[cnt].lson = X[cnt].rson = X[cnt].add = X[cnt].tag = 0;
	X[cnt].key = (int)R();
	X[cnt].data = X[cnt].Min = v;
	X[cnt].siz = 1;
	return cnt;
}
inline void pushup(int k){
	X[k].Min = min({X[X[k].lson].Min, X[k].data, X[X[k].rson].Min});
	X[k].siz = X[X[k].lson].siz + 1 + X[X[k].rson].siz;
}
inline void add(int k, int v){
	if(!k)
	  return ;
	X[k].data += v, X[k].Min += v, X[k].add += v;
}
inline void push_down(int k){
	if(X[k].tag){
		swap(X[k].lson, X[k].rson);
		X[X[k].lson].tag ^= 1;
		X[X[k].rson].tag ^= 1;
		X[k].tag = 0;
	}
	if(X[k].add){
		add(X[k].lson, X[k].add);
		add(X[k].rson, X[k].add);
		X[k].add = 0;
	}
}
inline void split(int k, int v, int &x, int &y){
	if(!k){
		x = y = 0;
		return ;
	}
	push_down(k);
	if(X[X[k].lson].siz < v){
		x = k;
		split(X[k].rson, v - X[X[k].lson].siz - 1, X[k].rson, y);
	}
	else{
		y = k;
		split(X[k].lson, v, x, X[k].lson);
	}
	pushup(k);
}
inline int merge(int x, int y){
	if(!x || !y)
	  return x + y;
	if(X[x].key < X[y].key){
		push_down(x);
		X[x].rson = merge(X[x].rson, y);
		pushup(x);
		return x;
	}
	else{
		push_down(y);
		X[y].lson = merge(x, X[y].lson);
		pushup(y);
		return y;
	}
}
inline void insert(int i, int v){
	int x, y;
	split(rt, i, x, y);
	rt = merge(merge(x, newnode(v)), y);
}
inline void del(int i){
	int x, y, z;
	split(rt, i, x, z);
	split(x, i - 1, x, y);
	rt = merge(x, z);
}
inline void add(int l, int r, int v){
	int x, y, z;
	split(rt, r, x, z);
	split(x, l - 1, x, y);
	add(y, v);
	rt = merge(merge(x, y), z);
}
inline void reverse(int l, int r){
	int x, y, z;
	split(rt, r, x, z);
	split(x, l - 1, x, y);
	X[y].tag ^= 1;
	rt = merge(merge(x, y), z);
}
inline void revolve(int l, int r, int v){
	v %= (r - l + 1);
	int a, b, c, d;
	split(rt, r, a, d);
	split(a, r - v, a, c);
	split(a, l - 1, a, b);
	rt = merge(merge(merge(a, c), b), d);
}
inline int ask(int l, int r){
	int x, y, z, ans;
	split(rt, r, x, z);
	split(x, l - 1, x, y);
	ans = X[y].Min;
	rt = merge(merge(x, y), z);
	return ans;
}
bool End;
int main(){
	X[0].Min = INT_MAX;
	n = read();
	for(int i = 1; i <= n; ++i){
		a[i] = read();
		insert(i - 1, a[i]);
	}
	m = read();
	while(m--){
		scanf("%s", op + 1);
		if(op[1] == 'A'){
			l = read(), r = read(), v = read();
			add(l, r, v);
		}
		else if(op[1] == 'I'){
			x = read(), v = read();
			insert(x, v);
		}
		else if(op[1] == 'D'){
			x = read();
			del(x);
		}
		else if(op[1] == 'M'){
			l = read(), r = read();
			write(ask(l, r));
			putchar('\n');
		}
		else if(op[4] == 'E'){
			l = read(), r = read();
			reverse(l, r);
		}
		else{
			l = read(), r = read(), v = read();
			revolve(l, r, v);
		}
	}
	cerr << '\n' << abs(&Begin - &End) / 1048576 << "MB";
	return 0;
}
```
