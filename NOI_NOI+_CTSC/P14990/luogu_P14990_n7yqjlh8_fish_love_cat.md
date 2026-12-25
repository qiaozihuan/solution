:::info[[什么样的人生是失败的？（第三弹）](https://www.luogu.com.cn/article/9rvqe4c6)]
点击标题可以看见上一次坠机。

![](https://cdn.luogu.com.cn/upload/image_hosting/hfydu42x.png)
:::

220pts 遗憾离场。

为什么会变成这样子呢？我问我自己。

---

依据题意，我们要求每种操作方式下 X 型方阵的最小值。

注意到同行 / 列需要不同。

于是我们直接把整行 / 列染成同一个颜色，这一行 / 列就不可能参与讨论了，显然把操作的贡献做到了最优。

于是操作等价于删除行 / 列。

---

依据上文，显然不会因为操作增加答案。

也就是说给结果贡献答案的四元组一定也是初始的四元组。

这启示我们预处理四元组。

然后我们注意到只要删除的行 / 列中与四元组存在任意一个重合，那么这个四元组就失效了。

讨论删除一时间没想到怎么处理，考虑倒过来做。

此时我们考虑的是保留哪些行 / 列，显然一个四元组有效的条件为其是当前状态的子集。

由于考虑的是所有状态的结果，所以这样不会影响答案。

---

于是问题变成了这个样子：

给定若干个数对 $(x,y)$。

某个数对 $(a,b)$ 的贡献为满足 $x\subseteq a,y\subseteq b$ 的数对数量，你需要求出贡献为 $0,1,2,3,\dots$ 的数对数量分别是多少。

数据范围 $0\le x,a\le 2^n,0\le y,b\le 2^m$。

---

直接做就是枚举数对暴力匹配或者把已有数对放大去增加贡献。$O(n^2m^22^{n+m})$ 炸炸炸。

考虑空间换时间。

我们不妨对于每一个已有数对先不动 $x$，把 $y$ 给放大了然后存起来。这里复杂度 $O(n^2m^22^m)$。

然后我们枚举 $y$，把每一个 $x$ 对应的贡献拿出来，然后进行放大，放大后的每一个 $x$ 都恰好对应一个数对。这里复杂度 $O(2^{n+m}n^2)$。

等等……？这不是炸飞了。

我们要处理什么？将一个数的超集加上这个数字的权值。

想到了什么？SOS DP。

扔上去做完了。最后那一块时间复杂度 $O(2^mn^2+2^{n+m}n)$。

```cpp
#include<bits/stdc++.h>
#define int unsigned long long
using namespace std;
int qpow(int a,int b){
    int ans=1;
    while(b){
        if(b&1)ans*=a;
        b>>=1;
        a*=a;
    }
    return ans;
}
bool a[15][15];
int ans[15*15*15*15+5];
int dp[(1<<12)+5];
void solve(){
    int n,m,k;
    cin>>n>>m>>k;
    for(int i=0;i<n;i++)
    for(int j=0;j<m;j++)
    cin>>a[i][j];
    int qwq=0;
    vector<int>ylst[(1<<12)+5];
    vector<int>xlst;
    for(int i1=0;i1<n;i1++)
    for(int j1=0;j1<m;j1++)
    for(int i2=i1+1;i2<n;i2++)
    for(int j2=j1+1;j2<m;j2++)
    if((a[i1][j1])==(a[i2][j2])
    &&(a[i2][j1])==(a[i1][j2])
    &&(a[i1][j2])!=(a[i1][j1])){
        int x=(1<<i1)|(1<<i2);
        int y=(1<<j1)|(1<<j2);
        qwq++;
        if(ylst[x].empty())xlst.push_back(x);
        ylst[x].push_back(y);
    }
    vector<int>yb[(1<<12)+5];
    for(int i=0;i<xlst.size();i++){
        yb[xlst[i]].assign(((1<<m)+5),0);
        for(int j=0;j<ylst[xlst[i]].size();j++){
            int qwq=ylst[xlst[i]][j];
            while(qwq<(1<<m)){
                yb[xlst[i]][qwq]++;
                qwq=(qwq+1)|ylst[xlst[i]][j];
            }
        }
    }
    for(int i=0;i<(1<<m);i++){
        memset(dp,0,sizeof dp);
        for(int j=0;j<xlst.size();j++)
        dp[xlst[j]]=yb[xlst[j]][i];
        for(int j=0;j<n;j++){
            for(int e=0;e<(1<<n);e++)
            if(e&(1<<j))
            dp[e]+=dp[e^(1<<j)];
        }
        for(int j=0;j<(1<<n);j++)
        ans[dp[j]]++;
    }
    int ret=0;
    for(int i=0;i<=qwq;i++)
    ret+=qpow(ans[i],k),ans[i]=0;
    cout<<ret<<'\n';
}
signed main(){
    int t;
    cin>>t;
    while(t--)solve();
    return 0;
}
// 是这样呢。
// 我也觉得无论天国是真的存在也好，不存在也罢，这种事情都无所谓。
// 但是，即使天国并不是真实存在的，我也认为它是应该存在的。

// 为什么？

// 因为存在的话，很多事情就方便多了。
// 我不认为至今为止拼命地挣扎着活下来的人们，所迎来的终点，应该是归于虚无。
// 不如觉得他们死后，是在天国享尽荣华富贵，这样会更合人心意不是吗。

// 确实很方便啊。
// 来祈祷吧。

// 嗯。
```
