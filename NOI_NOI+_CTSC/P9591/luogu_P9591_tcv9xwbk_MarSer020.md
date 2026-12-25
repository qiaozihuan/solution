联考 $\text{T1}$ 放 $\text{Ad-hoc}$，没有一点素质。

$\Large\text{Solution}$

看到 $\text{Ad-hoc}$ 应该干什么？打表，启动！

（由于我太菜了，只会 $\Theta(2^n)$ 暴力打表，但是打得飞快/xyx）

首先可以把 $n,m\le 3$ 特判掉，这是很 naive 的。

然后看无解时有什么性质，发现一对 $n,m$ 无解当且仅当满足如下条件之一：

- $m>n$
- $m=n$ 且 $n\neq 2^k-2$
- $m=1$ 且 $n\neq 2^k-1$
- $m=n-1,n-2$ 且 $n=2^k-2$
- $m=n-1$ 且 $n$ 为奇数

（$k$ 为正整数且 $n,m\geq 3$）

然后我们就可以写出如下的 `checker`：

```cpp
bool check(int n,int m){
    if(n==1&&m==1)
        return 1;
    if(__builtin_popcount(n+1)==1)
        return n!=m;
    if(m==1)
        return 0;
    if(__builtin_popcount(n+2)==1){
        if(n==m+1||n==m+2)
            return 0;
        return 1;
    }
    if(n==m||(n==m+1&&n&1))
        return 0;
    return 1;
}
```

在这之后我们来观察最后一项，打出表长这样（以 $n=24$ 为例）：

```cpp
-1 16 16 16 16 16 16 16 16 16 16 16 16 16 16 18 18 20 20 22 22 24 24 -1
```

定义 $f_{x,y}$ 为 $n=x,m=y$ 时的一组答案，$t=2^{\lfloor\log_2 n\rfloor+1}$。 

发现前面 $m<16$ 的部分最后一项全部都是 $16$，大胆猜测有 $f_{n,m}=f_{\frac{t}{2}-1,m-1}+\frac{t}{2},m<\frac{t}{2}$，这种情况递归计算即可。

考虑 $n=t-1$ 的情况：

- 若 $m=n-1$，则 $f_{n,m}=f_{n-1,m}$
- 若 $m=n-2$，则 $f_{n,m}=\{x\mid x\in\left[2,m\right]\cup\{n\}\}$
- 若 $m=n-3$，则 $f_{n,m}=\{x\mid x\in\left[1,m-1\right]\cup\{n\}\}$
- 若 $m<n-3$，则 $f_{n,m}=f_{n-3,m}$

然后是 $n=t-2$ 的情况：

- 若 $m=n$，则 $f_{n,m}=\{x\mid x\in\left[1,m\right]\}$
- 若 $m\neq n$，则 $f_{n,m}=f_{n-2,m}$

再考虑 $n>m+2$ 的情况，此时注意到最后一项是 $\leq n-2$ 的，所以有 $f_{n,m}=f_{n-2,m},n>m+2$。

最后来看 $n-m\leq 2$ 的情况，设此时 $sum=t\oplus(\bigoplus_{i=1}^{n}i)$，则我们只需要去掉 $n-m$ 个满足异或和为 $sum$ 的数即可，故有：

- $n-m=1$ 时，取所有满足 $x\in\left[1,n\right],x\notin\{sum\}$ 的 $x$ 即可。
- $n-m=2$ 时：
	- 若 $\exists a\texttt{ s.t. }2^a=sum$，取所有满足 $x\in\left[1,n\right],x\notin\{1,sum+1\}$ 的 $x$ 即可。
    - 若 $\nexists a\texttt{ s.t. }2^a=sum$，设 $sum=2^a+2^b$，则取所有满足 $x\in\left[1,n\right],x\notin\{2^a,2^b\}$ 的 $x$ 即可。
	- 由于无解情况已经判断过了，所以 $sum$ 一定满足上述两个条件之一。

大力模拟即可，时间复杂度 $\Theta(\sum n)$。

$\Large\text{Code}$

```cpp
#include<bits/stdc++.h>
using namespace std;
int n,m,t;
vector<int>ans,f[5][5];
bool check(int n,int m){
    if(n==1&&m==1)
        return 1;
    if(__builtin_popcount(n+1)==1)
        return n!=m;
    if(m==1)
        return 0;
    if(__builtin_popcount(n+2)==1){
        if(n==m+1||n==m+2)
            return 0;
        return 1;
    }
    if(n==m||(n==m+1&&n&1))
        return 0;
    return 1;
}
void solve(int n,int m){
    if(n<=3){
        for(int x:f[n][m])
            ans.emplace_back(x);
        return;
    }
    if(m==1){
        ans.emplace_back(n);
        return;
    }
    int t=(1<<((int)log2(n)+1));
    if(m<(t>>1)){
        ans.emplace_back(t>>1),n=(t>>1)-1,m--,solve(n,m);
        return;
    }
    if(n==t-1){
        if(m>=n-3){
            if(m==n-1)
                for(int i=1;i<=m;i++)
                    ans.emplace_back(i);
            else if(m==n-2){
                for(int i=2;i<=m;i++)
                    ans.emplace_back(i);
                ans.emplace_back(n);
            }
            else if(m==n-3){
                for(int i=1;i<m;i++)
                    ans.emplace_back(i);
                ans.emplace_back(n);
            }
            return;
        }
        n-=3;
    }
    if(n==t-2){
        if(m==n){
            for(int i=1;i<=m;i++)
                ans.emplace_back(i);
            return;
        }
        n-=2;
    }
    if(n&1)
        n--;
    while(n-2>m)
        n-=2;
    int s=t-1,p=-1;
    for(int i=1;i<=n;i++)
        s^=i;
    if(n-m==1){
        for(int i=1;i<=n;i++)
            if(i!=s)
                ans.emplace_back(i);
        return;
    }
    for(int i=0;i<30;i++)
        if((s>>i)&1)
            p=i;
    if(__builtin_popcount(s)==1){
        for(int i=1;i<=n;i++)
            if(i!=1&&i!=s+1)
                ans.emplace_back(i);
        return;
    }
    p=1<<p;
    for(int i=1;i<=n;i++)
        if(i!=p&&i!=(s^p))
            ans.emplace_back(i);
}
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    cin>>t;
    f[1][1]={1},f[2][2]={1,2},f[3][1]={3},f[3][2]={1,2};
    while(t--){
        cin>>n>>m,ans.clear();
        if(!check(n,m)){
            cout<<"-1\n";
            continue;
        }
        solve(n,m);
        for(int x:ans)
            cout<<x<<' ';
        cout<<'\n';
    }
    return 0;
}
```
