优雅计数。

首先刻画 $0$ 级偏值的，其实质是求失配括号数。

再考虑 $k$ 次迭代的意义，考虑对一个区间 $[l,r]$ 计算其贡献系数，显然是在 $l$ 左边放 $k-1$ 个左端点，$r$ 右边放 $k-1$ 个右端点，这是两个组合数，用乘法原理合并，由此容易得到一个，枚举 $l$，扫 $r$ 的平方做法。

用扫描线优化没有什么前途，尝试重新拆贡献，考虑一个括号作为失配括号的贡献系数。

不妨考虑括号 $i$，其为左括号，考虑最小的 $j$ 使 $[i,j]$ 为合法括号串（若不存在则令 $j=n+1$），那么 $i$ 的贡献区间就是在 $i$ 左边放 $k$ 个左端点，$[i,j)$ 中放至少一个右端点，$i$ 右边共放 $k$ 个右端点。$i$ 左边是一个组合数，$i$ 右边可以写成总数减去不合法的容斥型，是两个组合数相减。由此得到一个简单线性做法。

细节看代码。

```cpp
namespace BF
{
  il Mi Solve(int n,int k,string&s)
  {
    Mi ans=0;
    for(int l=0;l<n;++l) {
      int cnt=0,res=0;
      for(int r=l;r<n;++r) { // [0,l) & [l,r] & (r,n)
        if(s[r]=='(') ++cnt;
        else {
          if(!cnt) ++res;
          else --cnt;
        }
        ans+=Z.C(l+k-1,k-1)*(res+cnt)*Z.C(n-r-1+k-1,k-1);
      }
    }
    return ans;
  }
}
il void Solve()
{
  int n,k;rd(n),rd(k);
  string s;rd(s);
  // wrt(BF::Solve(n,k,s),'\n');
  stack<int>S;
  Mi ans=0;
  const auto F=[&](int x){return Z.C(x+k-1,k);};
  for(int i=0;i<n;++i) {
    if(s[i]=='(') S.ep(i);
    else if(S.size()) {
      int j=S.top();
      S.pop();
      // [0,j], [j,i), [i,n)
      ans+=F(j+1)*(F(n-j)-F(n-i));
    }
  }
  for(;S.size();S.pop()) {
    int j=S.top(),i=n;
    ans+=F(j+1)*(F(n-j)-F(n-i));
  }
  for(int i=n-1;~i;--i) {
    if(s[i]==')') S.ep(i);
    else if(S.size()) {
      int j=S.top();
      S.pop();
      // [0,i], (i,j], [j,n)
      ans+=F(n-j)*(F(j+1)-F(i+1));
    }
  }
  for(;S.size();S.pop()) {
    int j=S.top(),i=-1;
    ans+=F(n-j)*(F(j+1)-F(i+1));
  }
  wrt(ans,'\n');
  return;
}
```

[$\color{green}{\checkmark}$](https://www.luogu.com.cn/record/158960451)
