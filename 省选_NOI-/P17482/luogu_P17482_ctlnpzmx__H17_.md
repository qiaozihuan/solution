## 前言

CSP-S1 的时候做这个题啥都不会。我现在也不会填那几个空。

## 题目分析

考虑每个人得分要么越少越优，要么越多越优（也就是每个人对应的 $\lvert x_i-r_i\rvert$ 如果 $x>r$ 那就让 $r$ 尽量小，反过来也是类似的）。

考虑可以枚举每个人是希望 $r$ 尽量最大还是尽量最小。

如果此时我们有暴力做法：对 $m$ 个题统计选 `A` 的贡献是多少（选 `B` 不需要额外记录因为两者和是 $n$）。这样是 $O(2^nnm)$ 的，不太能通过。

考虑类似道路修复除了爆标做法外的那个优秀点的做法。每次假设枚举到状态 $msk$，让其从 $msk-\operatorname{lowbit}(msk)$ 转移过来，这样只需要更改一个人的贡献，所以复杂度是 $O(2^nm)$（空间也是，恰好可过）。

## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
constexpr int N=19,M=301;
int n,m,e[N],ans[1<<(N-1)][M],val[1<<(N-1)],maxv,res;
bool a[N][M];
string program(){
    cin>>n>>m;
    for(int i=1;i<=n;i++)
        cin>>e[i];
    for(int i=1;i<=n;i++){
        static string s;
        cin>>s;
        for(int j=1;j<=m;j++)
            a[i][j]=(s[j-1]=='A');
        for(int j=1;j<=m;j++){
            ans[0][j]+=a[i][j];
            val[0]+=max(ans[0][j],n-ans[0][j]);
        }
        val[0]-=e[i];
    }
    maxv=val[res=0];
    for(int msk=1,lst,id;msk<(1<<n);msk++){
        id=__builtin_ctz(msk)+1,lst=msk-(1<<(id-1));
        val[msk]=val[lst]+2*e[id]-m;
        for(int i=1;i<=m;i++){
            val[msk]-=max(ans[lst][i],n-ans[lst][i]);
            ans[msk][i]=ans[lst][i]-a[id][i]+(!a[id][i]);
            val[msk]+=max(ans[msk][i],n-ans[msk][i]);
        }
        if(val[msk]>maxv)
            maxv=val[res=msk];
    }
    for(int i=1;i<=m;i++)
        if(ans[res][i]>n/2)
            print("A");
        else
            print("B");
    return"H17";
}
string H17=program();
signed main(){
    return 0;
}
```
