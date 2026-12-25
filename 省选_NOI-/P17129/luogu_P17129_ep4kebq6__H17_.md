## 题目分析

首先假设确定了哪些位置操作怎么办？对于一些操作的段考虑其两边的数是 $x,y$，那么这一段数异或的贡献就是 $x\oplus y$。显然对于不变的位置你变了一定不优，需要变化的位置你需要挑选其中一个数完成变化（多余的变化一定得撤销回来，肯定不优）。这里为了方便我们认为 $a_0=a_{n+1}=0$ 而且必须不操作。

考虑一个简单的暴力 $f_i$ 表示 $0\sim i$ 强制 $i$ 不操作的答案。转移就是 $f_i=\min\limits_{j=0}^{i-1} f_j+(i-j-1)C+(a_i\oplus a_j)$。你发现这个贡献不能拆成只和 $i$ 有关和只和 $j$ 有关，因为有一项是异或。

我们先把可以拆的部分拆了 $(f_i-iC)=\min\limits_{j=0}^{i-1} (f_j-jC)-C+(a_i\oplus a_j)$。不如直接把 $f_i$ 的定义改成原来的值减去 $iC$，转移式子是 $f_i=\min\limits_{j=0}^{i-1} f_j-C+(a_i\oplus a_j)$。

其实后面优化的 trick 我不太熟练。首先你想要用某个东西维护这个 $f_j$ 肯定需要按照 $a_j$ 分类，然后就倒闭了。但你发现这样你要么存数的时候啥都不干，要么转移的时候啥都不干（这取决于你的分类是：$g_x$ 表示 $a_j=x$ 的最小 $f_j$ 还是 $f_j-C+(a_j\oplus x)$）。这个其实不太合适，你考虑异或每一位都独立，所以你类似根号分治、分块、折半搜索（我感觉这个和这些都比较像）的思想把前半部分和后半部分分开转移。

假设 $l_i,r_i$ 分别是 $a_i$ 的前后 $9$ 位。$g_{x,y}$ 表示 $l_i=x$ 的 $f_j-C+(r_j\oplus y)$。类似的转移的时候 $f_i=\min\limits_{l=0}^{2^9-1}g_{l,r_i}+(l\oplus l_i)\times 2^9$。

这样子时间就变成 $O(n\sqrt{V})$ 了。

## 代码

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
constexpr int N=1e5+2,V=1<<9,Inf=0x3f3f3f3f3f3f3f3f;
int T,n=N-2,x,l[N],r[N],f[N],g[V][V];
void init(){
    memset(g,0x3f,sizeof(g));
    for(int i=0;i<=n+1;i++)
        f[i]=Inf,l[i]=r[i]=0;
    return;
}
void task(){
    init();
    cin>>n>>x;
    for(int i=1,ai;i<=n;i++){
        cin>>ai;
        r[i]=ai-(l[i]=ai/V)*V;
    }
    f[0]=0;
    for(int rv=0;rv<V;rv++)
        g[l[0]][rv]=min(g[l[0]][rv],f[0]-x+(r[0]^rv));
    for(int i=1;i<=n+1;i++){
        for(int lv=0;lv<V;lv++)
            f[i]=min(f[i],g[lv][r[i]]+(l[i]^lv)*V);
        for(int rv=0;rv<V;rv++)
            g[l[i]][rv]=min(g[l[i]][rv],f[i]-x+(r[i]^rv));
    }
    println("{}",f[n+1]+(n+1)*x);
    return;
}
string program(){
    cin.tie(nullptr)->ios::sync_with_stdio(0);
    for(cin>>T;T;T--)
        task();
    return"H17";
}
string H17=program();
signed main(){
    return 0;
}
```
