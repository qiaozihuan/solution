很不错的题啊！

先考虑 $2\times 10^5$ 的部分分。

首先，如果只有代价为 $1$ 的操作，那么问题是很好解决的：直接倍增就可以了。因为倍增的时候某一个区间不一定在终点处跳出去（比如说 $v=[2,10,1,\ldots]$ 那么第一步可以走到的区间是 $[0,2]$，然后第二步会从 $1$ 号位置跳出去），所以每一步倍增的时候还需要计算上一层的 ST 表。

因为本题存在代价为 $1,2$ 的两种操作，所以先考虑把代价为 $2$ 的操作给拆成两个代价为 $1$ 的操作，防止形如 $1+2+1$ 这样的操作序列无法倍增解决。

拆分的方式是容易的：把原图视为从下到上的一条链，那么在每个点右边建立一个虚点作为 $2$ 操作的第一步即可。

但是拆分完了又会导致一个问题：不管怎样给拆出来的点编号，每次跳完都无法得到一个完全连续的区间了。不过这个问题也是容易解决的，因为一个点跳 $k$ 步可以前往的点一定是原链上一个连续区间和新链上一个连续区间的并。记录这两个区间分别是什么即可。

这个做法的时间和空间复杂度都是 $O(n\log^2n)$ 的，因为为了依次解决每一个询问，不得不需要永久的存储 $\log n$ 个 ST 表。注意到后面的特殊性质分数不需要存储 ST 表，因此这个做法可以通过数据包 $4,5$，获得 $75$ 分。

那么正解的指向性就很明显了。前面的部分分遇到的唯一问题是空间开不下。所以考虑解决询问的时候倍增的每一层上一次性处理所有询问。具体的实现是：预处理部分不变，解决询问的时候，对于每个询问记录目前的代价总和，和使用当前代价可以跳的最远距离。接下来计算当前层的 ST 表，然后对于每一组询问分别尝试向前跳即可。最终时间复杂度 $O((n+m)\log^2n)$，空间复杂度 $O(n\log n)$，可以通过本题。

代码不是很好写。

```cpp
int n,m;
int F[2][20][500010],G[2][20][500010];
int stF[2][20][500010],stG[2][20][500010];
int getmaxF(int _,int l,int r){
  if(l>=n)return n-1;
  int s=std::__lg(r-l+1);
  return std::max(stF[_][s][l],stF[_][s][r-(1<<s)+1]);
}
int getmaxG(int _,int l,int r){
  if(l>=n)return n-1;
  int s=std::__lg(r-l+1);
  return std::max(stG[_][s][l],stG[_][s][r-(1<<s)+1]);
}
std::vector<int> solve(std::vector<int> &v, std::vector<int> &w, std::vector<std::pair<int,int>> &queries){
  n=v.size(),m=queries.size();
  std::vector<int>res(m);
  std::vector<pii>cur(m);
  rep(i,0,n-1){
    F[0][0][i]=std::min(i+v[i],n-1);
    F[1][0][i]=std::min(i+w[i],n-1);
    G[0][0][i]=G[1][0][i]=i;
  }
  rep(i,1,18){
    rep(j,0,n-1)rep(_,0,1)stF[_][0][j]=F[_][i-1][j],stG[_][0][j]=G[_][i-1][j];
    rep(_,0,1)rep(k,1,18)for(int j=0;j+(1<<k)-1<n;++j)
      stF[_][k][j]=std::max(stF[_][k-1][j],stF[_][k-1][j+(1<<k-1)]);
    rep(_,0,1)rep(k,1,18)for(int j=0;j+(1<<k)-1<n;++j)
      stG[_][k][j]=std::max(stG[_][k-1][j],stG[_][k-1][j+(1<<k-1)]);
    rep(j,0,n-1){
      int _F=getmaxF(0,j,F[0][i-1][j]),_G=getmaxG(0,j,F[0][i-1][j]);
      ckmax(_F,getmaxF(1,j,G[0][i-1][j]));
      ckmax(_G,getmaxG(1,j,G[0][i-1][j]));
      F[0][i][j]=_F,G[0][i][j]=_G;
    }
    rep(j,0,n-1){
      int _F=getmaxF(0,j+1,F[1][i-1][j]),_G=getmaxG(0,j+1,F[1][i-1][j]);
      ckmax(_F,getmaxF(1,j,G[1][i-1][j]));
      ckmax(_G,getmaxG(1,j,G[1][i-1][j]));
      F[1][i][j]=_F,G[1][i][j]=_G;
    }
    // rep(j,0,n-1)debug("%lld %lld %lld %lld\n",F[0][i][j],G[0][i][j],F[1][i][j],G[1][i][j]);
    // debug("\n");
    // fflush(stdout);
  }
  rep(i,0,m-1)cur[i].first=queries[i].first,cur[i].second=-1;
  nrep(i,18,0){
    rep(j,0,n-1)rep(_,0,1)stF[_][0][j]=F[_][i][j],stG[_][0][j]=G[_][i][j];
    rep(_,0,1)rep(k,1,18)for(int j=0;j+(1<<k)-1<n;++j)
      stF[_][k][j]=std::max(stF[_][k-1][j],stF[_][k-1][j+(1<<k-1)]);
    rep(_,0,1)rep(k,1,18)for(int j=0;j+(1<<k)-1<n;++j)
      stG[_][k][j]=std::max(stG[_][k-1][j],stG[_][k-1][j+(1<<k-1)]);
    rep(j,0,m-1){
      int _F=getmaxF(0,queries[j].first,cur[j].first),_G=getmaxG(0,queries[j].first,cur[j].first);
      if(cur[j].second!=-1){
        ckmax(_F,getmaxF(1,queries[j].first,cur[j].second));
        ckmax(_G,getmaxG(1,queries[j].first,cur[j].second));
      }
      if(_F>=queries[j].second)continue;
      res[j]|=(1<<i);
      cur[j]={_F,_G};
    }
    // rep(j,0,m-1)debug("%lld %lld %lld\n",cur[j].first,cur[j].second,res[j]);
    // fflush(stdout);
  }
  rep(i,0,m-1)if(cur[i].first!=queries[i].second)++res[i];
  return res;
}
```
