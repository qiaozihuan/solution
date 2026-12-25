根号能过，而且并不慢，甚至比同机房巨佬的单 log 都快。

想一下分块的对象，把序列 $a$ 分块一看就是做不下去的。关键是修改每次只加 $1$，所以能直接算它对各个查询答案的影响。设 $f_k$ 为 $k$ 查询的答案，考虑对 $f$ 分块。

考虑修改操作怎么弄。如果你会打表的话，你可以发现对 $f$ 的增量是一个梯形，例如第一个样例：

```text
+1: 1 0 0 0 0 0
+5: 1 2 2 1 0 0
```

或者理性思考的话，假设要修改 $p$，原来的 $a_p = x$，则只有包含 $p$ 并且所有元素都 $\leq x$ 的窗口会受影响。找到 $x$ 的左边和右边第一个比它大的，假设为 $l$ 和 $r$，问题就变成了在 $(l, r)$ 内有多少个长度为 $k$ 且包含 $p$ 的窗口。

那么我们再设 $L = p - l$ 和 $R = r - p$，$u$ 是两者中的较小值，$v$ 是较大值，则有：

$$
\Delta f(k)=
\begin{cases}
k,&1\le k\le u,\\
u,&u<k\le v,\\
L+R-k,&v<k<L+R,\\
0,&k\ge L+R.
\end{cases}
$$

所以就能分块了，将修改操作视为加上三段一次函数，对于整块只需要存两个值 $c$ 和 $d$，表示这个块加上了 $cx + d$ 即可。

查询复杂度 $O(1)$，修改复杂度 $O(\frac{n}{B})$，没测过最优块长反正根号足够了。

实现中找到左边和右边第一个更大的值也可以用分块做，代码比较无脑。

:::success[Code]
```cpp
/***************
 - @GavinCQTD
***************/

#include <algorithm>
#include <cassert>
#include <cmath>
#include <fstream>
#include <iostream>
#include <stack>
#include <vector>
using namespace std;
using ll = long long;
using ull = unsigned long long;
using ld = long double;

ifstream fin("grass.in");
ofstream fout("grass.out");

int main(){
    int n,q;
    fin >> n >> q;
    vector<int> a(1+n);
    for(int i=1;i<=n;i++){
        fin >> a[i];
    }

    int B=sqrt(n),bcnt=n/B+(n%B==0?0:1);
    vector<int> bl(1+n),ql(1+bcnt),qr(1+bcnt);
    for(int i=1;i<=n;i++){
        bl[i] = (i-1)/B+1;
    }
    for(int i=1;i<=bcnt;i++){
        ql[i] = (i-1)*B+1;
        qr[i] = min(n,i*B);
    }

    vector<int> mx(1+bcnt),ls(1+n),rs(1+n);
    stack<int> st;
    for(int i=1;i<=n;i++){
        mx[bl[i]] = max(mx[bl[i]],a[i]);
        while(!st.empty()&&a[st.top()]<=a[i]){
            st.pop();
        }
        ls[i] = st.empty()?0:st.top();
        st.push(i);
    }
    while(!st.empty()){
        st.pop();
    }
    for(int i=n;i>=1;i--){
        while(!st.empty()&&a[st.top()]<a[i]){
            st.pop();
        }
        rs[i] = st.empty()?n+1:st.top();
        st.push(i);
    }

    vector<ll> f(3+n),ft1(3+n),ft2(3+n),dk(3+n),db(3+n);

    auto addd=[&](int l,int r,ll c,ll d){
        if(l>r){
            return;
        }
        dk[l] += c;
        dk[r+1] -= c;
        db[l] += d;
        db[r+1] -= d;
    };
    for(int i=1;i<=n;i++){
        int l=i-ls[i],r=rs[i]-i,u=min(l,r),v=max(l,r);
        addd(1,u,a[i],0);
        addd(u+1,v,0,1ll*a[i]*u);
        addd(v+1,l+r-1,-1ll*a[i],1ll*a[i]*(l+r));
    }
    ll c=0,d=0;
    for(int i=1;i<=n;i++){
        c += dk[i];
        d += db[i];
        f[i] = c*i+d;
    }

    auto add=[&](int l,int r,ll c,ll d){
        if(l>r){
            return;
        }
        int lb=bl[l],rb=bl[r];
        if(lb==rb){
            for(int i=l;i<=r;i++){
                f[i] += c*i+d;
            }
            return;
        }
        for(int i=l;i<=qr[lb];i++){
            f[i] += c*i+d;
        }
        for(int i=ql[rb];i<=r;i++){
            f[i] += c*i+d;
        }
        for(int i=lb+1;i<rb;i++){
            ft1[i] += c;
            ft2[i] += d;
        }
    };

    auto getl=[&](int p){
        for(int i=p-1;i>=ql[bl[p]];i--){
            if(a[i]>a[p]){
                return i;
            }
        }
        for(int b=bl[p]-1;b>=1;b--){
            if(mx[b]<=a[p]){
                continue;
            }
            for(int i=qr[b];i>=ql[b];i--){
                if(a[i]>a[p]){
                    return i;
                }
            }
        }
        return 0;
    };

    auto getr=[&](int p){
        for(int i=p+1;i<=qr[bl[p]];i++){
            if(a[i]>a[p]){
                return i;
            }
        }
        for(int b=bl[p]+1;b<=bcnt;b++){
            if(mx[b]<=a[p]){
                continue;
            }
            for(int i=ql[b];i<=qr[b];i++){
                if(a[i]>a[p]){
                    return i;
                }
            }
        }
        return n+1;
    };

    while(q-->0){
        char op;
        int k;
        fin >> op >> k;
        if(op=='?'){
            fout << f[k]+ft1[bl[k]]*k+ft2[bl[k]] << "\n";
        }
        else{
            int l=k-getl(k),r=getr(k)-k,u=min(l,r),v=max(l,r);
            add(1,u,1,0);
            add(u+1,v,0,u);
            add(v+1,l+r-1,-1,l+r);
            a[k]++;
            mx[bl[k]] = max(mx[bl[k]],a[k]);
        }
    }

    return 0;
}

```
:::
