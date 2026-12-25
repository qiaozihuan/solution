典题杂糅的题目。

我们先把题目中的串变成一个值域在 $[1,26]$ 的数组 $a$。

对于这种题目，我们首先肯定是考虑：对于一个子段 $[l,r]$，是否可以通过若干次优秀的操作，使得最终可以只剩下 $l$ 这一个点。

于是第一个经典想法就来了，对于每一个 $i$，处理出最大的 $R_i$ 为区间 $[i,R_i]$ 满足这段区间可以删成只剩 $i$。

这个怎么处理还是比较容易的，考虑到前一个字符可能会有后效性，所以直接大力记录 $p_{j,i}$ 为当 $a_{i - 1} = j$ 时，最远的 $p_{j,i}$ 让区间 $[i - 1,p_{j,i}]$ 满足上述条件。

那么 $R_i$ 通过 $p$ 的转移是显然的，就是 $R_i = p_{a_i,i + 1}$，考虑 $p$ 怎么转移，直接枚举 $k$ 转移 $p_{k,i}$，这个时候若 $A_{k,a_i} = 1$，那么 $p_{k,i} = p_{k,R_i + 1}$，否则 $p_{k,i} = i - 1$。

这里能直接让 $p_{k,i} = p_{k,R_i + 1}$ 的原因是我们钦定了 $R_i$ 为极长区间的右端点，所以先删掉这段区间，再删掉 $i$ 是不劣的，于是就变成了一个子问题。

这个题目是具有后效性的，所以我们从后往前 DP，暴力的 DP 思路是记录 $S_i$ 为当 $a' = \{ a_i,a_{i + 1},\dots,a_n \}$ 是，$a'$ 的答案。

这样暴力转移是 $O(n^3)$ 的，太劣了。

因为这样转移的状态就是 $O(n^2)$ 的了，考虑怎么优化掉。另一个经典思路就来了，直接记录 $f_i$，表示原本的 $S_i$ 的第二个字符的位置，即我们需要删掉 $(i,f_i)$ 这一段，变成子问题后会有最优解。

这样我们的 $S_i = i,f_i,f_{f_i},\dots$。

显然我们的 $f_i$ 只能从 $j \in (i,R_i + 1]$ 这一段区间里面转移过来，但是这里面我们肯定不能一个一个枚 $j$，并且需要在线查找区间最优值，考虑上数据结构维护。

具体的，我们直接开一颗线段树，让下标为 $k$ 的位置，记录区间 $[i,k]$ 里面最终字典序最小的的位置。

同样的，显然这个位置 $k$ 随着 $k$ 的增大，一定是一个单调不增（指最终的字典序）东西，于是我们直接把每一段的区间记录下来，这样在知道了 $f_i$ 之后，大力与栈顶去比较，用一个类似于单调栈的东西维护。

但是现在的唯一问题，是如何比较两个位置 $i,j$，其中 $S_1 = i,f_i,f_{f_i},\dots,S_2 = j,f_j,f_{f_j},\dots$ 的大小。

第三个经典问题了，我们比较两个字符串的大小考虑求出这两个字符串的 LCP，这个 LCP 可以通过哈希和倍增（或二分）来解决。针对这个题目，因为 $S$ 的取值的位置是跳跃的，所以考虑使用倍增。

这样我们直接记录 $h_i$ 为 $S_i$ 的哈希值来用倍增判断就行了。

至此时间复杂度 $O(n \log n + nk)$，空间复杂度 $O(n \log n + nk)$。

:::success[]
```cpp
#include<bits/stdc++.h>
#define fi first
#define se second
using namespace std;

typedef unsigned long long ull;
const ull B = 13331;

int k,n,mp[30][30],ri[500005],a[500005],nxt[500005];
int rig[30][500005];
int up[19][500005],dep[500005];
ull hsh[500005],pw[500005];
string s;

struct SegmentTree{
	int tag[2000005],n,val[2000005];
	void init(int _){ n = _;}
	void pushdown(int rt){
		if (tag[rt])
			val[rt << 1] = val[rt << 1 | 1] = 
			tag[rt << 1] = tag[rt << 1 | 1] = tag[rt],
			tag[rt] = 0;
	}
	int qryin(int rt,int l,int r,int x){
		if (l == r) return val[rt];
		pushdown(rt);
		int mid = (l + r) >> 1;
		if (x <= mid) return qryin(rt << 1,l,mid,x);
		else return qryin(rt << 1 | 1,mid + 1,r,x);
	}
	inline int qry(int x){
		if (x > n) return 0;
		return qryin(1,1,n,x);
	}
	void updin(int rt,int L,int R,int l,int r,int x){
		if (l <= L && R <= r) return val[rt] = tag[rt] = x,void();
		pushdown(rt);
		int mid = (L + R) >> 1;
		if (l <= mid) updin(rt << 1,L,mid,l,r,x);
		if (mid < r ) updin(rt << 1 | 1,mid + 1,R,l,r,x);
	}
	inline void update(int l,int r,int x){
		updin(1,1,n,l,r,x);
	}
} segm;

bool cmp(int x,int y){
	if (a[x] != a[y]) return a[x] < a[y];
	for (int j = 18;j >= 0;--j){
		if (dep[x] >= (1 << j) && dep[y] >= (1 << j)){
			int nx = up[j][x],ny = up[j][y];
			if (hsh[x] - hsh[nx] * pw[1 << j] == hsh[y] - hsh[ny] * pw[1 << j]){
				x = nx;
				y = ny;
			}
		}
	}
	if (!x || !y) return !x;
	return a[x] < a[y];
}

int dq[4000005],qhead,qtail;
pair<int,int> sg[500005];

signed main(){
	cin >> k >> n;
	for (int i = 1;i <= k;++i){
		string t;cin >> t;
		for (int j = 1;j <= k;++j)
			mp[i][j] = (t[j - 1] == '1');
	}
	cin >> s; s = ' ' + s;
	pw[0] = 1;
	for (int i = 1;i <= n;++i){
		a[i] = s[i] - 'a' + 1;
		pw[i] = pw[i - 1] * B;
	}
	for (int j = 1;j <= k;++j) rig[j][n + 1] = n;
	for (int i = n;i >= 1;--i){
		ri[i] = rig[a[i]][i + 1];
		for (int j = 1;j <= k;++j){
			if (mp[j][a[i]]) rig[j][i] = rig[j][ri[i] + 1];
			else rig[j][i] = i - 1;
		}
	}
	dep[n] = 1;
	hsh[n] = a[n];
	segm.init(n);
	qtail = 2000001;
	qhead = 2000002;
	dq[++qtail] = n;
	sg[n] = {n,n};
	segm.update(n,n,n);
	for (int i = n - 1;i >= 1;--i){
		nxt[i] = segm.qry(ri[i] + 1);
		dep[i] = dep[nxt[i]] + 1;
		hsh[i] = hsh[nxt[i]] * B + a[i];
		up[0][i] = nxt[i];
		for (int j = 1;j <= 18;++j)
			up[j][i] = up[j - 1][up[j - 1][i]];
		int eans = -1;
		while (qhead <= qtail && cmp(i,dq[qhead])){
			eans = qhead;
			++qhead;
		}
		if (eans != -1){
			sg[i] = {i,sg[dq[eans]].se};
			segm.update(sg[i].fi,sg[i].se,i);
			dq[--qhead] = i;
		} else{
			sg[i] = {i,i};
			segm.update(i,i,i);
			dq[--qhead] = i;
		}
	}
	int cur = 1;
	while (cur){
		cout << s[cur];
		cur = nxt[cur];
	}
	return 0;
}
```
:::
