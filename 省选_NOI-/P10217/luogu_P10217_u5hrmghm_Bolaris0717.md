[前置知识](http://codeforces.com/problemset/problem/1117/C)

将位移拆成两类考虑：一类是风被动产生的，一类是人主动产生的。

前者我们以 $(x,y)$ 为起点考虑位移，后者以 $(0,0)$ 为起点考虑位移。

枚举 $m\bmod n$，记 $N=\lfloor\frac mn\rfloor$。

若存在余数为 $i$ 的合法步数，等价于存在正整数 $N$ 使得 $|Fx(N)| + |Fy(N)| \le Fn(N)$ ，其中 $Fx,Fy,Fn$ 均为关于 $N$ 的一次函数。具体地，记前 $i$ 步位移为 $s$，一轮 $n$ 步位移为 $S$，$Fx(N) = S_xN + s_x + T_x$，$Fy(N) = S_yN + s_y + T_y$，$Fn(N) =  knN + ki$。

将绝对值拆开解一元一次不等式即可求出 $N$ 的范围，从而得到余数为 $i$ 时的最小 $m$。

代码很短很好写。

```cpp
#define int long long
using pii=pair<int,int>;
il pii operator+(pii x,pii y){return pii(x.x+y.x,x.y+y.y);}
il pii operator+=(pii&x,pii y){return x=x+y;}
il pii operator-(pii x,pii y){return pii(x.x-y.x,x.y-y.y);}
il pii operator-=(pii&x,pii y){return x=x-y;}
il pii operator*(pii x,pii y){return pii(max(x.x,y.x),min(x.y,y.y));} // cap
il pii operator*=(pii&x,pii y){return x=x*y;}
const int inf=1LL<<60;
il void Solve()
{
  int n,k,X,Y;
  rd(n),rd(k),rd(X),rd(Y);
  pii d(X,Y),ds{};
  ve<pii>a(n);
  for(int i=0;i<n;++i) rd(a[i].x),rd(a[i].y),ds-=a[i];
  int ans=inf;
  for(int i=0;i<=n;++i) {
    pii fx(ds.x,d.x),fy(ds.y,d.y),fn(n*k,i*k),rag(0,inf);
    // |fx(N)| + |fy(N)| \le fn(N)
    auto F=[&](pii x)->pii // g(x) \ge 0 => x \in [l,r]
    {
      if(x.x) {
        if(x.x>0) return pii(ceil((db)-x.y/x.x),inf);
        else return pii(-inf,floor((db)-x.y/x.x));
      }
      else return x.y<0?pii(inf,-inf):pii(-inf,inf);
    };
    for(pii g:{fn-fx-fy,fn-fx+fy,fn+fx-fy,fn+fx+fy}) rag*=F(g);
    if(rag.x<=rag.y) {
      cn(ans,rag.x*n+i);
    }
    if(i<n) d-=a[i];
  }
  wrt(ans<inf?ans:-1,'\n');
  return;
}
```
