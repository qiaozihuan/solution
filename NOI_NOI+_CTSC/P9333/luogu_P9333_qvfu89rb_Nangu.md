好题喵，非常推荐大家来做做。

以下记 $i$ 为主席的编号，$j$ 为副主席的编号。

考虑一个朴素的暴力：记 $c_k$ 表示第 $k$ 项提案在 $n$ 个议员中被同意的次数，每次枚举 $i, j$，将 $i, j$ 对 $c$ 数组的贡献减去，再暴力统计答案，时间复杂度是 $O(n^2m)$。

我们发现去掉任何一个议员对 $c_k$ 的贡献只有可能是 $0$ 或 $-1$。在枚举完 $i$ 后，记减掉 $i$ 的贡献后新的 $c$ 数组为 $b$，则：

1. $b_k>⌊\dfrac{n}{2}⌋$：不管 $j$ 的状态如何，这个议案肯定可以被批准。
2. $b_k=⌊\dfrac{n}{2}⌋$：只有 $j$ 表决否决票的时候，这个议案才可以被批准。
3. 其它情况，这个议案一定不可能被批准。

第二类情况这相当于给定一个集合 $S$，求除 $i$ 外 $n-1$ 个集合中与 $S$ 的交的元素个数的最大值。

这个问题有两种解决方法，一种是 FWT，但由于其同一编号的答案可能会进行多次转移，因此转移的时候需要判编号，比较麻烦。

另一种做法，设 $f_{i, j, k}$ 表示枚举了前 $i-1$ 位的贡献，此时前 $i-1$ 位的状态为 $j$，且只有后 $m-i$ 位状态为 $k$ 的议员被计算过了贡献。转移就枚举第 $i$ 位是否在最终的集合中，细节见代码。

最终复杂度：$O(nm+m2^m)$。

代码：
```cpp
#include<bits/stdc++.h>
#define rep(i, j, k) for(int i=(j); i<=(k); ++i)
#define per(i, j, k) for(int i=(j); i>=(k); --i)
using namespace std;
namespace DEBUG{
  template<class T> void _debug(const char *s, T x) {cout<<s<<'='<<x<<endl;}
  template<class F, class... Nxt> void _debug(const char *s, F x, Nxt... nxt){
  int d=0;
  while(*s!=',' || d) d+=*s=='(', d-=*s==')', cout<<*s++;
    cout<<'='<<x<<',';
    _debug(s+1, nxt...);
  }
  #define debug(...) _debug(#__VA_ARGS__, __VA_ARGS__)
} using namespace DEBUG;
using pa=pair<int, int>;
const int N=3e5+7, M=(1<<20)+3, inf=1e9;
int n, m, st, buc[22], sum, v[N];
pa f[21][M];
char s[N][22];
bool bit(int s, int k){return s>>k&1;}

pa operator+(const pa x, const int i){return pa(x.first+i, x.second+i);}
pa operator+(pa x, pa y){
  if(x.first<y.first) swap(x, y);
  x.second=max(x.second, y.first);
  return x;
}

signed main(){
  cin.tie(0)->sync_with_stdio(0);
  cin>>n>>m, st=(1<<m)-1;
  rep(i, 0, m) rep(j, 0, M-1) f[i][j]=pa(-inf, -inf);
  rep(i, 1, n){
    rep(j, 0, m-1){
      cin>>s[i][j];
      v[i]<<=1;
      if(s[i][j]=='0') v[i]|=1;
      else ++buc[j];
    }
    f[0][v[i]]=f[0][v[i]]+pa(0, -inf);
  }
  
  rep(i, 0, m-1){
    rep(s, 0, st){
      f[i+1][s]=f[i+1][s]+(f[i][s]+bit(s, i));
      f[i+1][s^1<<i]=f[i+1][s^1<<i]+f[i][s];
    }
  }

  rep(i, 1, n){
    sum=0;
    int x=0;
    rep(j, 0, m-1){
      int tmp=buc[j];
      if(s[i][j]=='1') --tmp;
      tmp-=n/2, x<<=1;
      if(tmp>=1) ++sum;
      else if(tmp==0) x|=1;
    }
    int y=__builtin_popcount(v[i]&x);
    if(f[m][x].first==y) sum+=f[m][x].second;
    else sum+=f[m][x].first;
    cout<<sum<<'\n';
  }
}
