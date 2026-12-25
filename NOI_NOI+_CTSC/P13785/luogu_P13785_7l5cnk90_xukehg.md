虽然但是，为什么模拟赛中这个题有 $88$ 分暴力分啊？？？？

首先很容易发现可以把相同的数缩成一段。接下来考虑 $f_{i,j}$ 表示以第 $i$ 个数为结尾，$j$ 为倒数第二个数，那么直接枚举上一个转移点就可以做到 $O(n ^ 4)$，维护一下前缀后缀最大值即可 $O(n ^ 3)$。

考虑优化。由于状态已经 $O(n ^ 2)$，所以考虑优化：注意到假设 $i$ 从 $j$ 转移，如果 $[j + 1,i - 1]$ 之间有超过 $4$ 种不同的数，那么根据抽屉原理，我们必然能塞一个进去，且不改变正确性。

先说一个不太会证明正确性的做法：直接维护最近的 $5$ 种颜色，每种颜色只记最近的一个，然后直接转移。但是我好像证不明白选最近的是对的……

我们考虑使用动态开点线段树，开 $n$ 棵维护每种颜色的 $f_{i,j}$。现在再用上面的做法就显然是对的。

线段树做法：
```cpp
#include <bits/stdc++.h>
#define fi first
#define se second
#define pii pair<int,int>
using namespace std;
const int N = 2e5 + 5,M = 2e7 + 5;

bool bst;
int n;
int a[N];
int b[N],tot;
int lsh[N],num;
unordered_map<int,int> mp;
struct lazy_q{
	#define chk (add.size() && del.size() && add.top() == del.top())
	priority_queue<int> add,del;
	void push(int x){add.push(x);}
	void pop(int x){del.push(x);}
	int size(){return add.size() - del.size();}
	int top(){while (chk) add.pop(),del.pop();return add.top();}
	void clear(){while (add.size()) add.pop();while (del.size()) del.pop();}
}q;
int ans;
int pre[N][6],len[N];
namespace SGT{
	#define ls(u) (lson[u])
	#define rs(u) (rson[u])
	#define mid ((l + r) >> 1)
	int rt[N],idx;
	int tr[M],lson[M],rson[M];
	void push_up(int u){tr[u] = max(tr[ls(u)],tr[rs(u)]);}
	int update(int u,int l,int r,int x,int val){
		if (!u) u = ++idx;
		if (l == r) return tr[u] = max(tr[u],val),u;
		x <= mid ? (ls(u) = update(ls(u),l,mid,x,val)) : (rs(u) = update(rs(u),mid + 1,r,x,val));push_up(u);
		return u;
	}
	int query(int u,int l,int r,int ql,int qr){
		if (!u && l > r || qr < l || r < ql || ql > qr) return 0;
		if (ql <= l && r <= qr) return tr[u];
		return max(query(ls(u),l,mid,ql,qr),query(rs(u),mid + 1,r,ql,qr)); 
	}
}using namespace SGT;
bool bed;
void solve(){
	cin >> n;
	for (int i = 1;i <= n;i++) cin >> a[i],lsh[++num] = a[i];
	sort(lsh + 1,lsh + 1 + num);num = unique(lsh + 1,lsh + 1 + num) - lsh - 1;
	for (int i = 1;i <= n;i++) a[i] = lower_bound(lsh + 1,lsh + 1 + num,a[i]) - lsh;
	for (int i = 1;i <= n;i++){
		int j = i;
		while (j < n && a[i] == a[j + 1]) j++;
	 	b[++tot] = a[i];i = j;
	}ans = 1;
	mp[b[1]] = 1;q.push(1);len[1] = 1;
	for (int i = 2;i <= tot;i++){
		len[i] = min(q.size(),5);
		for (int j = 1;j <= len[i];j++) pre[i][j] = q.top(),q.pop(pre[i][j]);
		int res = 1;
//		cerr << i << " " << len[i] << "--------------------------\n";
		for (int j = 1;j <= len[i];j++){
			if (b[pre[i][j]] == b[i]) continue;
			res = max(2,1 + max(query(rt[b[pre[i][j]]],1,num,1,b[i] - 1),query(rt[b[pre[i][j]]],1,num,b[i] + 1,num)));
			rt[b[i]] = update(rt[b[i]],1,num,b[pre[i][j]],res);
			ans = max(ans,res);
//			cerr << b[pre[i][j]] << " " << b[i] << "-------\n";
//			cerr << res << "\n";
		}
		for (int j = 1;j <= len[i];j++) q.push(pre[i][j]);
		if (mp[b[i]]) q.pop(mp[b[i]]);mp[b[i]] = i;q.push(i);
	}cout << ans << "\n";
	for (int i = 1;i <= tot;i++)
		for (int j = 1;j <= len[i];j++) pre[i][j] = 0;
	for (int i = 1;i <= tot;i++) b[i] = len[i] = 0;
	for (int i = 1;i <= num;i++) rt[i] = 0;
	for (int i = 1;i <= idx;i++) tr[i] = ls(i) = rs(i) = 0;
	num = ans = tot = idx = 0;
	mp.clear();q.clear();
}
signed main(){
//	freopen("241.in","r",stdin);
//	freopen("tst.out","w",stdout);
	cerr << (&bst - &bed) / 1024.0 / 1024.0 << "\n";
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	int T;cin >> T;while (T--) solve();
	return 0;
}
/*
1
7
1 2 3 2 1 2 3

fc ex_subseq5.ans tst.out
*/ 
```

