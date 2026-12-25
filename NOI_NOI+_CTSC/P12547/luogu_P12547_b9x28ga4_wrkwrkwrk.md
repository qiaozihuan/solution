显然全部的 $1$ 必选。

考虑最大化剩下的 $-1$ 个数。

对单个序列 $b$，考虑写出所有的限制条件，设位置 $i$ 上放置 $r_i$ 个 $-1$，则：

$$
\begin{array}{l} 
  \left\{\begin{matrix} 
  \sum_{j=1}^i r_j &\leq& \min(pr^+_i,pr^-_i) \\ 
  \sum_{j=i+1}^n r_j &\leq& \min(tot^+-pr^+_i,tot^--pr^-_i) \\ 
0 &\leq r_i \leq& [b_i = -1]
\end{matrix}\right.    
\end{array} 
$$

其中 $pr^-_i,pr^+_i$ 表示前缀的 $-1,+1$ 个数。

设答案为 $m$，则：

$$

\begin{array}{l} 
  \left\{\begin{matrix} 
  m-\min(tot^+-pr^+_i,tot^--pr^-_i)\leq \sum_{j=1}^i r_j \leq& \min(pr^+_i,pr^-_i) \\ 
0 \leq r_i \leq [b_i = -1]
\end{matrix}\right.    
\end{array} 
$$

它满足如下形式：

$$
\begin{array}{l} 
  \left\{\begin{matrix} 
  p_i\leq \sum_{j=1}^i r_j \leq q_i \\ 
x_i \leq r_i \leq y_i
\end{matrix}\right.    
\end{array} 
$$



这种序列的有解条件[是](https://chatgpt.com/share/6832b080-17cc-8010-8d39-aebb5aa94c31)：

$$
\begin{aligned}
L_0 &= U_0 = 0,\\
L_i &= \max\bigl(p_i,\;L_{i-1} + x_i\bigr),\\
U_i &= \min\bigl(q_i,\;U_{i-1} + y_i\bigr)\\
\forall i,L_i &\leq U_i.
\end{aligned}\\
$$

当然这个条件是不好处理的，它等价于：

- $\forall i,x_i \leq y_i$
- $\forall i \leq j,p_i + \sum_{k=i+1}^{j} x_i \leq q_i$
- $\forall i \leq j,p_j \leq q_i + \sum_{k=i+1}^{j} y_i$

在这个问题中，第一个条件不用处理。

剩下的，我们列出来：

$$
\forall i \leq j,\\
  \left\{\begin{matrix} 
m-\min(tot^+-pr^+_i,tot^--pr^-_i)\leq& \min(pr^+_j,pr^-_j)\\
m-\min(tot^+-pr^+_j,tot^--pr^-_j) \leq &\min(pr^+_i,pr^-_i)+pr^-_j-pr^-_i
\end{matrix}\right.    

$$

这个是可以暴力拆开的（前面的 $\min$ 取得相反数变成 $\max$），我们得到如下：

$$
  \left\{\begin{matrix}

\begin{aligned}
& m \;\le\; tot^+ + pr^+_j - pr^+_i,\\
& m \;\le\; tot^+ + pr^-_j - pr^+_i,\\
& m \;\le\; tot^- + pr^+_j - pr^-_i,\\
& m \;\le\; tot^- + pr^-_j - pr^-_i,\\
& m \;\le\; tot^+ \;+\; pr^+_i \;-\; pr^+_j \;+\; pr^-_j \;-\; pr^-_i,\\
& m \;\le\; tot^+ + pr^-_j - pr^+_j,\\
& m \;\le\; tot^- + pr^+_i - pr^-_i,\\
& m \;\le\; tot^-.
\end{aligned}
\end{matrix}\right.  

$$

前 $4$ 个直接分别维护最小值，第 $5$ 个视作两个 $pr^-_j - pr^+_j$ 的差，求这个的最小值，这个可以直接维护（区间里的和区间外的无关，因为消掉了），剩下的重复了。

直接维护即可。

```cpp
#include<bits/stdc++.h>
using namespace std;
bool st;
namespace _wrk{;
#define int long long
struct node{
    int nump,numn,sum,minpr,maxpr,res;
    void init(int x){
        assert(x==1||x==-1);
        if(x==1){
            nump=1;numn=0;sum=1;minpr=0;maxpr=1;res=0;
        }else{
            nump=0;numn=1;sum=-1,minpr=-1;maxpr=0;res=0;
        }
    }
};
node operator+(node a,node b){
    return node{a.nump+b.nump,
        a.numn+b.numn,
        a.sum+b.sum,
        min(a.minpr,a.sum+b.minpr),
        max(a.maxpr,a.sum+b.maxpr),
        min({a.res,b.res,a.minpr+(-a.sum-b.maxpr)})
    };
}
int base[500005];
struct seg{
    int a[500005<<2];
    node b[500005<<2];
    void pushup(int now){
        b[now]=b[now<<1]+b[now<<1|1];
    }
    void init(int pos){
        b[pos].init(a[pos]);
    }
    void build(int now,int l,int r){
        if(l+1==r){
            a[now]=base[l];
            init(now);
            return;
        }
        int mid=(l+r)>>1;
        build(now<<1,l,mid);
        build(now<<1|1,mid,r);
        pushup(now);
    }
    node ge(int now,int l,int r,int L,int R){
        if(r<=L||R<=l)return {};
        if(L<=l&&r<=R){
            return b[now];
        }
        int mid=(l+r)>>1;
        return ge(now<<1,l,mid,L,R)+ge(now<<1|1,mid,r,L,R);
    }
    void flip(int now,int l,int r,int p){
        if(l+1==r){
            a[now]=-a[now];
            init(now);
            return;
        }
        int mid=(l+r)>>1;
        if(p<mid)flip(now<<1,l,mid,p);
        else flip(now<<1|1,mid,r,p);
        pushup(now);
    }
}seg;
signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0);cout.tie(0);
    int n,q;
    cin>>n>>q;
    for(int i=1;i<=n;i++)cin>>base[i];
    seg.build(1,1,n+1);
    while(q--){
        int op;
        cin>>op;
        if(op==1){
            int x;
            cin>>x;
            seg.flip(1,1,n+1,x);
        }else{
            int l,r;
            cin>>l>>r;
            auto w=seg.ge(1,1,n+1,l,r+1);
            int res=min(w.numn,w.nump);//显然两个相等的时候，i=j 最优
            res=min(res,w.numn+w.minpr);
            res=min(res,w.nump-w.maxpr);
            res=min(res,w.res+w.nump);
            cout<<res+w.nump<<'\n';
        }
    }
    return 0;
}
}
bool en;
signed main(){
          return _wrk::main();
}
```
