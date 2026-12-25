逆天不需要数据结构做法。

投放食物 B 后，鱼的智力 $e_i$ 不降，且 $e_i≡c_i\pmod d$。因为余数固定，考虑维护商 $\displaystyle p_i=\lfloor\frac{e_i}{d}\rfloor$。$p_i$ 上界为  $a_i=\displaystyle\lfloor\frac{c_i}{d}\rfloor$。

询问即：构造 $p_l,p_{l+1},\dots,p_r$，满足 $p_i+(c_i\bmod d)$ 不降且 $p_i\in[0,a_i]$（此时称 $p$ 合法）。若能构造，最大化 $\sum p_i$。

因为 $p$ 右边大，从右往左贪心，贪心使得 $p_i$ 合法前提下最大。具体地，$\displaystyle p_i=\min(p_{i+1}-[c_i\bmod d>c_{i+1}\bmod d],a_i)$。

因为答案为 $\sum a-\sum p$，$[c_i\bmod d>c_{i+1}\bmod d]=1$ 等价于将 $a_1,a_2,\dots,a_i$ 加 $1$。

此时 $p_i=\min(p_{i+1},a_i)$，$\sum p$ 为下图黑色边框内面积。

![](https://cdn.luogu.com.cn/upload/image_hosting/368bb5fr.webp)

离线枚举 $r$ 然后单调栈，这个栈里二分 $l$。

:::success[code]
一些细节。

防止有人~~像我一样~~不知道：求序列每个元素后面第一个比它大（或小）的元素，除了可以 $x$ 入栈时出栈元素答案记为 $x$，还可以 $x$ 入栈后栈中第二个元素就是 $x$ 的答案。

单调栈中的元素 $x$ 还需要维护 $[1,x]$ 中的 $\sum p$。元素入栈时从栈顶转移即可。

合法性判断：若 $a_l$ 被加了 $b_i$ 次，是否合法即 $p_l\ge b_i$。

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const ll N=3e5+10;
struct D{ll l,i;};
vector<D>f[N];
ll c[N],w[N],l,r,t,n,d,q;
ll a[N],b[N],s[N],p[N];
int main(){
    scanf("%lld%lld",&n,&d);
    for(ll i=1;i<=n;i++){
        scanf("%lld",&a[i]);
        if(a[i-1]%d>a[i]%d)
        b[i-1]++;
    }
    for(ll i=n;i>=1;i--)
    b[i]+=b[i+1],
    a[i]=a[i]/d+b[i];
    scanf("%lld",&q);
    for(ll i=1;i<=q;i++){
        scanf("%lld%lld",&l,&r);
        f[r].push_back({l,i});
    }
    for(ll i=1;i<=n;i++){
        c[i]=c[i-1]+a[i];
        while(t&&a[s[t]]>=a[i])
        t--; s[++t]=i,p[t]=
        p[t-1]+a[i]*(i-s[t-1]);
        for(auto u:f[i]){
            ll j=lower_bound
            (s+1,s+t+1,u.l)-s;
            w[u.i]=b[u.l]>a[s[j]]?
            -1:c[i]-c[u.l-1]+
            p[j]-p[t]-
            a[s[j]]*(s[j]-u.l+1);
        }
    }
    for(ll i=1;i<=q;i++)
    printf("%lld\n",w[i]);
    return 0;
}
