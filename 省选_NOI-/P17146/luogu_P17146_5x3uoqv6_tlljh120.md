正好本蒟蒻最近在学习线性基和可持久化线性基，赛时看到这道题感觉可以这么做，这里给大家说一下我的这种做法吧。

题意简述：给个固定数字 $K$，再给个数组。每次问一段区间，可以从这段区间里随便挑几个数，把它们全部异或起来，得到个结果 $X$。

具体的思路：先把每个 $A_i$ 中 $K$ 为 $1$ 的二进制位清零，因为最终或运算时这些位已经固定为 $1$，只用在其余位上最大化异或值。然后问题就转化成了区间子集异或最大值。为了高效一点，咱们直接用可持久化线性基：从左到右构建每个前缀的线性基，插入时记录每个基向量的来源位置然后尽量保留靠右的向量，这样查询 $[L,R]$ 的时候只用取第 $R$ 个前缀的线性基中来源位置 $\ge L$ 的基向量，然后贪心求最大异或值，最后答案就是 $K$ 加上这个值，预处理 $O(N \cdot 31)$，每次查询 $O(31)$，然后我们就轻松通过了。

:::success[AC 代码]
```
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const ll N=1e4+5,Q=1e5+5;
ll T,a[N],l[Q],r[Q],base[N][31],pos[N][31];
void insert(ll ver,ll x,ll id)
{
    for(ll i=0;i<31;i++)
    {
        base[ver][i]=base[ver-1][i];
        pos[ver][i]=pos[ver-1][i];
    }
    ll cur=x,curp=id;
    for(ll i=30;i>=0;i--)
    {
        if((cur>>i)&1)
        {
            if(base[ver][i]==0)
            {
                base[ver][i]=cur;
                pos[ver][i]=curp;
                break;
            }
            if(pos[ver][i]<curp)
            {
                swap(cur,base[ver][i]);
                swap(curp,pos[ver][i]);
            }
            cur^=base[ver][i];
        }
    }
}
ll query(ll L,ll R)
{
    ll ans=0;
    for(ll i=30;i>=0;i--)
    {
        if(pos[R][i]>=L)
        {
            if((ans^base[R][i])>ans)
                ans^=base[R][i];
        }
    }
    return ans;
}
int main()
{
    cin>>T;
    while(T--)
    {
        ll n,q,k;
        cin>>n>>q>>k;
        for(ll i=1;i<=n;i++)
        {
            cin>>a[i];
        }
        for(ll i=1;i<=n;i++)
        {
            ll x=a[i]&(~k);
            insert(i,x,i);
        }
        for(ll i=1;i<=q;i++)
        {
            ll L,R;
            cin>>L>>R;
            ll mx=query(L,R);
            cout<<(k+mx)<<'\n';
        }
    }
    return 0;
}
```
:::
