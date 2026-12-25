前置知识：$\operatorname{sg}$ 函数，整除分块。

本题中有多堆石子，由此可想到用 $\operatorname{sg}$ 函数解决问题。
### 整体思路：

算出石子数量为 $i$ 的石子堆的 $\operatorname{sg}$ 值，然后求出所有石子堆的 $\operatorname{sg}$ 函数的异或和。如果是 $0$ 则先手必败，否则先手必胜。


### $\operatorname{sg}$ 函数的求解
#### P（先手必败）状态的判定

显然，如果石子数量 $i<f$，那么 $\operatorname{sg}(i)=0$。

#### $i\ge f$ 时的 $\operatorname{sg}(i)$ 值：

我们考虑枚举分成的**堆数 $k$**。

根据题意我们最多会分成两种数量的石子。

- 一种数量为 $\lfloor {i\over k}\rfloor$，
这种石子总共有 $i \bmod k$ 堆。

- 另一种数量为 $\lfloor {i\over k}\rfloor+1$，
总共有 $k-i \bmod k$ 堆。

**因为是异或运算，所以我们只关心 $i \bmod k$ 和 $(k-i) \bmod k$ 的奇偶性。**

由此我们就可以求出 $\operatorname{sg}(i)$。

但这是个 $O(n^2)$ 的过程（这里的 $n=10^5$）。

**由于我们最终只关注奇偶，所以似乎做了大量无意义的工作。我们考虑优化，观察这些式子，你想到了什么？整数分块！**

对于相同的 $\lfloor {i\over k}\rfloor$，我们划为一类。

因为 $i \bmod k=i-k\times \lfloor {i\over k}\rfloor$，其中只有 $k$ 是变量，其余均为常量，由此可以进行转移。


### 代码如下：
本人代码效率不高，单看循环，复杂度仍然 $O(n^2)$，但因为所求 $\operatorname{sg}$ 值都不大，可以很快跳出循环，所以也能过。

事实上，由于询问量极小，完全可以记忆化搜索来避免求某些无用的值，不过出题人也可以开到 $10^7$ 的询问的。

如果真是那样，那就采用某些数据结构：如线段树来优化到 $O(n\log n)$。
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e5+5;
int f,n;
int a[N];
int sg[N];
bool b1[2],b0[2];
void cal1(int l,int r,int x,int d,bool b[]){
    b[0]=b[1]=0;//偶数，奇数
    for(int k=l;k<=min(l+1,r);k++){
        int num=x-k*d;
        b[num&1]=1;
    }
}
void cal0(int l,int r,int x,int d,bool b[]){
    b[0]=b[1]=0;//偶数，奇数
    for(int k=l;k<=min(l+1,r);k++){
        int num=-x+k*(d+1);
        b[num&1]=1;
    }
}
int up=1e5;
int in[N];
void init(){
    for(int i=f;i<=up;i++){
        int l=2;
        int x=i;
        while(x/l){
            int r=x/(x/l);
            int d=x/l;
            cal1(l,r,x,x/l,b1);
            cal0(l,r,x,x/l,b0);
            if(b1[1]&&b0[1]) in[sg[d]^(sg[d+1])]=i;
            if(b1[0]&&b0[1]) in[sg[d]]=i;
            if(b1[1]&&b0[0]) in[sg[d+1]]=i;
            if(b1[0]&&b0[0]) in[0]=i;
            l=r+1;
        }
        for(int j=0;j<=up+1;j++){
            if(in[j]!=i){
                sg[i]=j;break;
            }
        }
    }
}
signed main(){
    ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
    int T;
    cin>>T>>f;
    init();
    while(T--){
        cin>>n;
        int res=0;
        for(int i=1;i<=n;i++){
            cin>>a[i];
            res^=sg[a[i]];
        }
        if(res==0) cout<<"0 ";
        else cout<<"1 ";
    }
    return 0;
}
```
