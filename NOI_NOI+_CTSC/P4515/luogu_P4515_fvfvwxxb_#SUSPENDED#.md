### 题意：

平面直角坐标系中有一些等腰直角三角形，且直角边平行于坐标轴，直角顶点在右下方，求奇数次被覆盖的面积。$N\le10$。输入为 $x,y,r$，分别表示三角形顶点的坐标与三角形的边长。

### 思考：

看到数据范围，就肯定是优美的暴力。

这题思路很清奇。首先我们要先求出任意几个三角形面积的交，但我们知道两个之间的关系就行了，因为这样特殊的三角形最后的交必然一模一样（只是缩放了）。

为了算出面积的交，我们先考虑算出最后交的三角形的边长，因为这样子平方一下除以二就是面积。

我们还知道，交的边长关于 $x,y,r$ 一定是一次关系，至少是只有一次项，而且没有常数。我们不妨考虑这些三角形的 $y$ 都相等。不难发现，若有 $n$ 个三角形重叠，则数量上的贡献为 $(-2)^n-1$，具体证明归纳法。

dfs 一下即可。

代码：

```cpp
 #include<bits/stdc++.h>
  using namespace std;
  typedef long long int ll;
  const ll maxn=15;
  const ll inf=INT_MAX;
  ll max(ll x,ll y){return x>y?x:y;}
  ll x[maxn],y[maxn],r[maxn],n,ans;
  void dfs(ll s,ll maxx,ll maxy,ll maxc,ll g)
  {
     if(s==n+1)
     {
         if(g>=1)ans+=pow(-2,g-1)*max(0,maxc-maxx-maxy)*max(0,maxc-maxx-maxy);
         return;
     }
     dfs(s+1,maxx,maxy,maxc,g);
     dfs(s+1,max(maxx,x[s]),max(maxy,y[s]),min(maxc,x[s]+y[s]+r[s]),g+1);
 }
 int main()
 {
     ios::sync_with_stdio(false);
     cin>>n;
     for(int i=1;i<=n;++i)cin>>x[i]>>y[i]>>r[i];
     dfs(1,0,0,inf,0);
     cout<<fixed<<setprecision(1)<<double(ans)/2<<endl;
     return 0;
 }
```
[AC记录](https://www.luogu.com.cn/record/193376727)

管理大大幸苦了，求过。
