难道我真的是弱智。。。

我们把所有的 $p_i-1$ 称为分界点，我们有结论：如果一个干草堆的数量 $x\ge$ 最近的分割点 $p+mxs^2$，那么接下来一定选若干个性价比最高的奶牛直到 $x'< p+mxs^2$。

我们把奶牛按照 $p_i$ 从小到大排序，枚举每一个奶牛 $i$，同时维护目前性价比最高的奶牛 $(s, c)。$处理 $x\in[p_i-1, p_i-1+mxs^2]$ 内的最优代价 $f_x$。$f_x$ 如何计算呢？如果 $x$ 的最优选择里包括了奶牛 $i$，那么 $f_x\gets f_{max(p_i-1, x-s_i)+c_i}$；如果不包括 $i$，那么根据上述结论，我们可以直接用前 $i-1$ 个奶牛处理得到的 $f'$ 数组的结果得到 $f_x$。有了 $mxs^2$ 个 $f_x$ 的值后我们就可以 $O(1)$ 算出所有 $y\in[p_i-1, p_{i+1}-2]$ 的 $f_y$ 了，那么于此同时双指针维护 $n$ 个询问，即可。

好像讲的有点抽象，可以看一下代码辅助理解：
```cpp
#include<bits/stdc++.h>
#define rep(i, j, k) for(int i=(j); i<=(k); ++i)
#define per(i, j, k) for(int i=(j); i>=(k); --i)
using namespace std;
#define int long long
const int N=5e5+3, inf=1e18;
struct node{int p, s, c;}b[N];
int n, a[N], res[N], id[N], m, V, s, c, g[N], f[N];
void cmax(int &a, int b){if(a<b) a=b;}
void cmin(int &a, int b){if(a>b) a=b;}

void run(){
  cin>>n;
  rep(i, 1, n) cin>>a[i], id[i]=i;
  cin>>m;
  rep(i, 1, m) cin>>b[i].p>>b[i].s>>b[i].c, --b[i].p;
  sort(b+1, b+m+1, [&](node a, node b){return a.p<b.p;});
  sort(id+1, id+n+1, [&](int x, int y){return a[x]<a[y];});
  int pos=1;
  V=1;
  rep(i, 1, m) V=max(V, b[i].s);
  V*=V;
  rep(i, 0, V) f[i]=g[i]=inf;
  s=c=-1;
  int lst=0;
  rep(i, 1, m){
    auto calc=[&](int x)->int {
      int res=0;
      if(x>lst+V){
        int p=(x-lst-V-1)/s+1;
        x-=p*s;
        res+=p*c;
      }
      return res+f[x-lst];
    };
    if(s==-1){
      s=b[i].s, c=b[i].c;
      f[0]=0;
      rep(i, 1, V) f[i]=f[max(0ll, i-s)]+c;
    } else{
      rep(j, 0, V) g[j]=calc(b[i].p+j), cmin(g[j], g[max(0ll, j-b[i].s)]+b[i].c);
      lst=b[i].p;
      if(s*b[i].c<b[i].s*c) s=b[i].s, c=b[i].c;
      rep(i, 0, V) f[i]=g[i], g[i]=inf;
    }
    while(pos<=n && (i==m || a[id[pos]]<b[i+1].p)){
      res[id[pos++]]=calc(a[id[pos]]);
    }
  }
  rep(i, 1, n) cout<<res[i]<<' ';
  cout<<'\n';
}

signed main(){
  cin.tie(0)->sync_with_stdio(0);
  int t; cin>>t;
  while(t--) run();
}

// 难道我真是弱智
