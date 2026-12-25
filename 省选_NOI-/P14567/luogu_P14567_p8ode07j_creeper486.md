我们考虑对于每个颜色如何找出覆盖该颜色的合法区间 $S_i$。

设颜色 $i$ 第一次出现的位置为 $fst_i$，最后一次出现的位置为 $lst_i$，则合法区间 $S_i$ 至少 $[fst_i, lst_i]$ 这一段。

接下来我们把区间向外扩展，每次向左扩展到区间内最小的 $fst_i$，向右到区间内最大的 $lst_i$，直到不能向外扩展为止。但这样做时间复杂度是不对的，无法通过 hack 数据。

我们考虑用两个并查集维护联通的颜色，对于每个颜色 $i$，我们将它 $S_i$ 内最小的 $fst$ 所对应的颜色相连，将它与 $S_i$ 内最大的 $lst$ 所对应的颜色相连。

为什么这样是对的？因为每个颜色如果不向外连就说明它本身就是最大区间，当它一直向外连接时一定会连接到端点上。

由于 $f_i$ 单调不减，不难证明一个被包含的区间一定优于包含它的区间，忽略掉这些无用的区间后，所有区间长度是 $O(N)$ 的。

可以用反证法证明计算的合法区间是两两不交的。排一遍序后即可找出所有最小区间，对最小区间暴力计算权值取最小值即可。

AC 代码：

```cpp
#include<bits/stdc++.h>
typedef long long Int;
typedef std:: pair<Int, Int> pInt;
constexpr Int MAXN = 1000000;
constexpr Int INF = LLONG_MAX;
Int N, C[1 + MAXN], V[1 + MAXN], D[1 + MAXN], fst[1 + MAXN], lst[1 + MAXN], vis[1 + MAXN], F[1 + MAXN];
pInt cover[1 + MAXN];
inline pInt merge(pInt A, pInt B){
	return std:: make_pair(std:: min(A.first, B.first), std:: max(A.second, B.second));
}
Int find(Int X){
	if (F[X] == X) return X;
	return F[X] = find(F[X]);
}
struct Info{
	Int maxe, mine;
	inline Info operator+(Info ot){
		Info res;
		res.maxe = std:: max(maxe, ot.maxe);
		res.mine = std:: min(mine, ot.mine);
		return res;
	}
};
struct Segt{
	Info data[MAXN << 2 | 1];
	void build_tree(Int p, Int l, Int r){
		if (r - l <= 1){
			data[p].mine = fst[C[l]], data[p].maxe = lst[C[l]];
			return ;
		}
		Int mid = (l + r) >> 1, ls = p << 1, rs = p << 1 | 1;
		build_tree(ls, l, mid);
		build_tree(rs, mid, r);
		data[p] = data[ls] + data[rs];
	}
	Info query(Int p, Int l, Int r, Int ql, Int qr){
		if (ql <= l && r <= qr) return data[p];
		Int mid = (l + r) >> 1, ls = p << 1, rs = p << 1 | 1;
		if (ql < mid && mid < qr) return query(ls, l, mid, ql, qr) + query(rs, mid, r, ql, qr);
		else if (ql < mid) return query(ls, l, mid, ql, qr);
		else return query(rs, mid, r, ql, qr);
	}
} seg;
inline Int cal(pInt X){
	Int res = 0;
	for (Int i = 1, j = X.first ; j <= X.second ; i++, j++){
		res += D[i] * V[j];
	}
	return res;
}
int main(){
	std:: ios:: sync_with_stdio(false);
	std:: cin.tie(nullptr);
	std:: cin >> N;
	for (Int i = 1 ; i <= N ; i++) std:: cin >> C[i], F[i] = i;
	for (Int i = 1 ; i <= N ; i++) std:: cin >> V[i];
	for (Int i = 1 ; i <= N ; i++) std:: cin >> D[i];
	for (Int i = 1 ; i <= N ; i++){
		if (fst[C[i]] == 0) fst[C[i]] = i;
		lst[C[i]] = i;
	}
	seg.build_tree(1, 1, N + 1);
	std:: vector<pInt> sm;
	for (Int i = 1 ; i <= N ; i++){
		if (fst[i] != 0){
			cover[i].first = fst[i], cover[i].second = lst[i];
			Info tmp = seg.query(1, 1, N + 1, fst[i], lst[i] + 1);
			F[find(C[tmp.mine])] = find(i), F[find(C[tmp.maxe])] = find(i);
		}
	}
	for (Int i = 1 ; i <= N ; i++)
		if (fst[i] != 0)
			cover[find(i)] = merge(cover[find(i)], cover[i]);
	for (Int i = 1 ; i <= N ; i++){
		if (!vis[find(i)] && fst[i] != 0){
			sm.emplace_back(cover[find(i)]);
			vis[find(i)] = true;
		}
	}
	Int ans = INF; 
	std:: sort(sm.begin(), sm.end());
	for (Int i = 0 ; i < (Int)sm.size() ; i++){
		if (i != (Int)sm.size() - 1 && sm[i].second > sm[i + 1].second){
			continue;
		}
		ans = std:: min(ans, cal(sm[i]));
	}
	std:: cout << ans << '\n';
	return 0;
}

```

假了踢我。
