先思考 $O(nq)$ 做法。这个归位操作看起来十分杂乱，正难则反，尝试求解最终状态（全部在 $1$ 号柱子上）变回初始状态的最小步数。

考虑某个时刻，所有圆盘都位于同一根柱子上，不妨认为是 $1$ 号柱。从最底下的圆盘往上逐个考虑（对应到题目中是序列从右到左），若当前圆盘的目标位置是 $1$ 号柱，那么可以直接忽略它；否则，需要通过移动它上面的更小的圆盘，让它到达目标位置——若一开始所有圆盘在 $x$ 号柱上，最底下的圆盘要移到 $y(x\ne y)$ 号柱，那么更小的圆盘在操作之后都会跑到 $6-x-y$ 号柱上。

不妨设目标位置为 $2$ 号柱，那么经过若干次操作后，比它小的圆盘必须移动到 $3$ 号柱。根据汉诺塔的经典结论，设该圆盘上面有 $x$ 个小圆盘，那么将它移动到目标位置总共需要花费 $2^x$ 步（可以使用数学归纳法推导证明）。此时所有需要考虑的圆盘按照大小全部到了 $3$ 号柱上，接着考虑类似的流程，直到所有圆盘都归位为止。

尝试进行优化。需要做的事情是单点修改和区间询问，自然地去考虑维护区间信息——也即能不能针对这个流程，设计出一个对应的、可以合并的区间信息，使得这个信息大小不是很大，且具有较为良好的性质（例如结合律）。思考一下两个区间合并时，需要什么样的信息才能支持答案求解：两个子区间的答案肯定是必要的，其次还需要有区间的长度 $l$（右区间的答案需要乘以左区间对应的 $2^l$ 才能贡献到最终答案），而且还得维护将区间内所有圆盘归位之后，剩下的圆盘到了哪个柱子上（进一步得出，你还需要对于每个柱子，维护若该区间中所有圆盘初始时都位于该柱子上时，上述的信息分别是什么）。

整理可得，这种信息是具有结合律的，故选用线段树来维护。时间复杂度 $O(n+q\log n)$。

放代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef array<int,3> T;
const int N=1e5,P=998244353;
static int p2[N+1];
struct S{
  int l;
  array<int,3> s,e;
  S(int l=0,T s={0,0,0},T e={0,0,0})
    :l(l),s(s),e(e){}
}; // 信息
inline S gen(int x){
  array<int,3> s,e;
  for(int i=0;i<3;i++)
    s[i]=x!=i,e[i]=x==i?x:3^x^i;
  return S(1,s,e);
} // 根据 a[i] 生成对应信息
inline S op(S x,S y){
  if(!x.l)return y;
  if(!y.l)return x;
  array<int,3> s,e;
  for(int i=0;i<3;i++){
    s[i]=(1ll*y.s[i]*p2[x.l]+x.s[y.e[i]])%P;
    e[i]=x.e[y.e[i]];
  }
  return S(x.l+y.l,s,e);
} // 信息合并
class segtree{
  private:
    int k,m;
    vector<S> R;
    void pushup(int u){
      R[u]=op(R[u<<1],R[u<<1|1]);
    }
  public:
    segtree(vector<S> a){
      int n=a.size();
      k=__lg(n)+(__builtin_popcount(n)>1);
      R.resize((m=1<<k)<<1);
      copy(a.begin(),a.end(),R.begin()+m);
      for(int i=m-1;i;i--)
        pushup(i);
    }
    void set(int p,S x){
      R[p+=m]=x;
      for(int i=1;p>>i;i++)
        pushup(p>>i);
    }
    S prod(int l,int r){
      S cl,cr; l+=m,r+=m+1;
      while(l<r){
        if(l&1)cl=op(cl,R[l++]);
        if(r&1)cr=op(R[--r],cr);
        l>>=1,r>>=1;
      }
      return op(cl,cr);
    }
}; // 线段树
int main(){
  ios::sync_with_stdio(false);
  cin.tie(0); cout.tie(0);
  for(int i=p2[0]=1;i<=N;i++)
    p2[i]=p2[i-1]*2%P;
  int n,q; cin>>n>>q;
  vector<int> a(n);
  for(auto &i:a)cin>>i,i--;
  vector<S> b(n);
  for(int i=0;i<n;i++)
    b[i]=gen(a[i]);
  segtree t(b);
  while(q--){
    char op; cin>>op;
    if(op=='c'){
      int x,y; cin>>x>>y,a[--x]=--y;
      t.set(x,b[x]=gen(a[x]));
    } // 单点修改
    else{
      int l,r; cin>>l>>r,l--,r--;
      cout<<t.prod(l,r).s[0]<<'\n';
    } // 区间查询
  }
  return 0;
}
```
