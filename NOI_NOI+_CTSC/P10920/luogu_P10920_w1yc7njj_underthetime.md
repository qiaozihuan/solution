## 题意

省流：带通配符、字符集 $\{\texttt{0},\texttt1\}$ 的[优秀的拆分](https://www.luogu.com.cn/problem/P1117)。给定一个长度为 $n$ 的只包含 $\texttt{01?}$ 串 $s$。定义一个字符串 $t$ 是好的当且仅当其长度为偶数并且 $t$ 存在一个长度恰好为 $\frac{|t|}2$ 的 border。现在需要将每个 $\texttt?$ 替换成 $\texttt 0$ 或 $\texttt 1$，求替换后 $s$ 的最长合法子串的长度的最大值。

$n\le 10^5$。

## 题解

优秀的拆分中刻画长成 $AA$ 形式的串的方法：枚举 $|A|=l$，在 $s$ 上每 $l$ 个位置撒一个检查点，那么任意一个 $AA$ 一定恰好跨过两个检查点，设两个检查点分别为 $p,q$，那么有 $AA$ 跨过它们当且仅当 $s$ 分别以 $p,q$ 结尾的前缀的 $\operatorname{lcs}$，加上分别以 $p+1,q+1$ 开头的后缀 $\operatorname{lcp}$，它们的长度之和 $\ge l$。那道题到这里为止就可以 SA 皆大欢喜的做完了。设查一次最长公共前后缀的时间复杂度是 $T$ 的话，复杂度 $O(Tn\log n)$。

对于这道题，考虑压位来判定两个字符串是否相同。设两个长度相同的 $\texttt{0,1,?}$ 串 $a,b$，对于位置 $i$，若 $a_i,b_i$ 有一个是问号那么位置 $i$ 就不用管了，这启发我们把 $a,b$ 里至少有一个问号的位置都抹成一个颜色。令 $p,q$ 两个二进制数，满足它们的第 $k$ 位是 $1$ 分别当且仅当 $a_k,b_k$ 是问号；令 $r,s$ 两个二进制数分别表示将 $a,b$ 中所有问号改成 $\texttt 1$ 后的字符串。那么 $a,b$ 相等当且仅当 $p\operatorname{bitor}s=q\operatorname{bitor}r$；而 $a,b$ 第一个匹配不上的位置恰好对应 $p\operatorname{bitor}s$ 和 $q\operatorname{bitor}r$ 二进制上第一个不同的位置。

用 bitset 完成上面的事情，就得到了 $T=O(\frac nw)$ 的做法。以枚举到 $|A|=l$、求 $\operatorname{lcp}(s[p+1:n],s[q+1:n])$ 为例，其实根本不需要求出完整的两个后缀的 $\operatorname{lcp}$，只需要求前 $l$ 个字符的部分就可以了。那么 $T$ 就变成了 $O(\frac lw)$，复杂度就是：
$$
O\left(\sum_{l=1}^n\frac nl\cdot\frac lw\right)=O\left(\frac {n^2}w\right)
$$
需要手写 bitset。

```cpp
#include<bits/stdc++.h>
bool MemoryST;using namespace std;
typedef long long ll;typedef unsigned long long ull;
#define mk make_pair
#define open(x) freopen(#x".in","r",stdin),freopen(#x".out","w",stdout)
#define lowbit(x) ((x)&(-(x)))
#define lson l,mid,rt<<1
#define rson mid+1,r,rt<<1|1
#define BCNT __builtin_popcount
#define cost_time (1e3*clock()/CLOCKS_PER_SEC)<<"ms"
#define cost_space (abs(&MemoryST-&MemoryED)/1024.0/1024.0)<<"MB"
const int inf=0x3f3f3f3f;
const ll linf=1e18;
mt19937 rnd(random_device{}());
template<typename T>void chkmax(T&x,T y){x=max(x,y);}
template<typename T>void chkmin(T&x,T y){x=min(x,y);}
template<typename T>T abs(T x){return(x<0)?-x:x;}
const int maxn=1e5+5;
const int LEN=6;const ull MRK=(1<<LEN)-1;
int T,n;char s[maxn];struct b1tset{
    ull b[maxn>>LEN];
    inline bool test(int i){return (b[i>>LEN]>>(i&MRK))&1;}
    inline void flip(int i){b[i>>LEN]^=1ull<<(i&MRK);}
    inline void set(int i,bool bit){if(test(i)!=bit)flip(i);}
    inline ull ask(int i){return (i&MRK)?ull(((((unsigned __int128)(b[(i>>LEN)+1])<<MRK+1)|b[i>>LEN])>>(i&MRK))):b[i>>LEN];}
    inline ull ask2(int i){return ask(i-MRK);}
}str,spc;
inline int cmp_pre(int i,int j,int len){
    int k=1;for(;k+MRK<=len;k+=MRK+1){
        ull a=str.ask(i+k-1),b=str.ask(j+k-1),c=spc.ask(i+k-1),d=spc.ask(j+k-1);
        a|=d,b|=c;if(a!=b)break;
    }for(;k<=len;k++)if(s[i+k-1]!='?'&&s[j+k-1]!='?'&&s[i+k-1]!=s[j+k-1])break;
    return k-1;
}inline int cmp_suf(int i,int j,int len){
    int k=1;for(;k+MRK<=len;k+=MRK+1){
        ull a=str.ask2(i-k+1),b=str.ask2(j-k+1),c=spc.ask2(i-k+1),d=spc.ask2(j-k+1);
        a|=d,b|=c;if(a!=b)break;
    }for(;k<=len;k++)if(s[i-k+1]!='?'&&s[j-k+1]!='?'&&s[i-k+1]!=s[j-k+1])break;
    return k-1;
}
bool MemoryED;int main(){
    for(scanf("%d",&T);T--;){
        scanf("%d",&n),scanf("%s",s+1);for(int i=1;i<=n;i++)str.set(i,s[i]!='0'),spc.set(i,s[i]=='?');
        int ans=0;for(int l=n;l;l--){
            for(int i=l,j=l<<1;j<=n;i+=l,j+=l)
                if(cmp_suf(i,j,l)+cmp_pre(i+1,j+1,min(n-j,l))>=l){ans=l;break;}
            if(ans)break;
        }printf("%d\n",ans);
    }
    return 0;
}
```
