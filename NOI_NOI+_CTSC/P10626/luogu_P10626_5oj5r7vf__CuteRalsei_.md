## 做法 1
也就是[这个题解](https://www.luogu.com.cn/article/ixohwsiq)所述内容。

真的很好想。但是代码真的很依托。

考虑 $F(x)$ 为这个 IOI 函数。

那么 $F(x)$ 为一个 $O(n)$ 段的分段函数。

我们可以将断点排序，一个一个处理。

也就是单点修改 $\texttt{[a]}=[x\ge a]$ 即可。

转化为以下问题：

> 维护由 $op=\{\texttt\&,\texttt{\^ },\texttt |,\texttt{!}\}$ 的表达式，其结果为函数 $f(x_1,x_2,\cdots,x_m)$，其中 $x_i(1\le i\le m)$ 为布尔变量。初始 $x_i=0(1\le i\le m)$。单点修改 $x_i\gets 1$，查询 $f$ 函数值。

这个可以使用重链剖分（$O(n\log^2n)$）或者静态 top tree（$O(n\log n)$）解决。

有没有人敢于写一下 top tree 做法的。
## 做法 2
考虑维护一段函数 $S(f)=\{x|f(x)=1\}$ 的解集。

由做法 $1$，既然整个函数是 $O(n)$ 段的分段函数，那么 $S(f)=\displaystyle\bigcup_{i=1}^k[l_i,r_i]$，且 $k\le O(n)$。

然后我们就可以执行操作了。
- $f\texttt|g=S(f)\cup S(g)$。
- $f\texttt \&g=S(f)\cap S(g)$。
- $\texttt!f=U\setminus S(f)$，其中 $U=[1,10^9]$。
- $f\texttt {\^ }g=(f\texttt {\&!}g)\texttt|(\texttt!f\texttt\&g)$。当然也可以直接维护。

考虑值域很大。实际上可以离散化。

然后用线段树合并维护即可。递归两个根，进行与、且、异或。

然后有一个减小常数的神秘方法，就是如果区间内值相等那就记录。可以在学校 OJ 通过。


关于表达式：[参考](https://www.luogu.com.cn/problem/P10473)。~~不得不说表达式让这个题石了不少。~~
:::info[代码]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define fir(i, l, r) for(int i = l; i <= (int) r; i++)
#define fpr(i, r, l) for(int i = r; i >= (int) l; i--)
#define full(v) v.begin(), v.end()
#define endl '\n'
const int maxn = 2e6 + 10;
struct F{
	int rt;
	F(int r = 0){rt = r;}
}f[maxn];
struct node{
	int lc, rc;
	char cov;
	bool rev = 0;
}t[maxn * 4];//空节点是 0
int pri[CHAR_MAX];
void up(int id){
	if(t[t[id].lc].cov == t[t[id].rc].cov && t[t[id].lc].cov != -1){
		t[id].cov = t[t[id].lc].cov;
		t[id].lc = t[id].rc = 0;//优化常数
	}
	else t[id].cov = -1;
}
int tot = 0;
void new_node(int &id, int cov){
	id = ++tot;
	t[id].lc = t[id].rc = 0;
	t[id].cov = cov;
	t[id].rev = 0;
}
int flip(int id){
	if(! id){new_node(id, 1); return id;}
	if(t[id].cov >= 0) t[id].cov ^= 1;
	else t[id].rev ^= 1;
	return id;
}
void down(int id){
	if(! t[id].rev) return ;
	t[id].lc = flip(t[id].lc);
	t[id].rc = flip(t[id].rc);
	t[id].rev = 0;
}
void build(int &id, int l, int r, int L, int R){//构建一个只有 [l, r] 为 1 的树
	if(L > r || l > R) return ;
	if(l <= L && R <= r) return new_node(id, 1);
	if(! id) new_node(id, -1);
	int mid = (L + R) >> 1;
	build(t[id].lc, l, r, L, mid);
	build(t[id].rc, l, r, mid + 1, R);
	up(id);
}
void cap(int &id, int x, int y, int L, int R){
	if(! x || ! y){id = 0; return ;}//只要有一个为 0 与起来就是 0
	if((t[x].cov && t[y].cov) == 0){id = 0; return ;}
	if(t[x].cov == 1){id = y; return ;}
	if(t[y].cov == 1){id = x; return ;}
	if(L == R){id = 67676767; return ;}//反正不可能
	down(x), down(y);
	int mid = (L + R) >> 1;
	cap(t[x].lc, t[x].lc, t[y].lc, L, mid);
	cap(t[x].rc, t[x].rc, t[y].rc, mid + 1, R);
	up(id);
}
void cup(int &id, int x, int y, int L, int R){
	if(! x){id = y; return ;}
	if(! y){id = x; return ;}
	if(t[x].cov == 1){id = x; return ;}
	if(t[y].cov == 1){id = y; return ;}
	if(! t[x].cov){id = y; return ;}
	if(! t[y].cov){id = x; return ;}
	if(L == R){id = 67676767; return ;}
	down(x), down(y);
	int mid = (L + R) >> 1;
	cup(t[x].lc, t[x].lc, t[y].lc, L, mid);
	cup(t[x].rc, t[x].rc, t[y].rc, mid + 1, R);
	up(id);
}
void cxr(int &id, int x, int y, int L, int R){
	if(! x){id = y; return ;}
	if(! y){id = x; return ;}
	if(! t[x].cov){id = y; return ;}
	if(! t[y].cov){id = x; return ;}
	if(t[x].cov == 1){id = flip(y); return ;}
	if(t[y].cov == 1){id = flip(x); return ;}
	if(L == R){id = 67676767; return ;}
	down(x), down(y);
	int mid = (L + R) >> 1;
	cxr(t[x].lc, t[x].lc, t[y].lc, L, mid);
	cxr(t[x].rc, t[x].rc, t[y].rc, mid + 1, R);
	up(id);
}
bool query(int id, int pos, int L, int R){
	if(L > pos || pos > R) return 0;
	if(L == R) return t[id].cov ^ t[id].rev;
	if(t[id].cov >= 0) return t[id].cov ^ t[id].rev;
	int mid = (L + R) >> 1;
	down(id);
	return query(t[id].lc, pos, L, mid) + query(t[id].rc, pos, mid + 1, R);
}
int n, M;//离散值域
void fev(F &f){t[f.rt].rev ^= 1;}
F fap(F a, F b){
	cap(a.rt, a.rt, b.rt, 1, M);
	return a;
}
F fup(F a, F b){
	cup(a.rt, a.rt, b.rt, 1, M);
	return a;
}
F fxr(F a, F b){
	cxr(a.rt, a.rt, b.rt, 1, M);
	return a;
}
F work(F a, F b, char ch){
	if(ch == '&') return fap(a, b);
	else if(ch == '|') return fup(a, b);
	else if(ch == '^') return fxr(a, b);
}
int x[maxn], lsh[maxn], lot = 0, dr[maxn], num[maxn];
bitset <maxn> isd;
signed main(){
	ios :: sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	freopen("circuit.in", "r", stdin);
	freopen("circuit.out", "w", stdout);
	pri['&'] = 3;
	pri['^'] = 2;
	pri['|'] = 1;
	int q;
	cin >> n >> q;
	string s;
	cin >> s;
	s = " " + s;
	fir(i, 1, q) cin >> x[i], lsh[++lot] = x[i];
	fir(i, 1, n){
		if(isdigit(s[i])){
			int cur = i;
			while(1){
				if(! isdigit(s[cur]) || cur > n) break ;
				num[i] *= 10; num[i] += s[cur] - 48;
				cur++;
			}
			dr[i] = cur; isd[i] = 1;
			lsh[++lot] = num[i];
		}
	}
	sort(lsh + 1, lsh + lot + 1);
	M = unique(lsh + 1, lsh + lot + 1) - lsh - 1;
	auto getval = [=](int x){return lower_bound(lsh + 1, lsh + M + 1, x) - lsh;};
	fir(i, 1, q) x[i] = getval(x[i]);
	fir(i, 1, n){
		if(isd[i]) num[i] = getval(num[i]); 
	}
	stack <char> op;
	vector <F> root;
	auto POP = [&](){//二元
		char c = op.top(); op.pop();
		F a = root.back(); root.pop_back();
		F b = root.back(); root.pop_back();
		root.push_back(work(a, b, c));
	};
	fir(i, 1, n){
		char c = s[i];
		if(c == '!') op.push('!');
		else if(c == '(') op.push('(');
		else if(c == ')'){
			while(op.size() && op.top() ^ '(') POP();
			op.pop();
			while(op.size() && op.top() == '!'){
				op.pop();
				root.back().rt = flip(root.back().rt);
			}
		}
		else if(c == '&' || c == '^' || c == '|'){
			int p = pri[c];
			while(op.size() && op.top() != '(' && pri[op.top()] >= p) POP();
			op.push(c);
		}
		else if(c == '['){
			int a = num[i + 1], roo = 0;
			i = dr[i + 1];
			build(roo, a, M, 1, M);
			root.push_back({roo});
			while(op.size() && op.top() == '!'){
				op.pop();
				root.back().rt = flip(root.back().rt);
			}
		}
	}
	while (op.size()) {
		if(op.top() == '!') {
			op.pop();
			root.back().rt = flip(root.back().rt);
		}
		else POP();
	}
	fir(i, 1, q) cout << (query(root.back().rt, x[i], 1, M) ? "True" : "False") << endl;
	return 0;
}

```
:::