疑似正确做法：
```cpp
#include <bits/stdc++.h>
#define fi first
#define se second
#define pii pair<int,int>
using namespace std;
const int N = 2e5 + 5;

bool bst;
int n;
int a[N];
int b[N],tot;
int lsh[N],num;
unordered_map<int,int> mp;
struct lazy_q{
	#define chk (add.size() && del.size() && add.top() == del.top())
	priority_queue<int> add,del;
	void push(int x){add.push(x);}
	void pop(int x){del.push(x);}
	int size(){return add.size() - del.size();}
	int top(){while (chk) add.pop(),del.pop();return add.top();}
	void clear(){while (add.size()) add.pop();while (del.size()) del.pop();}
}q;
int ans;
pii f[N][6];
int pre[N][6],len[N];
bool bed;
void solve(){
	cin >> n;
	for (int i = 1;i <= n;i++) cin >> a[i],lsh[++num] = a[i];
	sort(lsh + 1,lsh + 1 + num);num = unique(lsh + 1,lsh + 1 + num) - lsh - 1;
	for (int i = 1;i <= n;i++) a[i] = lower_bound(lsh + 1,lsh + 1 + num,a[i]) - lsh;
	for (int i = 1;i <= n;i++){
		int j = i;
		while (j < n && a[i] == a[j + 1]) j++;
	 	b[++tot] = a[i];i = j;
	}ans = 1;f[1][1] = {1,0};mp[b[1]] = 1;q.push(1);len[1] = 1;
	for (int i = 2;i <= tot;i++){
		len[i] = min(q.size(),5);
		for (int j = 1;j <= len[i];j++) pre[i][j] = q.top(),q.pop(pre[i][j]);
		for (int j = 1;j <= len[i];j++){
			if (b[pre[i][j]] == b[i]) continue;
			f[i][j] = {2,pre[i][j]};
			for (int k = 1;k <= len[pre[i][j]];k++) 
				if (b[pre[pre[i][j]][k]] != b[i]) f[i][j].fi = max(f[i][j].fi,f[pre[i][j]][k].fi + 1);
			ans = max(ans,f[i][j].fi);
		}
		for (int j = 1;j <= len[i];j++) q.push(pre[i][j]);
		if (mp[b[i]]) q.pop(mp[b[i]]);mp[b[i]] = i;q.push(i);
//		cerr << i << "----------------------\n";
//		cerr << len[i] << "\n";
//		for (int j = 1;j <= len[i];j++) cerr << pre[i][j] << " " << f[i][j].fi << "\n";
	}cout << ans << "\n";
	num = ans = 0;
	for (int i = 1;i <= tot;i++)
		for (int j = 1;j <= len[i];j++) pre[i][j] = f[i][j].fi = f[i][j].se = 0;
	for (int i = 1;i <= tot;i++) b[i] = len[i] = 0;
	tot = 0;
	mp.clear();q.clear();
}
signed main(){
//	freopen("ex_subseq4.in","r",stdin);
//	freopen("tst.out","w",stdout);
	cerr << (&bst - &bed) / 1024.0 / 1024.0 << "\n";
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	int T;cin >> T;while (T--) solve();
	return 0;
}
/*
fc ex_subseq5.ans tst.out
*/
```
