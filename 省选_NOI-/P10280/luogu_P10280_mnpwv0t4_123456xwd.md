题意：`01` 字符串 $s,t$，每次可以交换距离 $\left|i-j\right|\le k$ 的两个字符，问把 $s$ 操作成为 $t$ 的最小步数。

考虑一下，我们若想要交换两个数 $i<j$，在不考虑其他点的情况下，我们显然需要 $\lceil\frac{j-i}{k}\rceil$ 步，实际上若想要保持其他点不变，操作次数也是 $\lceil\frac{j-i}{k}\rceil$，证明如下：

1. 若 $j-i\le k$，显然。
2. 若 $j-i>k$，先把我们不考虑其他点的交换 $i,j$ 时候，经过的点拿出来（包括其本身），应该是有 $\lceil\frac{j-i}{k}\rceil+1$ 个，那么相邻两个数之间可以交换，考虑他们一定是形如 `111000111000111000` 的，我们可以将其划分为若干个形如 `10001110` 的子问题 1 和两端的形如 `1110` 的子问题 2，分别想让其变为 `00001111` 和 `0111` 的样子。对于子问题 1，先操作最左边的 `1`，变为 `00011110`，再操作最右边的 `0`，变为 `00001111`；对于子问题 2，直接移动唯一的 `0` 即可，这样子每两个相邻的数都要交换一次，就是 $\lceil\frac{j-i}{k}\rceil$ 的。

那么我们从左往右扫描两个数组，遇到了 $s_i\neq t_i$ 的时候考虑同前面满足 $s_i\neq s_j$ 且 $ s_j\neq t_j$ 的点交换。

但是具体交换哪一个点呢？我们考虑我们交换 $i>j$ 造成的浪费（即可以利用但没有跳到的部分）为 $\lceil\frac{i-j}{k}\rceil k-(i-j)$，那么设 $j\equiv i+x\pmod k$，我们希望这个 $x$ 越小越好。

那么考虑用 `set` 维护一下 $i\bmod k$，然后每次在上面二分即可。

```c++
#include<bits/stdc++.h>
#define ull unsigned long long
#define ll long long
#define p_b push_back
#define m_p make_pair
#define pii pair<int,int>
#define fi first
#define se second
#define ls k<<1
#define rs k<<1|1
#define mid ((l+r)>>1)
#define gcd __gcd
#define lowbit(x) (x&(-x))
using namespace std;
int rd(){
    int x=0,f=1; char ch=getchar();
    for(;ch<'0'||ch>'9';ch=getchar())if (ch=='-') f=-1;
    for(;ch>='0'&&ch<='9';ch=getchar())x=(x<<1)+(x<<3)+(ch^48);
    return x*f;
}
void write(int x){
    if(x>9) write(x/10);
    putchar('0'+x%10);
}
const int N=1e6+5;
int n,k;ll ans;
char s[N],t[N];
set<pii> S[2];
void calc(ll x){
    ans+=x/k+(x%k!=0);
}
int main(){
    scanf("%d%d%s%s",&n,&k,s+1,t+1);
    for(int i=1;i<=n;i++){
        if(s[i]!=t[i]){
            int op=s[i]-'0';
            if(S[!op].empty()) S[op].insert(m_p(i%k,i));
            else{
                auto it=S[!op].lower_bound(m_p(i%k,0));
                if(it==S[!op].end())it=S[!op].begin();
                calc(i-(*it).se);S[!op].erase(it);
            }
        }
    }
    printf("%lld\n",ans);
    return 0;
}
```
