## $\texttt{Solution of P15477 [CERC2012] Who wants to live forever?}$

参考官解。

---

记原串为 $s$，$s^i_j$ 表示 $i$ 次演化后的第 $j$ 位 bit，其实是一个规则 90 下的元胞自动机，但这不重要，手玩几下会知道不超界下 $s^{2^k}_j=s_{j-2^k}\oplus s_{j+2^k}$，好像这和什么 Sierpiński 三角有关。

这个两边 $0$ 的边界条件很烦，我们考虑重新刻画一下边界外的情况以便上面的条件可以用在各个地方。考虑将两边 $0$ 接上，向两端镜像延拓，具体来说，构造成 $\dots s0\hat{s}0s0\hat{s}0s\dots$，$\hat{s}$ 是 $s$ 反转，这样显然就有任意 $s^{2^k}_j=s_{j-2^k}\oplus s_{j+2^k}$。

考虑死亡串的判定，由于死亡后肯定没有死灰复燃的风险，考虑记某个死亡时间 $2^k$ 为 $m$，此时要求 $\forall 1\le i\le n,s_{i-m}=s_{i+m}$，由于镜像延拓的性质，可以知道令 $M=2^k$ 为最大整除 $n+1$ 的即可，否则若存在 $2^{k'}$ 死亡而 $M$ 没有死亡，那么原串是不满足镜像延拓的。然后能满足上述性质的 $s$ 一定是形如 $w0\hat{w}0\dots0\hat{w}0w$ 的，其中 $w$ 是长为 $M-1$ 的任意 01 串。

复杂度是尊贵的线性。

### $\texttt{Ac code}$

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=2e5+50;
int T,n;
string s;
bitset<N> b;
inline void solve(){
    cin>>s;
    n=s.size();
    for(int i=1;i<=n;i++) b[i]=s[i-1]-'0';
    int k=n+1&-n-1;
    int bit=__builtin_ctz(k);
    bool flag=1;
    for(int i=1;i<=n;i++){
        if(!(i&(k-1))){
            if(b[i]){
                flag=0;
                break;
            }
        }
        else if(i>k && b[i]^b[(i>>bit<<bit+1)-i]){
            flag=0;
            break;
        }
    }
    if(flag) cout<<"DIES\n";
    else cout<<"LIVES\n";
}
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    cin>>T;
    while(T--) solve();
}
```
