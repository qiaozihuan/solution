## 前言

根本就没有这样的题 #2。。

犇里有人问这题做法看到的这道题，终于找到时间写了，但我忘了谁发的了。

## Solution

题意太诡异了，重写一下：把若干组底数和增量划分成两组，初始价值是底数，同一组内可以任意增加它所包含的增量价值，问最后能不能使得两组的价值相等。

显然我们可以把每组的价值对所有 $R$ 的 $\operatorname{lcm}$ 取模，不改变可行性，现在我们只关心两组价值的差。

注意到我们并不在意具体选择的是什么增量，也就是同一组内的增量可以随意线性组合。

线性组合作差，由裴蜀定理，我们有结论：最小增量单位是所有 $R$ 的 $\gcd $，记这个数为 $g$。

---

最小增量是 $g$ 这个结论非常强，不管原本的差是多少，我们都可以对其中一组增加 $g$，在不改变模 $g$ 意义的前提下随意修改这些数。

现在可以把问题转化成：将所有的 $G$ 分成两组，要求两组在模 $g$ 意义下相等。

---

这个直接做可以大力 `bitset`，但这题 TL 500ms，冲不过去，不建议尝试。

重新从背包的角度考虑，再根据经典结论，我们观察到，不同的 $G$ 值只有 $O(\sqrt V)$ 种。

把这些本质不同的 $G$ 值提出来，做一次可行性的多重背包即可。

这个背包还得用单调队列优化，二进制分组带个 $\log $ 我也不知道能不能冲过去。

最后检查是否存在这样的分组方式即可，需要注意一些 corner，写在代码里了。

时间复杂度 $O(V\sqrt V)$。原来这个能跑过去啊。

## Code

:::success[代码]
```cpp
#include<bits/stdc++.h>
#define inf 0x3f3f3f3f
#define infll 0x3f3f3f3f3f3f3f3fll
#define uint unsigned int
#define ulong unsigned long
using namespace std;

int n;
int a[200010],b[200010];
int bkt[200010];

bool f[200010],g[200010];

int main(){
    cin.tie(0)->sync_with_stdio(false);
    
    cin>>n;
    for(int i=1;i<=n;i++) cin>>a[i]>>b[i];

    int gh=0,sum=0;
    for(int i=1;i<=n;i++) gh=gcd(gh,b[i]),sum+=a[i],bkt[a[i]]++;

    f[0]=true;
    for(int v=1;v<=sum;v++) if(bkt[v]){
        copy(f,f+sum+1,g),fill(f,f+sum+1,false);
        for(int r=0;r<v;r++){
            int lst=-inf;
            for(int i=r;i<=sum;i+=v){
                if(g[i]) lst=i;
                f[i]=((i-lst)/v<=bkt[v]);
            }
        }
    }

    bool flg=false,h0=false;
    for(int v=1;v<sum;v++) flg|=((v+v)%gh==sum%gh&&f[v]);
    for(int i=1;i<=n;i++) h0|=(a[i]==0);

    flg|=(n>=2&&h0&&sum%gh==0);

    if(flg) cout<<"Y\n";
    else cout<<"N\n";
    
    # ifdef KarmaticEnding
    cerr<<"\n\033[1;38;2;234;200;225mUsed time: "<<clock()*1.0/CLOCKS_PER_SEC<<"s.\033[0m\n";
    # endif
    return 0;
}
```
:::
