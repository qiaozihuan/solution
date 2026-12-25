设 $E_{ij}=[j\in S_i]$。不妨加强条件，要求 $E_{ij}=E_{ji}$，且 $E_{ii}=0$。现在转化为构造一张 $n$ 个点的图，满足不存在子图是四元环，也等价于不存在子图是 $K_{2,2}$。

设 $p$ 是最大的质数，满足 $p^2\le n$。这是一个经典问题：构造 $p^2-1$ 个点的图，满足不包含 $K_{2,2}$，并最大化边数。将一个点表示为一个二元组 $(a,b)$，其中 $0\le a,b<p$，且 $a+b>0$。考虑让 $(a,b)$ 和 $(x,y)$ 之间有边当且仅当 $ax+by\equiv 1\pmod p$ 且 $(a,b)\ne (x,y)$，边数取到最大值 $\frac{(p-1)p(p+1)}2$。

证明：

若存在 $K_{2,2}$，设左部点为 $(a_1,b_1),(a_2,b_2)$。联立 $a_1x+b_1y\equiv 1\pmod p$，$a_2x+b_2y\equiv 1\pmod p$，这个方程组有唯一解，所以矛盾。


（补充）$n=p^2-1$ 时的最优性证明：

当 $p=2$ 时显然成立。

若 $p>2$，设 $n=p^2-1$，设 $c_i=\sum_{j=1}^n[i\in S_j]$。

$\sum_{i=1}^nC_{c_i}^2=\sum_{1\le i<j\le n}|S_i\cap S_j|\le \frac{n(n-1)}2$

考虑调整，如果存在 $c_j-c_i\ge 2$，将 $c_i,c_j$ 变为 $c_i+1,c_j-1$，$\sum c_i$ 不变，且 $\sum C_{c_i}^2$ 变小。所以当 $|c_i-c_j|\le 1$ 时，即 $c=\{p,p,p,...\}$ 时，$e=\frac12\sum c_i$ 取到最大值 $\frac{p(p^2-1)}2$。

注意特判 $n=4$，如果使用上面的方法只能构造 $6$ 条边。

```cpp
#include<bits/stdc++.h>
bool Mbg;
using namespace std;

int n,L;
bool chk(int p){
    for(int i=2;i*i<=p;i++)if(p%i==0)return 0;
    return 1;
}
bool e[2550][2550];
signed main(){
    cin>>n;
    if(n==4){
        cout<<"1100\n0011\n1010\n0101\n";
        return 0;
    }
    int p=sqrtl(n);
    while(!chk(p))--p;
    for(int a=0;a<p;a++){
        for(int b=0;b<p;b++){
            for(int x=0;x<p;x++){
                for(int y=0;y<p;y++){
                    if((a*x+b*y)%p==1){
                        e[a*p+b][x*p+y]=1;
                    }
                }
            }
        }
    }
    for(int i=0;i<n;i++){
        for(int j=0;j<n;j++)cout<<e[i][j];
        cout<<'\n';
    }
}
```
