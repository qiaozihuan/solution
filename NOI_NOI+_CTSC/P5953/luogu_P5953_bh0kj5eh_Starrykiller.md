其他题解我都看不懂，网上的题解也只有 $\Theta(1)$ 篇，所以为了造福后人来写篇题解。

分别考虑每种颜色。令 $f(i,j)$ 为以 $(i,j)$ 为**右下**顶点的 $k\times k$ 正方形内的颜色数。每个 $(i,j)$ 会给一个矩形区域内的 $f(i,j)$ 造成 $+1$ 的贡献，我们的目标就是：利用 $\texttt{std::multiset}$ 来维护贡献的区域，利用差分来维护贡献。

如果不考虑其他同颜色的元素的话，$(i,j)$ 会对 $x\in [i,i+k)$，$y\in [j,j+k)$ 内的 $f(x,y)$ 有 $+1$ 的贡献。直接扫描线是容易的。

问题是，现在可能会有同颜色的元素，导致贡献区间缩小。我们利用 $\texttt{std::multiset}$ 来维护已经有贡献的区间，然后令 $[i,i+k)$ 与已经有贡献的区间的补集取交集即可。

时间复杂度 $\Theta(nm\log nm)$，在洛谷和 POI 的官方评测机上均能通过。我也不知道为什么在 QOJ 上过不了，可能是常数原因。

```cpp
int n, m, k;
int a[MAXN][MAXN], s[MAXN][MAXN];
int mx, sum, now; 
vector<pair<int,int>> v[N];
multiset<pair<int,int>> st;

void work(int x, int l, int r, int t) {
    if (x>n) return;
    if (t==1) st.insert({l,r});
    int L=0, R=m+1;
    auto it=st.lower_bound({l,r});
    if (it!=st.begin()) L=prev(it)->second;
    if (next(it)!=st.end()) R=next(it)->first;
    L++, R--;
    L=max(L,l); R=min(R,r);
    if (L<=R) s[x][L]+=t, s[x][R+1]-=t;
    if (t==-1) st.erase(it);
}

void work(vector<pair<int,int>>& v) {
    int i=0, j=0;
    while(i<size(v)&&j<size(v)) {
        auto x1=v[i].first, x2=v[j].first+k;
        if (x1<=x2) work(x1,v[i].second,v[i].second+k-1,1), i++;
        if (x2<=x1) work(x2,v[j].second,v[j].second+k-1,-1), j++;
    }
    while (j<size(v)) work(v[j].first+k,v[j].second,v[j].second+k-1,-1), j++;
    st.clear();
}

signed main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr); cout.tie(nullptr);
    cin>>n>>m>>k;
    for (int i=1; i<=n; ++i) for (int j=1; j<=m; ++j) cin>>a[i][j], v[a[i][j]].push_back({i,j});
    for (int i=1; i<=1e5; ++i) if (v[i].size()) work(v[i]);
    for (int i=1; i<=n; ++i) {
        for (int j=1; j<=m; ++j)
            s[i][j]+=s[i][j-1];
        for (int j=1; j<=m; ++j)
            s[i][j]+=s[i-1][j];
    }
    for (int i=k; i<=n; ++i) for (int j=k; j<=m; ++j) sum+=s[i][j], mx=max(mx,s[i][j]);
    cout<<mx<<' '<<sum<<'\n';
}
```
