首先，很容易想到直接删掉两条割边，这种情况直接用 tarjan 找割边，假设删除的是 $(i,i+1)$，则产生的价值是 $2i(n-i)$，选最大的两个加起来就做完了。

然而，当 $m$ 稍微大一点的时候，WA 了。

原因很简单，还有几种情况，是删掉两条边后成为两个连通块。

第一种：一条原边上只有一条新边跨过。这时删掉原边和新边，答案为 $2i(n-i)$。这种情况可以通过数据结构判断，每加一条边就给 $a_i\sim b_i-1$ 都加一，当一条老边的端点值小于等于一的时候可行。

第二种：有一段区间没有向外面连的新边。此时断掉两条老边，答案为 $2len(n-len)$。判断可以用哈希，每条边的两个端点赋值一个随机值，当一个区间的值异或和为零，就一定可行。

代码：
```cpp
#include <bits/stdc++.h>
using namespace std;
long long findEdges(int n, vector<int> a, vector<int> b);
long long tot, id, dfn[500005], low[500005], dcc[500005], sz[500005], sum[500005], f[500005], h[500005];
vector<long long> g[500005], r[500005];
stack<long long> st;
mt19937_64 rd(time(0));
class Segment_Tree{
    private:
    struct node{
        long long  sum, tag;
    }tr[2000005];
    void push_up(long long id){
        tr[id].sum = tr[id * 2].sum + tr[id * 2 + 1].sum;
    }
    void push_down(long long id, long long l, long long r){
        long long mid = (l + r) / 2;
        tr[id * 2].sum += (mid - l + 1) * tr[id].tag;
        tr[id * 2].tag += tr[id].tag;
        tr[id * 2 + 1].sum += (r - mid) * tr[id].tag;
        tr[id * 2 + 1].tag += tr[id].tag;
        tr[id].tag = 0;
    }
    public:
    void update(long long id, long long l, long long r, long long cl, long long cr, long long k){
        if(cl <= l && r <= cr){
            tr[id].sum += (r - l + 1) * k;
            tr[id].tag += k;
            return;
        }
        push_down(id, l, r);
        long long mid = (l + r) / 2;
        if(cl <= mid) update(id * 2, l, mid, cl, cr, k);
        if(cr > mid) update(id * 2 + 1, mid + 1, r, cl, cr, k);
        push_up(id);
    }
    long long query(long long id, long long l, long long r, long long x){
        if(l == r) return tr[id].sum;
        push_down(id, l, r);
        long long mid = (l + r) / 2;
        if(x <= mid) return query(id * 2, l, mid, x);
        if(x > mid) return query(id * 2 + 1, mid + 1, r, x);
    }
};
Segment_Tree tr;
void tarjan(long long x, long long fa){
    dfn[x] = low[x] = ++tot;
    st.push(x);
    for(auto i : g[x]){
        if(i == fa) continue;
        if(!dfn[i]){
            tarjan(i, x);
            low[x] = min(low[x], low[i]);
        }
        else low[x] = min(low[x], dfn[i]);
    }
    if(dfn[x] == low[x]){
        id++;
        while(1){
            long long t = st.top();
            st.pop();
            dcc[t] = id;
            sz[id]++;
            if(t == x) break;
        }
    }
}
void dfs(long long x, long long fa){
    sum[x] = sz[x];
    f[x] = fa;
    for(auto i : r[x]){
        if(i == fa) continue;
        dfs(i, x);
        sum[x] += sum[i];
    }
}
long long findEdges(int n, vector<int> a, vector<int> b){
    long long m = a.size(), ans = 0;
    //双割边，找dcc，枚举割边，求答案
    for(long long i = 1; i < n; i++){
        g[i].push_back(i + 1);
        g[i + 1].push_back(i);
    }
    for(long long i = 0; i < a.size(); i++){
        if(a[i] > b[i]) swap(a[i], b[i]);
        tr.update(1, 1, n, a[i], b[i] - 1, 1);
        g[a[i]].push_back(b[i]);
        g[b[i]].push_back(a[i]);
    }
    tarjan(1, 0);
    for(long long i = 1; i <= n; i++){
        for(auto j : g[i]){
            if(dcc[i] == dcc[j]) continue;
            r[dcc[i]].push_back(dcc[j]);
        }
    }
    dfs(1, 0);
    if(id >= 2){
        multiset<long long> st;
        for(long long i = 2; i <= id; i++){
            st.insert(sum[i] * (n - sum[i]));
        }
        if(id == 2) ans = max(ans, *(--st.end()));
        else ans = max(ans, *(--st.end()) + *(----st.end()));
    }
    //中间选一段
    for(long long i = 0; i < m; i++){
    	long long x = rd();
    	h[a[i]] ^= x;
    	h[b[i]] ^= x;
	}
	for(long long i = 1; i <= n; i++) h[i] ^= h[i - 1];
	unordered_map<long long, vector<long long> > mp; 
	for(long long i = 1; i <= n; i++){
        auto it1 = lower_bound(mp[h[i]].begin(), mp[h[i]].end(), i - n / 2), it2 = upper_bound(mp[h[i]].begin(), mp[h[i]].end(), i - n / 2);
        if(it1 != mp[h[i]].end()) ans = max(ans, (i - *it1) * (n - i + *it1));
        if(it2 != mp[h[i]].begin()){
            it2--;
            ans = max(ans, (i - *it2) * (n - i + *it2));
        }
		mp[h[i]].push_back(i);
	}
    //两个包含的
    for(long long i = 1; i < n; i++){
        if(tr.query(1, 1, n, i) <= 1) ans = max(ans, i * (n - i));
    }
    return ans * 2;
}
```
