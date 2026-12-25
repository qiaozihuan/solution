### 题意：
给定一个长度为 $n$ 序列 $p$，每次操作 $p_2$ 到 $p_n$ 选择加 $1$ 或不变，$p_1$ 是否加 $1$ 由当前后面最大值的位置是否加 $1$ 决定，若最大值加 $1$ 的个数大于最大值个数的一半就让 $p_1$ 加 $1$，等于就由 $p_1$ 自己决定。求至多多少次操作可以使每次操作任意选则，后面的数均小于等于 $p_1$。

### 题目分析：
首先我们不难想到策略，设最大值个数为 $num$，每轮肯定尽量让最大值增大且不能增加 $p_1$，那么就任意给 $\lfloor\frac{num}{2}\rfloor$ 个最大值加 $1$，其余不是最大值的都加 $1$。由于每次只有最大值可能不加，我们可以考虑让 $p_1$ 减少来整体偏移，给最大值不加的位置也减少就可以做到 $O(V)$，其中 $V$ 为值域。但我们发现这个值域很大直接模拟显然不可行。

我们可以先考虑 $p_2$ 到 $p_n$ 全部相等的情况，那么每个位置都是最大值，我们手模一下，我们可以发现他是一个周期，每 $\log{(n-1)}+1$ 次操作可以让 $p_2$ 到 $p_n$ 全部增加 $\log{(n-1)}$。那么我们可以把这个结论推广到一般情况，我们考虑把整个序列分成若干个段，值相等的为一段，它们肯定是同加同减的。只考虑变最大值时变 $p_1$，我们排序后差分计算差距，记差分后数组为 $a$，枚举前 $i$ 个为当前最大值，那么就让 $p_1$ 减 $\log{(i-1)}\times a_i$，答案加上 $(\log{(i-1)}+1)\times a_i$ 即可。
### 代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
#define i128 __int128
#define ll long long
const int N=1e5+10;
inline ll read(){
    ll w=0,f=1;
    char ch=getchar();
    while(ch<'0' || '9'<ch){
        if(ch=='-') f=-1;
        ch=getchar();
    }
    while('0'<=ch && ch<='9'){
        w=(w<<3)+(w<<1)+(ch^48);
        ch=getchar();
    }
    return w*f;
}
inline void write(ll x){
    if(x<0){
        putchar('-');
        x=-x;
    }
    if(x>=10) write(x/10);
    putchar(x%10+'0');
}
int n;
ll p[N];
signed main(){
    cin.tie(0);cout.tie(0);
    // freopen("lead.in","r",stdin);
    // freopen("lead.out","w",stdout);
    n=read();
    for(int i=0;i<n;i++) p[i]=read();
    sort(p+1,p+n,greater<ll>());
    for(int i=0;i<n-1;i++) p[i]-=p[i+1];
    ll ans=p[1];
    for(int i=2;i<n;i++){
        ll lg=log2(i);
        if(p[0]<=(i128)lg*p[i] || i==n-1){
            ans+=(i128)p[0]*(lg+1)/lg;
            break;
        }
        p[0]-=lg*p[i];ans+=(lg+1)*p[i];
    }
    write(ans);
    return 0;
}
```
