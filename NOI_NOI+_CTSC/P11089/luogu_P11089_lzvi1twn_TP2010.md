如何判定一个区间 $(l,r]$ 是否可以被删空？

我们考虑倒着来，因为后面的不会影响前面的。然后使用一个栈维护，加入一个字符前，先不断把能删的弹栈，再加入。如果最后只剩 $l$，就可以删空。

首先我们考虑求一个 $f_i$ 表示最大的 $x$ 满足 $(i,x]$ 可以被删空。

然后这个可以递推，考虑从后往前来。

我们先令 $f_i=i$，然后如果 $A(s_i,s_{f_i+1})=1$，那么 $f_{i}=f_{f_{i}+1}$，然后不断往后跳，直到条件不满足。相当于是 $(f_i+1,f_{f_{i}+1}]$ 这一段可以删空，如果此时前面 $[i,f_i]$ 可以把 $f_{i}+1$ 也删了，那么可以直接拓展过去。

分析复杂度，这个跳 $f$ 的过程其实就等价于弹栈，从 $i+1$ 找到栈顶，然后再继续可以跳 $f$ 找到更后面的元素。而之后的元素 $i-1$，再要跳的时候，先到 $i$，然后再继续跳，由于 $i$ 已经把弹出栈的部分压缩了，所以不会重复跳那些元素。$f$ 的求解是 $O(n)$ 的。

---

然后考虑 DP 求解。

记 $g_i$ 表示 $[i,n]$ 这个子串的答案。

$g_i=s_i+\min_{j\in[i+1,f_i+1]}\{g_j\}$。

首先这里有 $[i+1,f_i+1]$ 的范围限制，我们可以只考虑 $\ge i+1$，然后使用一个单调栈来维护，然后在单调栈上二分 $\le f_i+1$ 的位置，即可得到转移点。这个直接 lower_bound 就可以了。

我们考虑在用 $g_i$ 存转移点，那么，我们沿着转移点其实就可以得到完整的串。

那么，要比较字典序的话就是要找到第一个不同的位置，我们可以考虑倍增。使用 $h_{i,j}$ 来存储 $j$ 往后的 $2^i$ 个字符的哈希值，然后用来比较即可。那么，我们可能也要一个 $nxt_{i,j}$ 表示 $j$ 往后跳 $2^i$ 步的位置，来辅助转移。

复杂度 $O(n\log n)$。~~居然不卡 ull~~。

:::info[Code]
```cpp line-numbers
#include <bits/stdc++.h>
using namespace std;
#define ull unsigned long long 
#define LG(x) (31^__builtin_clz(x))
const int N=500005,M=500050,B=131;
int n,k,a[27][27],f[N],nxt[20][N],len[N],stk[N];
char s[N];
ull mi[N],h[20][N];
inline bool cmp(int x,int y){
    if (y==n+1) return 0; 
    if (s[x]!=s[y]) return s[x]<s[y];
    for (int i=LG(min(len[x],len[y])+1);i>=0;i--)
        if (nxt[i][x]&&nxt[i][y]&&h[i][x]==h[i][y]) x=nxt[i][x],y=nxt[i][y];
    return s[nxt[0][x]]<=s[nxt[0][y]];
}
inline void solve(){
    scanf("%d%d",&k,&n);mi[0]=1;
    for (int i=1;i<=n;i++) mi[i]=mi[i-1]*B,f[i]=i;
    for (int i=0;i<k;i++){
        scanf("%s",s);
        for (int j=0;j<k;j++) a[i][j]=s[j]-'0';
    }
    scanf("%s",s+1);
    for (int i=n;i>=1;i--) 
        while (f[i]+1<=n&&a[s[i]-'a'][s[f[i]+1]-'a']) f[i]=f[f[i]+1];
    int tp=0;stk[++tp]=n+1;len[n+1]=0;s[n+1]='a';
    for (int i=n;i>=1;i--){
        int j=lower_bound(stk+1,stk+tp+1,f[i]+1,greater<int>())-stk;j=stk[j];
        nxt[0][i]=j,len[i]=len[j]+1,h[0][i]=(ull)(s[j]-'a');
        for (int k=1;(1<<k)<=len[i];k++) {
            nxt[k][i]=nxt[k-1][nxt[k-1][i]];
            h[k][i]=h[k-1][i]*mi[1<<k-1]+h[k-1][nxt[k-1][i]];
        }
        while (tp&&cmp(i,stk[tp])) tp--;stk[++tp]=i;
    }
    int x=1;while (x<=n) putchar(s[x]),x=nxt[0][x];putchar('\n');
}

signed main(){solve();return 0;}
```
:::
