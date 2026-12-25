## 思路

首先考虑重新刻画两种操作，对于 `he` 就是在 `h` 前面加一个 `s`，而对于 `his`，我们把 `i` 变 `s`，把 `e` 变 `r`。

考虑设 $f_i$ 表示第 $f_i$ 个操作后第 $i$ 个字符与第 $i+1$ 个字符呈 `he`，这个可以倒着推一边求出。第 $i$ 个字符相当于会在 $f_i$ 之后会开始往前面加 `s`，这样我们就刻画完了 `he` 变 `she`。

而至于 `his` 变 `her`，由于 `his` 的 `s` 可能是变出来的所以不太好处理，发现 `is` 变成 `er` 后十分稳定不会分离，于是我们直接特判如果字符为 `s` 且上一个字符为一个由 `i` 变成的 `e` 则将其视作 `r` 即可。

我们考虑线段树维护一个字符及其衍生字符之和的长度，这个是个一次函数，查询就离线下来线段树二分即可，时间复杂度 $O(n\log n)$

## Code

代码中 `*` 代表由 `i` 变成的 `e`。

```cpp
#include <bits/stdc++.h>
#define int long long
#define pii pair<int,int>
#define fi first
#define se second
#define maxn 200005
using namespace std;
struct node{
	int k,x,id;
}e[maxn];
int T,n,q,trSiz,x,y,tim[maxn],tim2[maxn],cnt;
char ans[maxn];
pii tree[maxn<<2],upd[maxn];
string str;
pii add(pii a,pii b){return {a.fi+b.fi,a.se+b.se};}
void update(int x,int y){
	tree[x += trSiz] = {1-y,1};
	for (x >>= 1;x;x >>= 1) tree[x] = add(tree[x<<1],tree[x<<1|1]);
}
char find(int x,int tim){
	if (x == 0 || x > tree[1].fi+tree[1].se*tim) return '0';
	int i = 1,now;
	for (;i <= trSiz;){
		now = tree[i<<1].fi+tree[i<<1].se*tim;
		if (x <= now) i = i<<1;
		else i = i<<1|1,x -= now;
	}
	if (tree[i].fi+tree[i].se*tim == x) return str[i-trSiz];
	else return 's';
}
char answer(int x,int y){
	char tmp = find(x,y);
	return (tmp == 's' && find(x-1,y) == '*' ? 'r' : (tmp == '*' ? 'e' : tmp));
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin >> x >> T;
	while (T--){
		memset(tree,0,sizeof(tree));
		cin >> n >> q >> str,cnt = 0,str = ' ' + str + '|';
		for (trSiz = 1;trSiz <= n+2;trSiz <<= 1);
		tim[n+1] = tim[n] = 1e10,tim2[n+1] = tim2[n] = 1e10;
		for (int i = n-1;i;i--){
			tim[i] = tim2[i] = 1e10;
			if (str[i] == 'h' && str[i+1] == 'e') tim[i] = 0;
			else if (str[i] == 'h' && str[i+1] == 'i')
				tim[i] = (str[i+2] == 's' ? 1 : tim[i+2]+2),tim2[i+1] = tim[i];
		}
		for (int i = 1;i <= n;i++) upd[++cnt] = {min(tim[i],tim2[i]),i};
		for (int i = 1;i <= n;i++) tree[trSiz+i] = {1,0};
		for (int i = trSiz-1;i;i--) tree[i] = add(tree[i<<1],tree[i<<1|1]);
		for (int i = 1;i <= q;i++) cin >> e[i].k >> e[i].x,e[i].id = i;
		sort(upd+1,upd+cnt+1),sort(e+1,e+q+1,[](node a,node b){return a.k<b.k;});
		for (int i = 1,j = 1;i <= q;i++){
			while (j <= cnt && upd[j].fi <= e[i].k){
				if (str[upd[j].se] == 'h') update(upd[j].se,upd[j].fi);
				else str[upd[j].se] = '*';
				j++;
			}
			ans[e[i].id] = answer(e[i].x,e[i].k);
		}
		for (int i = 1;i <= q;i++) cout << ans[i] << "\n";
	}
	return 0;
}
```
