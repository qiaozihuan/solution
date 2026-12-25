考虑第一位怎么确定。

$f_{u,i}$ 表示 $u$ 子树中，让最小字典序 $\ge i$ 的最小代价。
转移类似归并排序是容易的。

然后在 $f_1$ 数组上二分即可知道首位取值。

取完首位后，原树会被割成若干个规模更小的满二叉树。递归求解即可。

具体地，贪心地，我们找到首位对应的叶子，先扣去最小代价，然后不断跳父亲，如果从左子树到达父亲，就考虑一下父亲是否必须被点亮，然后求解自己兄弟的子问题即可。

记得及时更新代价。

复杂度 $O(n2^n)$。

```cpp
const LL infll=1ll<<60;
il void Solve()
{
  int n;rd(n);
  int m=1<<n,M=m<<1;
  ve<int>p(m|1);
  ve<LL>a(M);
  ve<ve<int>>b(M);
  for(LL&x:a) rd(x);
  for(int i=m;i<M;++i) p[--a[i]]=i;
  ve<ve<LL>>f(M);
  #define ls (u<<1)
  #define rs (ls|1)
  function<void(int)>dfs=[&](int u)
  {
    if(u>=m) {
      f[u]=ve<LL>{0,infll},b[u].pb(a[u]);
      return;
    }
    dfs(ls),dfs(rs),b[u].resize(b[ls].size()+b[rs].size());
    f[u].assign(b[u].size()+1,infll);
    auto _=[&]
    {
      int p=0;
      ve<pii>a(b[u].size());
      for(int i=0;i<b[ls].size();++i) a[p++]=pii(b[ls][i],i);
      for(int i=0;i<b[rs].size();++i) a[p++]=pii(b[rs][i],~i);
      return sort(all(a)),a;
    }();
    int c[3]{};
    for(auto[w,id]:_) {
      if(id>=0) {
        cn(f[u][c[2]],f[ls][c[0]]+min(a[u],f[rs][c[1]]));
      }
      else {
        cn(f[u][c[2]],f[ls][c[0]]+f[rs][c[1]]);
      }
      ++c[id<0],b[u][c[2]++]=w;
    }
    for(int i=f[u].size()-1;i;--i) cn(f[u][i-1],f[u][i]);
    return;
  };
  dfs(1);
  #undef ls
  #undef rs
  function<ve<int>(int,LL&)>solve=[&](int u,LL&K)
  {
    if(u>=m) return ve<int>{a[u]};
    int it=upper_bound(all(f[u]),K)-begin(f[u]);
    ve<int>ans{b[u][--it]};
    K-=f[u][it];
    for(int v=p[ans[0]];v^u;v>>=1) {
      LL c=f[v^1][upper_bound(all(b[v^1]),ans[0])-begin(b[v^1])];
      if(v&1) K+=c;
      else {
        K+=min(a[v>>1],c);
        if(c>K) K-=a[v>>1];
      }
      for(int x:solve(v^1,K)) ans.pb(x);
    }
    return ans;
  };
  for(int x:solve(1,a[0])) wrt(x+1,' ');
  wrt('\n');
  return;
}
```

[$\color{green}{\checkmark}$](https://www.luogu.com.cn/record/149854481)
