最优策略一定是先把所有要代价的朋友交完，然后剩下的全部不花费代价。

那么只需考虑给定不花费代价的项目判断合法。

按 $a_i$ 从大到小排序，显然有需要满足第 $i$ 个不花费代价的朋友 $x$ 要 $a_x \le n-i$。

直接贪心，维护不花费代价的朋友集合即可。

```cpp
void Solve() {
  int n; cin>>n;
  LL s=0;
  ve<pii>a(n); for(auto&[x,y]:a) cin>>x>>y,s+=y;
  sort(rll(a));
  multiset<int>S;
  for(auto[x,y]:a) {
    S.ep(y);
    if(n-Sz(S)<x) S.erase(begin(S));
  }
  cout<<(s-accumulate(all(S),0LL))<<'\n';
  return;
}
```
