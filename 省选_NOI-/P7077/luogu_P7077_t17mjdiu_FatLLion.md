~~所以为什么标签里要有动态规划？~~

个人是用图和拓扑解的，一开始看到操作 3 的时候就敏锐发掘这道题应该可以用图写，结合我想了一会的线段树的思维，可以用类似线段树的那种延迟标记的思想，将操作 2 和操作 3 尽数转换为操作 1。

不难发现，操作 3 本身不会对数组进行更改，但是其调用的函数会，所以不难想到先建一个超级源点，然后把操作 3 的调用函数依次建边的思想。

这里注意一下，因为延迟标记本身的性质，一个操作 2 只会影响其之前的操作，所以为了方便，我们需要建个反图跑一遍拓扑，记录每种操作的调用次数，最后求解。

整体做法大概就是先用一个拓扑跑一遍反图得到每个操作的乘法标记，然后再跑一遍拓扑正图得到每个操作的调用次数，最后用 for 循环求解即可。

最后便是代码：

```c++
#include <bits/stdc++.h>
using namespace std;
#define ll long long
const int INF = 1e9;
const int N = 1e5+100;
const int MOD = 998244353; 

void read (int &x) {
    int f = 1;x = 0;
    char ch = getchar();
    while (ch < '0' || ch > '9') { if (ch == '-') f = -1; ch = getchar();}
    while (ch >= '0' && ch <= '9') { x = x*10+ch-'0'; ch = getchar();}
    x *= f;
}

void print (int x) {
    if (x<0) putchar('-'), x = -x;
    if (x<10) putchar(x+'0');
    else print(x/10), putchar(x%10+'0');
}

vector <int> to1[N], to2[N];

struct O {
	int type, mul, add, no, pos, cnt;
}op[N];

int n, m, q, a[N], in1[N], in2[N];

void topo1 () {
	queue <int> q;
	for (int i = 0;i <= m;i++) if (!to2[i].size()) q.push(i);
	for (int i = 0;i <= m;i++) in1[i] = to2[i].size();
	while (!q.empty()) {
		int fr = q.front();
		q.pop();
		for (int i = 0;i < to1[fr].size();i++) {
			int v = to1[fr][i];
			op[v].mul = (ll)op[v].mul*op[fr].mul%MOD;
			--in1[v];
			if (!in1[v]) q.push(v);
		}
	}
}

void topo2 () {
	queue <int> q;
	for (int i = 0;i <= m;i++) if (!to1[i].size()) q.push(i);
	for (int i = 0;i <= m;i++) in2[i] = to1[i].size();
	while (!q.empty()) {
		int fr = q.front();
		q.pop();
		int now = 1;
		for (int i = to2[fr].size();i != 0;i--) {
			int v = to2[fr][i-1];
			op[v].cnt = (op[v].cnt+(ll)op[fr].cnt*now)%MOD;
			now = (ll)now*op[v].mul%MOD;
			--in2[v];
			if (!in2[v]) q.push(v);
		}
	}
}

int main () {
	//freopen("xxx.in", "r", stdin);
	//freopen("xxx.out", "w", stdout);
	read(n);
	op[0].mul = 1;
	for (int i = 1;i <= n;i++) read(a[i]);
//	for (int i = 1;i <= n;i++) cout << a[i] << endl;
	read(m);
	for (int i = 1;i <= m;i++) {
		read(op[i].type);
		if (op[i].type == 1) read(op[i].pos), read(op[i].add), op[i].mul = 1;
		else if (op[i].type == 2) read(op[i].mul);
		else {
			op[i].mul = 1;
			int l; read(l);
			while (l--) {
				int tmp; read(tmp);
				to1[tmp].push_back(i), to2[i].push_back(tmp); // 建反图和正图，用于分别的统计和计算 
			}
		}
	} 
	read(q);
	op[0].cnt = 1;
//	op[0].mul = 1;
	while (q--) {
		int pos; read(pos);
		to1[pos].push_back(0);
		to2[0].push_back(pos);
	}
	topo1();
	topo2();
	for (int i = 1;i <= n;i++) a[i] = (ll)a[i]*op[0].mul%MOD;
	for (int i = 1;i <= m;i++) if (op[i].type == 1) a[op[i].pos] = (a[op[i].pos]+(ll)op[i].cnt*op[i].add)%MOD;
	for (int i = 1;i <= n;i++) printf("%d ", a[i]);
	return 0;
}

```
