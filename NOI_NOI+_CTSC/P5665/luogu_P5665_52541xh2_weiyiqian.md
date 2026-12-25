[传送门](https://www.luogu.com.cn/problem/P5665)

---

看到划分，可以想到去暴力 dp。$f_i$ 表示前 $i$ 个数划分方案的权值，$g_i$ 表示前 $i$ 个数的最优划分方案最后一段数的和，$s_i$ 表示 $a$ 序列的前缀和，于是就有
$$
f_i=\min_{0\le j<i,g_j\le s_i-s_j}\{f_j+(s_i-s_j)^2\}
$$
这个做法是 $O(n^2)$ 的，能拿到 64pts 的好成绩！


---

接下来考虑如何优化。

仔细思考一下，想到一个性质：$(a+b)^2\ge a^2+b^2$，所以分段分得越多越好。

考虑这样一个情况：对于一段区间，左边有和为 $sum_L$ 的一段，右边有和为 $sum_R$ 的一段，中间有和为 $x$ 的一段，且 $sum_L+x\le sum_R$，那么我们应该将 $x$ 放到哪一边呢？

稍微计算一下即可：
$$
\begin{align*}
(sum_L+x)^2+sum_R^2&=sum_L^2+2sum_L\cdot x+x^2+sum_R^2\\
&<sum_L^2+(x+sum_R)^2\\
&=sum_L^2+x^2+2sum_R\cdot x+sum_R^2
\end{align*}
$$
所以应该放到左边。

这个性质启发我们去贪心地进行状态转移，即状态转移的决策点 $j$ 越大越好，也就是找到最大的 $j$ 使得 $s_i-s_j\ge g_j$。

移向后得到 $s_i\ge s_j+g_j$。
1. 由于 $s_{i+1}\ge s_i\ge s_j+g_j$，$j$ 也能作为 ${i+1}$ 的决策点，而 $j$ 之前 $s_{j'}+g_{j'}\le s_j+g_j$ 的决策点 $j'$ 就一定不会作为 $i+1$ 的决策点。
2. 若有两个决策点 $j1>j2$ 且 $s_{j1}+g_{j1}\le s_{j2}+g_{j2}$，则 $j1$ 一定是更优的，$j2$ 一定不会被选。

结合以上两点我们就能用单调队列来优化 dp，将没有用的决策点从单调队列中弹出，这样就能 $O(1)$ 地进行状态转移。总时间复杂度 $O(n)$。


---

由于该题的数据规模达到~~惊人的~~ $4\times 10^7$，并且最后答案有可能爆`long long`，所以需要优化一下空间。转移时不记录 dp 值，只记录转移的决策点，最后开`__int128`的变量计算答案即可。

代码：
```cpp
#include<bits/stdc++.h>
#define LL unsigned long long
#define gc() getchar()
using namespace std;
const int N=4e7+10,mod=1<<30;
int n,type;
LL s[N];
int q[N],hh,tt=-1,g[N];
int read(){
    int x=0,f=1;
    char ch=gc();
    for(;!isdigit(ch);ch=gc()) if(ch=='-') f=-1;
    for(;isdigit(ch);ch=gc()) x=x*10+ch-'0';
    return x*f;
}
void out(__int128 x){
    if(x>9) out(x/10);
    putchar(x%10+'0');
}
int main(){
    n=read(),type=read();
    if(!type){
        for(int i=1;i<=n;i++) s[i]=read(),s[i]+=s[i-1];
    }
    else{
        LL x,y,z;
        int m,p,r,l;
        LL b[3];
        x=read(),y=read(),z=read(),b[1]=read(),b[2]=read(),m=read();
        for(int j=1,i=1;j<=m;j++){
            p=read(),l=read(),r=read();
            for(;i<=p;i++){
                if(i>2) b[i%3]=(b[(i+2)%3]*x+b[(i+1)%3]*y+z)%mod;
                s[i]=b[i%3]%(r-l+1)+l+s[i-1];
            }
        }
    }
    for(int i=1;i<=n;i++){
        while(hh<=tt&&s[q[hh]]*2-s[g[q[hh]]]<=s[i]) hh++;
        hh--;
        g[i]=q[hh];
        while(hh<=tt&&s[q[tt]]*2-s[g[q[tt]]]>=s[i]*2-s[g[i]]) tt--;
        q[++tt]=i;
    }
    __int128 ans=0;
    int t=n;
    while(t){
        ans+=(__int128)(s[t]-s[g[t]])*(s[t]-s[g[t]]);
        t=g[t];
    }
    out(ans);
    return 0;
}
```
