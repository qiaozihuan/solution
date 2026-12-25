首先我们考虑暴力：

```cpp
for(int i=1;i<=n;i++){
    for(int j=1;j*i<=n;j++){
        int k=i*j;
        b[k]+=a[i];
    }
}
```

这个时间复杂度为 $O(n\ln n)$，无法通过。

但是我们可以考虑优化。

我们思考，对于 $i,j$，$a_i,b_j$ 有关联的条件是什么？

根据题目描述，显然是 $i|j$。

已知 $n=\prod\limits_{i=1}^kp_i^{c_{n,i}}$ 我们不妨设 $P_{n}=\sum\limits_{i=1}^kc_{n,i}$，那么条件为 $\forall 1\le t\le k,c_{i,t}\le c_{j,t}$。

则 

$$b_k=\sum_{\forall 1\le t\le k,c_{i,t}\le c_{j,t}}a_i$$

我们考虑转移，

$$b_i=\sum_{\substack{P_i-P_j=1\\\forall 1\le t\le k,c_{i,t}\le c_{j,t}}}b_j$$

于是我们对于一个 $j$，可以枚举满足 $P_i-P_j=1,\forall 1\le t\le k,c_{i,t}\le c_{j,t}$ 的 $i$（这个很好做到，枚举 $i=j\cdot k$）即可完成。

```cpp
#include<bits/stdc++.h>
#define int unsigned int
using namespace std;
const int maxn=2e7+10;
int tot=0;
int a[maxn],seed,b[maxn],p[maxn];
bitset<maxn> isp;
inline int getnext(){
	seed^=seed<<13;
	seed^=seed>>17;
	seed^=seed<<5;
	return seed;
}
signed main(){
    ios::sync_with_stdio(0);cin.tie(0);
    int n;
    cin>>n>>seed;
    for(int i=1;i<=n;i++){
        b[i]=getnext();
    }
    isp.set();
    isp[1]=0;
    for(int i=1;i<=n;i++){
        if(isp[i]){
            for(int j=1;i*j<=n;j++){
                int k=i*j;
                isp[k]=0;
                b[k]+=b[j];//表示j对b产生了贡献
            }
        }
    }
    int x=0;
    for(int i=1;i<=n;i++)x^=b[i];
    cout<<x;
    return 0;
}

```

至于为什么是高维前缀和，我们发现条件 ${P_i-P_j=1,\forall 1\le t\le k,c_{i,t}\le c_{j,t}}$ 其实就是 $i$ 的质因数分解在 $j$ 的质因数分解的某一项的次数上加了 $1$，可以看作 $s_{c_1,c_2,\cdots,c_k}$ 与 $s_{c_1,c_2,\cdots c_t+1,\cdots ,c_k}$ 的关系。

详细的说，

$$s_{c_1,c_2,\cdots,c_k}=\sum_{i=1}^ks_{c_1,c_2,\cdots c_i-1,\cdots,c_k}$$
