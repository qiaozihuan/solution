这题是可撤销并查集，每个并查集节点记录：`cnt[x]` 表示这个部落的存活的家族数量，`sz[x]` 表示这个并查集的节点数。注意这两个表达的是不一样的。我们使用一个 `idx[x]` 的数组记录家族 $x$ 对应的并查集节点。

五种操作的实现方法：

1. 合并操作。找到两个点的祖先 $u$ 和 $v$ 按大小合并即可，回滚时需要恢复 `fa[v]`，`sz[u]`，`cnt[u]`
2. 灭绝操作。找到这个点的祖先 $u$，使 `cnt[u]--`，这个点的 `idx` 变为 $0$，回滚时就是把 `cnt` 加回来，`idx` 恢复旧值。
3. 搬家操作。$a$ 要离开祖先 $u$，加入 $b$ 的祖先 $v$。那么这里我们需要注意不能直接搬过去，需要先把 $a$ 的点当成幽灵点，然后为 $a$ 新建一个节点，让新建节点以 $v$ 为父亲。
4. 查询是否为同一部落。直接查找祖先即可。
5. 查询数量。输出 `cnt` 即可。

代码：
```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
int n,m,op[1000005],a[1000005],b[1000005],fa[1000005],sz[1000005],cnt[1000005],idx[1000005],ans[1000005];
vector<int> e[1000005];
struct _{
	int type,x,y,z,p,q,r;
};
vector<_> vec;
int findx(int x){
	return fa[x] == x ? x : findx(fa[x]);
}
void modify(int x){
	if (op[x] == 1){
		if (!idx[a[x]] || !idx[b[x]]) return;
		int u = findx(idx[a[x]]),v = findx(idx[b[x]]);
		if (u == v) return;
		if (sz[u] < sz[v]) swap(u,v);
		vec.push_back({1,u,v,sz[u],cnt[u]});
		fa[v] = u;
		sz[u] += sz[v];
		cnt[u] += cnt[v];
	}else if (op[x] == 2){
		if (!idx[a[x]]) return;
		int u = findx(idx[a[x]]);
		vec.push_back({2,u,a[x],idx[a[x]]});
        cnt[u]--;
        idx[a[x]] = 0;
	}else if (op[x] == 3){
		if (!idx[a[x]] || !idx[b[x]]) return;
		int u = findx(idx[a[x]]),v = findx(idx[b[x]]);
		if (u == v) return;
		vec.push_back({3,u,v,a[x],idx[a[x]],sz[v],cnt[v]});
		cnt[u]--;
		idx[a[x]] = n + x;
		fa[n + x] = v;
		sz[v]++;
		cnt[v]++;
	}
}
void rollback(int x){
	while (vec.size() > x){
		_ tmp = vec.back();
		vec.pop_back();
		if (tmp.type == 1){
			fa[tmp.y] = tmp.y;
			sz[tmp.x] = tmp.z;
			cnt[tmp.x] = tmp.p;
		}else if (tmp.type == 2){
			cnt[tmp.x]++;
			idx[tmp.y] = tmp.z;
		}else if (tmp.type == 3){
			fa[idx[tmp.z]] = idx[tmp.z];
			idx[tmp.z] = tmp.p;
			cnt[tmp.x]++;
			sz[tmp.y] = tmp.q;
			cnt[tmp.y] = tmp.r;
		}
	}
}
void dfs(int x){
	int tmp = vec.size();
	if (x){
		modify(x);
		if (op[x] == 4) ans[x] = (!idx[a[x]] || !idx[b[x]]) ? 0 : (findx(idx[a[x]]) == findx(idx[b[x]]));
		else if (op[x] == 5) ans[x] = (!idx[a[x]]) ? 0 : cnt[findx(idx[a[x]])];
	}
	for (auto i : e[x]) dfs(i);
	rollback(tmp);
}
main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin >> n >> m;
	for (int i = 1;i <= m;i++){
		int k;
		cin >> op[i] >> k >> a[i];
		if (op[i] == 1 || op[i] == 3 || op[i] == 4) cin >> b[i];
		e[k].push_back(i);
	}
	for (int i = 1;i <= n;i++){
		fa[i] = idx[i] = i;
		sz[i] = cnt[i] = 1;
	}
	dfs(0);
	for (int i = 1;i <= m;i++) if (op[i] == 4) cout << (ans[i] ? "Yes\n" : "No\n");
	else if (op[i] == 5) cout << ans[i] << "\n";
	return 0;
}
```
